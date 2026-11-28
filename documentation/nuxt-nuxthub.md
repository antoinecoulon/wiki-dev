# Créer une application Nuxt 4.6 / NuxtHub (Cloudflare ou Vercel)

Une app Nuxt full-stack avec base SQL, hébergée gratuitement sur Cloudflare Workers (ou sur Vercel + Turso, section 4 bis). On développe en local sur un fichier SQLite et on déploie sur D1 (ou Turso) sans changer de code.

> Testé le 2026-10-18 avec Nuxt 4.6.2, Nuxt UI 4.12, NuxtHub 0.10.8, Drizzle ORM 0.45 / drizzle-kit 0.31, Wrangler 4.151, TypeScript 5.9, pnpm 10, Node 24.
> Construit au fil du projet wiki-dev : les sections s'ajoutent quand une étape est faite.

## L'idée en 30 secondes

| | En local (`nuxt dev`) | En production (Cloudflare) |
|---|---|---|
| Serveur | Node (Nitro) | Worker Cloudflare (preset `cloudflare_module`) |
| Base | SQLite, fichier `.data/db/sqlite.db` (driver libsql) | **D1** (SQLite managé), binding `DB` |
| Migrations | appliquées automatiquement au démarrage | appliquées par `wrangler d1 migrations apply` |
| Code d'accès | `import { db, schema } from 'hub:db'` | identique |

NuxtHub choisit le driver tout seul : `libsql` en dev, `d1` au build Cloudflare. Le code ne voit que Drizzle.

## 1. Initialiser le projet

```bash
pnpm create nuxt@latest mon-app
cd mon-app
pnpm nuxt module add ui
pnpm nuxt module add hub
```

`module add` ne fait qu'enregistrer le module. Nuxt UI demande en plus :

```css
/* app/assets/css/main.css */
@import "tailwindcss";
@import "@nuxt/ui";
```

```ts
// nuxt.config.ts
css: ['~/assets/css/main.css'],
```

```vue
<!-- app/app.vue : UApp fournit toasts, tooltips, etc. -->
<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
```

Installer les icônes en local, plutôt que de les charger depuis l'API Iconify (indispensable derrière un proxy) :

```bash
pnpm add -D @iconify-json/lucide
```

> **pnpm 10** bloque les scripts d'installation des dépendances. Autoriser ceux qui sont nécessaires dans `pnpm-workspace.yaml` (`allowBuilds: { esbuild: true }`) ou via `pnpm approve-builds`.

## 2. Lint et typecheck

```bash
pnpm nuxt module add eslint
pnpm add -D typescript@~5.9 vue-tsc
```

```js
// eslint.config.mjs
// @ts-check
import withNuxt from './.nuxt/eslint.config.mjs'

export default withNuxt()
```

```ts
// nuxt.config.ts : style de code optionnel
eslint: {
  config: {
    stylistic: { commaDangle: 'never', braceStyle: '1tbs' }
  }
}
```

```json
"lint": "eslint .",
"lint:fix": "eslint . --fix",
"typecheck": "nuxt typecheck"
```

> ⚠️ **Épingler TypeScript en 5.x.** TypeScript 7 (réécrit en Go) n'expose plus l'API JS : `nuxt prepare` plante dans NuxtHub (`rolldown-plugin-dts … useCaseSensitiveFileNames`) et `vue-tsc` ne fonctionne pas.

## 3. Base de données (NuxtHub + Drizzle)

```bash
pnpm add drizzle-orm @libsql/client
pnpm add -D drizzle-kit
```

```ts
// nuxt.config.ts
hub: {
  db: 'sqlite'
}
```

### Le schéma

NuxtHub lit `server/db/schema.ts` (ou `server/db/schema/*.ts`) :

```ts
// server/db/schema.ts
import { sqliteTable, text } from 'drizzle-orm/sqlite-core'

export const pages = sqliteTable('pages', {
  id: text('id').primaryKey().$defaultFn(() => crypto.randomUUID()),
  title: text('title').notNull().default('Sans titre'),
  createdAt: text('created_at').notNull().$defaultFn(() => new Date().toISOString())
})
```

À chaque modification du schéma, générer la migration :

```bash
pnpm nuxt db generate
```

Les fichiers SQL vont dans `server/db/migrations/sqlite/`, à **commiter**. `nuxt dev` les applique au démarrage.

Booléen : SQLite n'en a pas, utiliser `integer('favorite', { mode: 'boolean' }).notNull().default(false)` (Drizzle convertit 0/1 en `false`/`true`). Ajoutée à une table existante, la colonne doit avoir une valeur par défaut, sinon `ALTER TABLE ... NOT NULL` échoue sur les lignes déjà présentes.

### L'utiliser dans une route API

```ts
// server/api/pages/index.get.ts
import { db, schema } from 'hub:db'

export default defineEventHandler(() => {
  return db.select().from(schema.pages)
})
```

```ts
// server/api/pages/index.post.ts
import { db, schema } from 'hub:db'

export default defineEventHandler(async () => {
  const [page] = await db.insert(schema.pages).values({}).returning()
  return page
})
```

`hub:db` est un module virtuel généré par NuxtHub : il est typé à partir du schéma après `nuxt prepare` ou `nuxt dev`.

Valider une colonne `enum` sans recopier ses valeurs : `schema.pages.section.enumValues` (tableau typé) et `typeof schema.pages.$inferInsert.section` pour le type.

```ts
if (section !== undefined && !schema.pages.section.enumValues.includes(section as never)) {
  throw createError({ status: 400, statusText: 'Section invalide' })
}
```

Alléger une liste en excluant une colonne lourde (ex. le contenu) : partir de `getTableColumns` plutôt que lister les colonnes à garder, une nouvelle colonne y sera incluse d'office.

```ts
import { getTableColumns } from 'drizzle-orm'

const { content: _content, ...columns } = getTableColumns(schema.pages)
export default defineEventHandler(() => db.select(columns).from(schema.pages))
```

### Commandes utiles

| Commande | Rôle |
|---|---|
| `nuxt db generate` | Migration SQL depuis le schéma |
| `nuxt db migrate` | Appliquer les migrations (local) |
| `nuxt db sql "SELECT …"` | Requête directe sur la base locale |
| `nuxt db squash` | Fusionner les dernières migrations |
| `nuxt db drop <table>` / `drop-all` | Supprimer des tables |

Pour viser D1 avec ces commandes, NuxtHub demande `NUXT_HUB_CLOUDFLARE_ACCOUNT_ID`, `NUXT_HUB_CLOUDFLARE_DATABASE_ID` et `NUXT_HUB_CLOUDFLARE_API_TOKEN`. Plus simple : passer par `wrangler d1 …`.

## 4. Déployer sur Cloudflare Workers

### Configuration

```bash
pnpm add -D wrangler
```

```ts
// nuxt.config.ts
nitro: {
  preset: 'cloudflare_module',
  cloudflare: {
    deployConfig: true, // génère .output/server/wrangler.json
    nodeCompat: true // active le flag nodejs_compat
  }
}
```

```jsonc
// wrangler.jsonc : fusionné dans .output/server/wrangler.json au build
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "mon-app",
  "d1_databases": [
    {
      "binding": "DB", // nom attendu par NuxtHub
      "database_name": "mon-app",
      "database_id": "<id renvoyé par d1 create>"
    }
  ]
}
```

Au build, NuxtHub complète le binding (`migrations_dir: db/migrations/sqlite/`, table `_hub_migrations`) et copie les migrations dans `.output/server/`.

Ajouter `.wrangler` au `.gitignore`.

### S'authentifier auprès de Cloudflare

Deux options, qui s'excluent :

- **OAuth** : `pnpm wrangler login` (ouvre le navigateur).
- **Token** : variable `CLOUDFLARE_API_TOKEN` (modèle « Edit Cloudflare Workers », plus la permission **D1 : Edit**). Si elle est définie, `wrangler login` refuse de s'exécuter : c'est normal, le token suffit.

Vérifier : `pnpm wrangler whoami`.

### Créer la base D1 (une fois)

```bash
pnpm wrangler d1 create mon-app
```

Wrangler propose d'ajouter le binding au `wrangler.jsonc` : répondre avec le nom **`DB`** (sinon NuxtHub ne trouve pas la base), et **non** à « connect to the remote resource » (en dev, NuxtHub utilise de toute façon le SQLite local).

### Déployer

```json
"deploy": "nuxt build && wrangler d1 migrations apply mon-app --remote --config .output/server/wrangler.json && wrangler deploy --config .output/server/wrangler.json"
```

```bash
pnpm run deploy
```

Résultat : l'app est en ligne sur `https://mon-app.<compte>.workers.dev`. Vérifier que `/api/pages` renvoie du JSON.

> ⚠️ `pnpm deploy` (sans `run`) est une commande intégrée de pnpm qui n'a rien à voir avec le script.

## 4 bis. Alternative : déployer sur Vercel + Turso

Utile si `*.workers.dev` est bloqué (proxy d'entreprise, par exemple). Le code ne change pas : Turso, c'est du SQLite (libSQL), donc le schéma et les migrations Drizzle restent valables.

### Configuration

Retirer le bloc `nitro.preset` / `nitro.cloudflare` : Nitro détecte le preset `vercel` au build. NuxtHub passe sur le driver `libsql` dès que `TURSO_DATABASE_URL` **et** `TURSO_AUTH_TOKEN` sont définies, et applique les migrations pendant le build.

```ts
// nuxt.config.ts
nitro: {
  vercel: { regions: ['dub1'] } // même région que la base (par défaut : iad1, aux USA)
},
hub: { db: 'sqlite' } // inchangé (@libsql/client doit être installé)
```

Ajouter `.vercel` au `.gitignore`.

### Mise en place (une fois)

```bash
# CLI Turso (~/.turso/turso) ; dans un terminal sans navigateur : --headless, puis coller le token
curl -sSfL https://get.tur.so/install.sh | bash
turso auth login --headless   # ouvrir l'URL, copier le token
turso config set token "<token>"
turso db create mon-app --location aws-eu-west-1

pnpm dlx vercel login
pnpm dlx vercel link --yes --project mon-app

# Variables en prod, envoyées par stdin (rien dans l'historique du shell)
turso db show mon-app --url | pnpm dlx vercel env add TURSO_DATABASE_URL production
turso db tokens create mon-app | pnpm dlx vercel env add TURSO_AUTH_TOKEN production
# + NUXT_SESSION_PASSWORD, NUXT_ADMIN_PASSWORD_HASH (section 5) de la même façon
```

### Déployer (à chaque push)

Le dépôt GitHub est connecté au projet Vercel : chaque push sur `main` construit et met en prod, et le statut (✓ / ✗) s'affiche sur le commit. Si l'app est dans un sous-dossier (`src/`), régler le **Root Directory** du projet, sinon le build part de la racine et échoue en 3 s (`nuxt: command not found`) :

```bash
echo '{"rootDirectory":"src"}' > body.json
pnpm dlx vercel api "/v9/projects/<projectId>?teamId=<orgId>" --method PATCH --input body.json   # ids : .vercel/project.json
```

Ensuite, `vercel deploy` lancé depuis `src/` ne marche plus (il cherche `src/src`) : on ne déploie plus qu'en poussant.

Lint et typecheck en GitHub Actions (`.github/workflows/ci.yml`), le build restant fait par Vercel :

```yaml
on: { push: { branches: [main] }, pull_request: {} }
jobs:
  check:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: src } }
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 10 }
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: pnpm, cache-dependency-path: src/pnpm-lock.yaml }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
```

Vérifier les tables : `turso db shell mon-app ".tables"` (on doit voir `_hub_migrations`).

## 5. Authentification par mot de passe unique (nuxt-auth-utils)

Pour une app mono-utilisateur : session dans un cookie chiffré, mot de passe hashé (scrypt) en variable d'env, pas de table utilisateur.

### Configuration

```bash
pnpm add nuxt-auth-utils
pnpm add -D @adonisjs/hash # pour générer le hash hors de Nuxt
```

```ts
// nuxt.config.ts
modules: [/* … */, 'nuxt-auth-utils'],
runtimeConfig: {
  adminPasswordHash: '' // surchargé par NUXT_ADMIN_PASSWORD_HASH
}
```

Générer le hash avec la même lib que nuxt-auth-utils (`hashPassword` n'existe que côté serveur Nuxt) :

```js
// scripts/hash-password.mjs → "hash-password": "node scripts/hash-password.mjs"
import { Hash } from '@adonisjs/hash'
import { Scrypt } from '@adonisjs/hash/drivers/scrypt'

process.stdout.write(`${await new Hash(new Scrypt({})).make(process.argv[2])}\n`)
```

```bash
# .env (ignoré par git)
NUXT_SESSION_PASSWORD=<openssl rand -hex 32>   # clé de chiffrement du cookie, ≥ 32 caractères
NUXT_ADMIN_PASSWORD_HASH='$scrypt$n=16384,…'   # quotes simples : le hash contient des $
```

### Côté serveur

```ts
// server/api/login.post.ts
export default defineEventHandler(async (event) => {
  const { password } = await readBody(event)
  if (!await verifyPassword(useRuntimeConfig(event).adminPasswordHash, password)) {
    throw createError({ status: 401, statusText: 'Mot de passe incorrect' })
  }
  await setUserSession(event, { user: { login: 'admin' } })
})
```

```ts
// server/middleware/auth.ts : 401 sur l'API sans session
const PUBLIC_API = ['/api/login', '/api/_auth/'] // /api/_auth/** : endpoints internes du module

export default defineEventHandler(async (event) => {
  const { pathname } = getRequestURL(event)
  if (!pathname.startsWith('/api/') || PUBLIC_API.some(path => pathname.startsWith(path))) return
  const session = await getUserSession(event)
  if (!session.user) throw createError({ status: 401, statusText: 'Non authentifié' })
})
```

### Côté client

```ts
// app/middleware/auth.global.ts
export default defineNuxtRouteMiddleware((to) => {
  const { loggedIn } = useUserSession()
  if (!loggedIn.value && to.path !== '/login') return navigateTo('/login')
  if (loggedIn.value && to.path === '/login') return navigateTo('/')
})
```

- Après le login : `await useUserSession().fetch()` puis `navigateTo('/')`.
- Déconnexion : `await useUserSession().clear()` (appelle `DELETE /api/_auth/session`), pas besoin de route.

### En prod (Workers)

Les deux variables passent en secrets, en envoyant la valeur **par l'entrée standard** :

```bash
openssl rand -hex 32 | pnpm wrangler secret put NUXT_SESSION_PASSWORD
pnpm -s hash-password '<mot de passe>' | tr -d '\n' | pnpm wrangler secret put NUXT_ADMIN_PASSWORD_HASH
```

Les secrets survivent aux déploiements. Le hash scrypt par défaut (`n=16384`) tient dans la limite CPU du plan gratuit.

### Session longue (expiration glissante)

Par défaut, le cookie de session a une durée fixe. Pour rester connecté tant qu'on revient au moins une fois par semaine, on donne une durée au cookie et on le réécrit régulièrement : chaque `setUserSession` repart de zéro.

```ts
// nuxt.config.ts
runtimeConfig: {
  session: {
    password: '', // NUXT_SESSION_PASSWORD
    cookie: { maxAge: 60 * 60 * 24 * 7 }
  }
}
```

```ts
// shared/types/auth.d.ts : champ ajouté à la session
declare module '#auth-utils' {
  interface UserSession { refreshedAt?: number }
}
export {}
```

```ts
// server/middleware/auth.ts, avant le contrôle d'accès
const SESSION_TTL = 7 * 24 * 60 * 60 * 1000
const REFRESH_EVERY = 60 * 60 * 1000 // évite de réécrire le cookie à chaque requête

const session = await getUserSession(event)
if (session.user) {
  const age = Date.now() - (session.refreshedAt ?? Date.now())
  if (age > SESSION_TTL) {
    await clearUserSession(event)
    session.user = undefined
  } else if (!session.refreshedAt || age > REFRESH_EVERY) {
    await setUserSession(event, { refreshedAt: Date.now() }) // fusionné avec la session existante
  }
}
```

Le login pose aussi `refreshedAt: Date.now()`. Le `maxAge` seul ne suffit pas, car le contenu du cookie n'est pas daté. `refreshedAt` donne une expiration côté serveur, même si le navigateur garde le cookie.

**Retour à la page demandée** : le middleware client passe la route dans `?redirect=`. Sur `/login`, n'accepter que les chemins internes (`startsWith('/') && !startsWith('//')`) : `//site.com` mènerait vers un autre domaine.

**Expiration pendant l'écriture** : si la sauvegarde auto reçoit un 401, ne pas rediriger (le texte non sauvegardé serait perdu). Ouvrir une modale de mot de passe, qui appelle `POST /api/login` puis `useUserSession().fetch()`, puis relancer la sauvegarde.

## 6. Éditeur riche (UEditor) et contenu en JSON

`UEditor` (Nuxt UI v4) est un éditeur TipTap prêt à l'emploi. Stocker le JSON TipTap (format natif, sans perte) dans une colonne `text`.

```ts
// server/api/pages/[pageId].get.ts : param nommé explicitement, pas [id]
import type { JSONContent } from '@tiptap/core' // pnpm add @tiptap/core (même version que Nuxt UI)
import { eq } from 'drizzle-orm'
import { db, schema } from 'hub:db'

export default defineEventHandler(async (event) => {
  const pageId = getRouterParam(event, 'pageId')!
  const page = await db.query.pages.findFirst({ where: eq(schema.pages.id, pageId) })
  if (!page) throw createError({ status: 404, statusText: 'Page introuvable' })
  return { ...page, content: (page.content ? JSON.parse(page.content) : null) as JSONContent | null }
})
```

Côté écriture : `JSON.stringify(content)` dans le `PATCH`. Pour `PATCH`/`DELETE`, `.returning()` vide = 404, sans requête préalable.

```vue
<!-- app/pages/pages/[pageId].vue -->
<script setup lang="ts">
// Sans clé, Nuxt réutilise le composant d'une page à l'autre : les refs gardent l'ancien contenu
definePageMeta({ key: route => route.fullPath })

const route = useRoute('pages-pageId') // route typée
const { data: page, error } = await useFetch(`/api/pages/${route.params.pageId}`)
if (error.value) throw createError({ status: error.value.statusCode, fatal: true }) // page 404
const content = ref(page.value!.content)
</script>

<template>
  <UEditor v-model="content" content-type="json" placeholder="Écris ici…" />
</template>
```

- Sans `UEditorToolbar`, les raccourcis TipTap (Ctrl+B, `#`…) restent actifs.
- `@tiptap/vue-3` (cité dans la doc Nuxt UI) n'est pas importable sans l'installer : pnpm n'expose pas les dépendances transitives.

### Barre d'outils, menu « / », checklists, code coloré

Le slot de `UEditor` expose l'instance `editor`. Les `kind` des items (`mark`, `heading`, `taskList`, `codeBlock`, `undo`…) sont gérés par les handlers intégrés ; un tableau de tableaux crée des groupes séparés.

```bash
pnpm add @tiptap/extension-list @tiptap/extension-code-block-lowlight lowlight highlight.js @tiptap/vue-3
```

```vue
<script setup lang="ts">
import type { EditorSuggestionMenuItem, EditorToolbarItem } from '@nuxt/ui'
import CodeBlockLowlight from '@tiptap/extension-code-block-lowlight'
import { TaskItem, TaskList } from '@tiptap/extension-list'
import { VueNodeViewRenderer } from '@tiptap/vue-3'
import { createLowlight } from 'lowlight'
import csharp from 'highlight.js/lib/languages/csharp'
import CodeBlockView from '~/components/CodeBlockView.vue'

const lowlight = createLowlight({ csharp }) // n'importer que les langages utiles
const extensions = [
  // Node view : ajoute un sélecteur de langage au bloc
  CodeBlockLowlight.extend({ addNodeView: () => VueNodeViewRenderer(CodeBlockView) }).configure({ lowlight }),
  TaskList,
  TaskItem.configure({ nested: true })
]
const toolbarItems: EditorToolbarItem[][] = [
  [{ kind: 'mark', mark: 'bold', icon: 'i-lucide-bold' }, { kind: 'taskList', icon: 'i-lucide-list-checks' }]
]
const suggestionItems: EditorSuggestionMenuItem[][] = [
  [{ type: 'label', label: 'Blocs' }, { kind: 'codeBlock', label: 'Bloc de code', icon: 'i-lucide-square-code' }]
]
</script>

<template>
  <!-- codeBlock: false : remplacé par CodeBlockLowlight -->
  <UEditor v-slot="{ editor }" v-model="content" content-type="json" :starter-kit="{ codeBlock: false }" :extensions="extensions">
    <UEditorToolbar :editor="editor" :items="toolbarItems" class="sticky top-0 z-10 bg-default" />
    <UEditorSuggestionMenu :editor="editor" :items="suggestionItems" />
  </UEditor>
</template>
```

```vue
<!-- app/components/CodeBlockView.vue -->
<script setup lang="ts">
import { NodeViewContent, NodeViewWrapper, nodeViewProps } from '@tiptap/vue-3'

const props = defineProps(nodeViewProps)
const language = computed({
  get: () => props.node.attrs.language || 'auto',
  set: value => props.updateAttributes({ language: value === 'auto' ? null : value }) // null = détection
})
</script>

<template>
  <NodeViewWrapper class="relative">
    <USelect v-model="language" :items="[{ label: 'Auto', value: 'auto' }, { label: 'C#', value: 'csharp' }]" size="xs" class="absolute top-1.5 right-1.5" contenteditable="false" />
    <pre spellcheck="false"><NodeViewContent as="code" /></pre>
  </NodeViewWrapper>
</template>
```

- Ni les checklists (`ul[data-type="taskList"]`) ni les classes `hljs-*` ne sont stylées par `UEditor` : quelques règles CSS dans `main.css` (variables de couleur sous `.dark` pour le mode sombre).
- La détection automatique (langue `null`) est peu fiable sur du code court : proposer le choix explicite.
- ```` ```cs ```` + Entrée crée un bloc dans la langue donnée (alias highlight.js).
- Tab dans le code : `CodeBlockLowlight.configure({ enableTabIndentation: true, tabSize: 4 })` (désactivé par défaut).
- Paires auto-fermantes, Entrée qui garde l'indentation : un plugin `handleTextInput` (`@tiptap/pm/state`) + `addKeyboardShortcuts` dans `.extend()`, actifs seulement si `$from.parent.type.name === 'codeBlock'`. ⚠️ Redéfinir `Enter` ou `Backspace` **remplace** ceux du bloc d'origine (sortie après 3 Entrée…) : garder `const parent = this.parent?.()` et appeler `parent.Enter?.(props)` quand on ne gère pas le cas. Insérer avec `tr.insertText` : `insertContent` analyse la chaîne comme du HTML.

### Sauvegarde automatique

Debounce d'1 s sur `watch([title, content], …, { deep: true })`, une seule requête à la fois (`while (current) await current`), puis :

- `onBeforeRouteLeave` : attendre la sauvegarde en attente avant de changer de page.
- `beforeunload` : `event.preventDefault()` s'il reste une sauvegarde en attente (le navigateur demande confirmation).
- Ne pas rafraîchir l'état local avec la réponse : l'utilisateur a pu continuer à taper pendant la requête.

### Images : coller, glisser, bouton (Vercel Blob privé)

```bash
pnpm add @vercel/blob
pnpm dlx vercel blob create-store mon-app-images --access private --region dub1 --yes  # ajoute BLOB_READ_WRITE_TOKEN au projet
```

Le driver blob de NuxtHub ne gère que les stores publics (il relit les fichiers par leur URL) : pour un store privé, appeler `@vercel/blob` directement.

```ts
// server/api/images.post.ts : 4 Mo max, une requête vers une fonction Vercel est limitée à 4,5 Mo
const file = (await readFormData(event)).get('file') // vérifier File, type (pas de SVG) et taille
const pathname = `images/${crypto.randomUUID()}.png`
await put(pathname, file, { access: 'private', contentType: file.type })
return { src: `/${pathname}` }

// server/routes/images/[name].get.ts : protégée par le middleware d'auth
const result = await get(`images/${name}`, { access: 'private' }).catch(() => null)
if (result?.statusCode !== 200) throw createError({ status: 404 })
setResponseHeaders(event, { 'Content-Type': result.blob.contentType, 'Cache-Control': 'private, max-age=31536000, immutable' })
return result.stream
```

Côté éditeur (`UEditor` inclut déjà l'extension Image) :

- Coller / déposer : `editorProps.handlePaste` / `handleDrop`. Ignorer le contenu venu de l'éditeur (`text/html` contenant `data-pm-slice`, `moved`, type `application/x-prosemirror-slice`) : le navigateur y joint l'image comme fichier, elle serait réuploadée. `@tiptap/extension-file-handler` ne filtre pas ce cas au collage.
- Insertion après l'envoi : `view.dispatch(state.tr.insert(pos, state.schema.nodes.image.create({ src })))`, avec `pos` borné à `doc.content.size` (le document a pu changer).
- Bouton : surcharger le handler `image` (prop `handlers` de `UEditor`, sinon il demande une URL) pour ouvrir un `<input type="file">` caché ; il sert à la fois à la barre d'outils et au menu « / ».
- Erreur de l'API : lire `error.data.statusMessage` (le `statusText` HTTP est vide en HTTP/2).

### Tableaux

```bash
pnpm add @tiptap/extension-table   # même version que les autres @tiptap
```

`UEditor` n'a pas de handler pour les tableaux : on en déclare (prop `handlers`), et les items les appellent par leur clé dans `kind`. Typer les items avec `EditorToolbarItem<typeof handlers>` pour que ces `kind` soient acceptés.

```ts
import { TableKit } from '@tiptap/extension-table' // Table + TableRow + TableHeader + TableCell

const extensions = [TableKit.configure({ table: { resizable: false } })]

// Action grisée hors d'un tableau : can() échoue
function tableHandler(command: 'addRowAfter' | 'addColumnAfter' | 'deleteRow' | 'deleteColumn' | 'deleteTable') {
  return {
    canExecute: (editor: Editor) => editor.can()[command](),
    execute: (editor: Editor) => editor.chain().focus()[command](),
    isActive: () => false
  }
}
const handlers = {
  table: {
    canExecute: (editor: Editor) => editor.can().insertTable({ rows: 3, cols: 3, withHeaderRow: true }),
    execute: (editor: Editor) => editor.chain().focus().insertTable({ rows: 3, cols: 3, withHeaderRow: true }),
    isActive: (editor: Editor) => editor.isActive('table')
  },
  addRowAfter: tableHandler('addRowAfter'),
  deleteTable: tableHandler('deleteTable')
} satisfies EditorCustomHandlers

const toolbarItems: EditorToolbarItem<typeof handlers>[][] = [[{
  icon: 'i-lucide-table',
  items: [{ kind: 'table', label: 'Insérer un tableau' }, { kind: 'addRowAfter', label: 'Ajouter une ligne' }]
}]]
```

- Pas de style par défaut : bordures sur `th, td`, `margin: 0` sur leurs `p`, `.tableWrapper { overflow-x: auto }` pour le défilement sur mobile, `.selectedCell` pour la sélection de cellules.
- Un `<table>` HTML collé (depuis Notion, une page web) devient un tableau TipTap.
- Sous-menu dans la barre : un item sans `kind` avec `children` ; `execute(editor, item)` reçoit l'item, donc on peut y ajouter un champ (ex. `count`).
- Ajouter N colonnes : **pas** N fois `addColumnAfter()` dans une même `chain()` (une seule transaction, les suivantes échouent). Lancer N-1 `chain()…run()` puis renvoyer la dernière chaîne ; l'historique les regroupe en un seul Ctrl+Z.

### Contenu pré-rempli et extension maison

Pré-remplir une page côté serveur : construire le JSON TipTap avec de petites fonctions (`p()`, `h()`, `table()`…) et le stocker comme n'importe quel contenu. Le valider contre le schéma de l'éditeur, sans navigateur :

```ts
import { getSchema } from '@tiptap/core'
import { Node } from '@tiptap/pm/model'

const schema = getSchema([StarterKit, TableKit, TaskList, TaskItem]) // mêmes extensions que la page
Node.fromJSON(schema, json).check() // lève une erreur si un nœud ou un attribut est invalide
```

Partager ces modèles entre serveur et client (ex. un bloc inséré aussi par le menu « / » de l'éditeur) : les mettre dans `shared/utils/`. Nuxt 4 y auto-importe les exports, côté `app/` comme côté `server/`. Seuls les exports sont visibles : garder les petites fonctions (`p()`, `h()`…) non exportées pour ne pas polluer les auto-imports. Le code doit rester sans dépendance serveur (pas de `hub:db`, pas de `node:*`) ; un `import type` de `@tiptap/core` ne coûte rien.

Insérer un bloc depuis le menu « / » : un handler maison (`EditorCustomHandlers`) dont `execute` renvoie `editor.chain().focus().insertContent(blocs)`. `UEditorSuggestionMenu` a déjà supprimé le « / » tapé avant d'appeler le handler. Un `computed` pour les items permet d'afficher une section selon la page.

Vue dérivée d'un contenu (ex. un kanban construit à partir d'un tableau de la page) : lire le JSON TipTap directement (`content.find(n => n.type === 'table')`, texte d'une cellule = concaténation récursive des nœuds `text`, car une marque comme le gras coupe le texte en plusieurs nœuds). Pour modifier : copier le JSON (`JSON.parse(JSON.stringify(...))`, `structuredClone` échoue sur un proxy Vue), changer le nœud `text` visé, réassigner le `v-model` ; la sauvegarde auto suit. Afficher la vue **à la place** de l'éditeur (`v-if`/`v-else`) : l'éditeur remonté repart du contenu modifié.

Réagir au clic sur certains caractères (ex. faire tourner □ → ◧ → ■) : une `Extension` avec un plugin ProseMirror qui pose une décoration (`Decoration.inline`, classe CSS) sur chaque caractère, recalculée seulement si `tr.docChanged`, et un `handleClick` qui ne réagit que si `event.target` porte cette classe. La position reçue tombe avant **ou** après le caractère selon le côté du clic : tester `pos` et `pos - 1`.

### Poignée des blocs (glisser-déposer, « + »)

`UEditorDragHandle` (dépendance déjà incluse dans `@nuxt/ui`) affiche une poignée à gauche du bloc survolé. Les actions existent déjà dans les handlers de l'éditeur, exposés par le slot de `UEditor` : `suggestion` (insère un paragraphe « / » après le bloc, ce qui ouvre le menu « / »), `moveUp`, `moveDown`, `duplicate`, `delete`, tous appelés avec `{ pos }`.

```vue
<UEditor v-slot="{ editor, handlers }" ...>
  <UEditorDragHandle v-slot="{ ui, onClick }" :editor="editor" @node-change="selected = $event">
    <UButton icon="i-lucide-plus" :class="ui.handle()"
      @click="(e) => { e.stopPropagation(); handlers.suggestion.execute(editor, { pos: onClick()?.pos }).run() }" />
    <UDropdownMenu :items="items(editor, handlers)" :modal="false"
      @update:open="editor.chain().setMeta('lockDragHandle', $event).run()">
      <UButton icon="i-lucide-grip-vertical" :class="ui.handle()" />
    </UDropdownMenu>
  </UEditorDragHandle>
</UEditor>
```

Pièges : `onClick()` (slot) sélectionne le bloc et renvoie sa position, et `stopPropagation` évite un second appel par la poignée elle-même. `lockDragHandle` empêche la poignée de suivre la souris pendant que le menu est ouvert. Les handlers sont typés avec l'`Editor` de `@tiptap/vue-3`, pas celui de `@tiptap/core`. Pas de survol au doigt : masquer la poignée sur mobile (`class="max-sm:hidden"`).

## 7. Layout avec sidebar (UDashboard*)

Les composants `UDashboard*` de Nuxt UI donnent une sidebar redimensionnable, repliable et en tiroir sur mobile, sans CSS à écrire.

```vue
<!-- app/app.vue -->
<UApp>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</UApp>
```

```vue
<!-- app/layouts/default.vue -->
<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

// Clé fixe : n'importe quelle page peut rafraîchir la liste avec refreshNuxtData('pages')
const { data: pages } = await useFetch('/api/pages', { key: 'pages' })
const items = computed<NavigationMenuItem[]>(() => (pages.value ?? []).map(page => ({
  label: page.title, icon: 'i-lucide-file-text', to: `/pages/${page.id}`
})))
</script>

<template>
  <UDashboardGroup>
    <UDashboardSidebar resizable collapsible>
      <template #header="{ collapsed }">…</template>
      <template #default="{ collapsed }">
        <UNavigationMenu :items="items" :collapsed="collapsed" orientation="vertical" />
      </template>
      <template #footer="{ collapsed }">…</template>
    </UDashboardSidebar>
    <slot />
  </UDashboardGroup>
</template>
```

```vue
<!-- chaque page : un panneau, avec la navbar (qui porte le bouton mobile de la sidebar) -->
<UDashboardPanel>
  <template #header>
    <UDashboardNavbar title="Accueil">
      <template #right><!-- actions --></template>
    </UDashboardNavbar>
  </template>
  <template #body>…</template>
</UDashboardPanel>
```

- Page sans layout (ex. `/login`) : `definePageMeta({ layout: false })`.
- Après une création, un renommage ou une suppression : `await refreshNuxtData('pages')`.
- Le lien actif est surligné automatiquement par `UNavigationMenu` (`aria-current="page"`).
- Sidebar repliée : ajouter `tooltip` sur `UNavigationMenu` (sinon aucun nom au survol) ; la barre de défilement (Windows) mange la colonne d'icônes et coupe le surlignage → la masquer en mode replié avec `v-model:collapsed` et `:ui="{ body: collapsed ? '[scrollbar-width:none]' : undefined }"`.

### Recherche Ctrl+K (UDashboardSearch)

Une palette de commandes branchée sur le `UDashboardGroup` : raccourci `meta_k` (Ctrl+K sous Windows/Linux), recherche floue (Fuse) côté client, navigation au clavier.

```vue
<script setup lang="ts">
import type { CommandPaletteItem } from '@nuxt/ui'

const searchGroups = computed(() => [{
  id: 'pages', // id requis
  label: 'Pages',
  items: (pages.value ?? []).map((page): CommandPaletteItem => ({
    label: page.title, icon: 'i-lucide-file-text', to: `/pages/${page.id}`
  }))
}])
</script>

<template>
  <UDashboardGroup>
    <UDashboardSidebar v-model:collapsed="collapsed" collapsible>
      <template #default>
        <UDashboardSearchButton label="Rechercher" :collapsed="collapsed" :tooltip="collapsed" />
        …
      </template>
    </UDashboardSidebar>
    <!-- color-mode=false : retire le groupe « thème » ajouté par défaut -->
    <UDashboardSearch :groups="searchGroups" :color-mode="false" placeholder="Rechercher une page…">
      <template #empty>Aucune page trouvée</template>
    </UDashboardSearch>
    <slot />
  </UDashboardGroup>
</template>
```

- Choisir un item avec `to` navigue et ferme la palette.
- Ne pas passer des `NavigationMenuItem` tels quels : erreur de type (`chip`), reconstruire `{ label, icon, to }`.
- Textes en anglais par défaut (pas de `locale` sur `UApp`) : `placeholder` et slot `#empty`.

### Arborescence dans la sidebar (sous-pages)

Une colonne `parent_id` nullable (sans clé étrangère : c'est l'API qui décide quoi faire des enfants à la suppression), et l'arbre est construit côté client à partir de la liste à plat. `UNavigationMenu` vertical gère les `children` récursifs : avec un `to`, le libellé reste un lien et seul le chevron replie / déplie.

```ts
const toItem = (page: Page): NavigationMenuItem => {
  const children = pages.filter(child => child.parentId === page.id).map(toItem)
  return {
    label: page.title,
    to: `/pages/${page.id}`,
    children: children.length ? children : undefined, // [] afficherait un chevron vide
    defaultOpen: openIds.has(page.id) // parents de la page affichée
  }
}
const items = pages.filter(page => !page.parentId || !ids.has(page.parentId)).map(toItem) // orphelins à la racine
```

Côté serveur, les descendants (pour refuser une boucle ou propager un changement à toute la branche) avec une CTE récursive :

```ts
const rows = await db.all<{ id: string }>(sql`
  WITH RECURSIVE tree(id) AS (
    SELECT id FROM pages WHERE parent_id = ${pageId}
    UNION SELECT pages.id FROM pages JOIN tree ON pages.parent_id = tree.id
  )
  SELECT id FROM tree`)
```

- Déplacer : un `USelectMenu` « page parente » (recherche intégrée, `value-key="value"`) plutôt que du glisser-déposer, que `UNavigationMenu` ne gère pas. Une valeur sentinelle (`'root'`) pour « racine » : éviter `null` comme valeur d'item.
- `defaultOpen` ne joue qu'au premier rendu : naviguer ensuite vers une page profonde ne rouvre pas sa branche.
- Sidebar repliée (`collapsed`) : les enfants ne s'affichent pas, sauf avec la prop `popover`.

### Dates relatives (« il y a 2 heures »)

`<NuxtTime>` (intégré à Nuxt) : rendu côté serveur puis recalé à l'hydratation, sans avertissement d'écart serveur / client, contrairement à un `Intl.RelativeTimeFormat` maison.

```vue
<NuxtTime :datetime="page.updatedAt" relative locale="fr" />
```

### Préférence par appareil (useCookie)

Pour un réglage d'affichage propre à chaque poste (ex. un filtre Perso / Pro), un cookie plutôt que `localStorage` : il est lu pendant le rendu serveur, donc la page arrive déjà filtrée, sans saut à l'hydratation.

```ts
// app/composables/useSpace.ts
export function useSpace() {
  return useCookie<'perso' | 'pro'>('space', { default: () => 'perso', maxAge: 60 * 60 * 24 * 365, sameSite: 'lax' })
}
```

- Les refs `useCookie` de même nom sont synchronisées entre composants : modifier la valeur dans une page met à jour la sidebar du layout.
- Le filtrage se fait côté client sur la liste déjà chargée (`computed`) : pas de nouvelle requête au changement.
- `UTabs` avec `:content="false"` fait un sélecteur à onglets compact (`v-model` sur la valeur).

### Thème : couleurs, police, mode sombre

Palettes maison dans `@theme static` (sans `static`, Tailwind ne génère pas les variables qu'aucune classe n'utilise, or Nuxt UI les lit via `var()`), puis branchées sur les alias de Nuxt UI dans `app.config.ts`.

```css
/* app/assets/css/main.css */
@theme {
  --font-sans: "JetBrains Mono", ui-monospace, monospace; /* téléchargée au build par @nuxt/fonts (inclus dans Nuxt UI) */
}
@theme static {
  --color-lagon-50: #dffbff;
  /* … 100 à 900 … */
  --color-lagon-950: #001f25;
}
/* Jetons sémantiques : dans la même couche que Nuxt UI, déclarée après */
@layer theme {
  :root, .dark {
    --ui-radius: 0;
    --ui-bg: var(--ui-color-neutral-950);
    --ui-text-muted: var(--ui-color-neutral-400);
  }
}
```

```ts
// app.config.ts
export default defineAppConfig({
  ui: {
    colors: { primary: 'lagon', neutral: 'terminal' },
    button: { slots: { base: 'uppercase' } } // surcharge globale d'un slot ; class="normal-case" au cas par cas
  }
})
```

- **Police** : déclarer la famille dans `@theme` suffit, `@nuxt/fonts` la télécharge au build et la sert depuis l'app (aucun appel à Google côté client, utile derrière un proxy).
- **Mode sombre forcé** : `colorMode: { preference: 'dark', fallback: 'dark', storageKey: '…' }` dans `nuxt.config.ts`. Une nouvelle `storageKey` ignore une préférence déjà stockée par le navigateur.
- **Couleur primaire dynamique** : `useAppConfig().ui.colors.primary = 'ambre'` dans un plugin (avec `watch`) change toute l'interface. Les variables sont générées par un `computed` sur l'app config, clonée par requête côté serveur : pas de fuite entre utilisateurs, pas de flash si la valeur vient d'un cookie.
- **Primaire en sombre** = nuance 400 (500 en clair) ; le texte des boutons pleins est `--ui-text-inverted`.

## 8. Sauvegardes (Turso + Vercel Blob)

Un script Node lancé à la main : dump SQL horodaté de la base, et copie incrémentale des fichiers Blob, vers un dossier `backups/` du repo, ignoré par git.

```jsonc
// package.json : BLOB_READ_WRITE_TOKEN lu depuis .env.local (`vercel env pull`)
"backup": "node --env-file-if-exists=.env.local scripts/backup.mjs"
```

```js
// scripts/backup.mjs (extrait)
import { execFile } from 'node:child_process'
import { promisify } from 'node:util'
import { get, list } from '@vercel/blob'

// Base : la CLI turso (connectée) produit un dump SQL complet
const { stdout: dump } = await promisify(execFile)('turso', ['db', 'shell', 'mon-app', '.dump'], { maxBuffer: 512 * 1024 * 1024 })
if (!dump.trimEnd().endsWith('COMMIT;')) throw new Error('Dump incomplet')

// Blob privé : list() pour l'inventaire (paginé), get() pour le contenu
let cursor
do {
  const page = await list({ prefix: 'images/', cursor })
  for (const blob of page.blobs) {
    const result = await get(blob.pathname, { access: 'private' })
    // écrire Buffer.from(await new Response(result.stream).arrayBuffer())
  }
  cursor = page.cursor
} while (cursor)
```

- Dossier : `join(import.meta.dirname, '../../backups')`, et `backups/` dans le `.gitignore` (contenu privé).
- Dumps horodatés (`mon-app-2026-10-21T20-14.sql`) : l'ordre alphabétique est l'ordre chronologique, on supprime les plus anciens au-delà de N.
- Fichiers Blob aux noms uniques (UUID) jamais réécrits : on ne télécharge que ceux absents du dossier.
- **Restaurer** : `turso db create mon-app-restore`, puis `turso db shell mon-app-restore < dump.sql` ; pointer `TURSO_DATABASE_URL` / `TURSO_AUTH_TOKEN` (section 4 bis) vers la nouvelle base et redéployer.
- Tester une restauration une fois, dans une base jetable (`turso db destroy … --yes` ensuite).

## 9. Tags libres (colonne JSON + UInputMenu)

Des tags sans table dédiée : un tableau JSON dans la ligne. Ça suffit tant qu'on filtre côté client (quelques centaines de pages).

```ts
// server/db/schema.ts
tags: text('tags', { mode: 'json' }).$type<string[]>().notNull().default([]),
```

La migration générée (`ALTER TABLE … ADD tags text DEFAULT '[]' NOT NULL`) remplit les lignes existantes. Drizzle sérialise et parse le JSON lui-même.

Côté API, valider et normaliser (sinon « Unity » et « unity » font deux tags) :

```ts
if (tags !== undefined && (!Array.isArray(tags) || tags.length > 20 || tags.some(t => typeof t !== 'string' || !t.trim() || t.length > 40))) {
  throw createError({ status: 400, statusText: 'Tags invalides' })
}
const normalized = tags && [...new Set(tags.map(t => t.trim().toLowerCase()))]
```

Côté page, `UInputMenu` en mode multiple avec création :

```vue
<script setup lang="ts">
const tags = ref<string[]>(page.value.tags)
// Suggestions : tous les tags déjà utilisés
const tagItems = computed(() => [...new Set([...pages.value.flatMap(p => p.tags), ...tags.value])].sort())
function addTag(tag: string) {
  const t = tag.trim().toLowerCase() // même normalisation que l'API
  if (t && !tags.value.includes(t)) tags.value = [...tags.value, t]
}
</script>

<template>
  <UInputMenu v-model="tags" :items="tagItems" multiple create-item placeholder="Ajouter un tag…" @create="addTag" />
</template>
```

- `create-item` affiche « Créer … » quand la saisie ne correspond à aucune suggestion, et Entrée le déclenche. L'ajout au modèle se fait dans `@create`, le composant ne le fait pas.
- Filtre par plusieurs tags (cumulatif) : `pages.filter(p => selected.every(t => p.tags.includes(t)))`.
- Pour une recherche par tag dans `UCommandPalette`, ajouter les tags au `suffix` de l'item : ils font partie du texte cherché.

## 10. Serveur MCP dans l'app (Claude Code)

Exposer les données de l'app à Claude Code via MCP (Streamable HTTP), sur le même domaine que l'app. SDK `@modelcontextprotocol/server` v2 : `createMcpHandler` prend une `Request` web et rend une `Response`, ça se branche directement dans un handler h3.

```bash
pnpm add @modelcontextprotocol/server zod
```

```ts
// server/routes/mcp.ts : hors de /api/, donc hors du middleware de session
import { createHash, timingSafeEqual } from 'node:crypto'
import { createMcpHandler, McpServer } from '@modelcontextprotocol/server'
import { z } from 'zod'

function buildServer() {
  const server = new McpServer({ name: 'mon-app', version: '0.1.0' }, { instructions: 'Ce que contient l\'app, pour le modèle' })
  server.registerTool('get_item', {
    description: 'Lit un élément', // décrire précisément : le modèle s'appuie dessus
    inputSchema: z.object({ id: z.string() }),
    annotations: { readOnlyHint: true }
  }, async ({ id }) => ({ content: [{ type: 'text', text: JSON.stringify({ id }) }] }))
  return server
}

// Stateless (défaut) : une instance par requête, adapté au serverless
const handler = createMcpHandler(() => buildServer())

export default defineEventHandler((event) => {
  const token = getHeader(event, 'authorization')?.match(/^Bearer (.+)$/)?.[1]
  const expected = Buffer.from(useRuntimeConfig(event).mcpTokenHash, 'hex')
  const hash = token && createHash('sha256').update(token).digest()
  if (!hash || hash.length !== expected.length || !timingSafeEqual(hash, expected)) {
    throw createError({ status: 401, statusText: 'Jeton invalide' })
  }
  return handler.fetch(toWebRequest(event))
})
```

- **Jeton** : `randomBytes(32).toString('base64url')`, seul son SHA-256 est en variable d'environnement (`NUXT_MCP_TOKEN_HASH` → `runtimeConfig.mcpTokenHash`). Pour un jeton aléatoire, SHA-256 suffit ; scrypt (fait pour les mots de passe) coûterait ~100 ms par appel.
- **Plusieurs postes** (perso, pro) : un jeton par poste, hash séparés par des virgules dans la même variable ; on compare le hash reçu à chacun (`split(',').some(...)`). Révoquer un poste = retirer son hash et redéployer.
- **Côté Claude Code** (scope user : disponible dans tous les repos) :
  `claude mcp add --scope user --transport http mon-app https://mon-app.vercel.app/mcp --header "Authorization: Bearer <jeton>"`
- Une erreur levée dans un outil revient au modèle comme résultat `isError` avec son message : écrire des messages actionnables.
- Test sans client : `curl -X POST …/mcp -H 'Accept: application/json, text/event-stream' -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'` (réponse en SSE, lignes `data:`).

### Contenu TipTap ↔ Markdown côté serveur

Le modèle travaille en Markdown, pas en JSON TipTap. `@tiptap/markdown` convertit sans éditeur ni DOM :

```ts
import { MarkdownManager } from '@tiptap/markdown'
import StarterKit from '@tiptap/starter-kit'
// + les mêmes extensions que l'éditeur : Image, TaskList / TaskItem, TableKit…
const manager = new MarkdownManager({ extensions: [StarterKit /* … */] })
manager.serialize(json) // → Markdown
manager.parse(markdown) // → JSON TipTap
```

- Aller-retour sans perte vérifié : titres, gras, blocs de code avec langage, checklists, tableaux, images, citations.
- Une extension avec NodeView Vue (ex. bloc de code personnalisé) ne s'importe pas côté serveur : utiliser l'extension de base **de même nom** (`codeBlock` de StarterKit), le JSON est identique.
- Les paquets TipTap déjà tirés par `@nuxt/ui` (`@tiptap/markdown`, `@tiptap/starter-kit`, `@tiptap/extension-image`) sont à ajouter en dépendances directes (pnpm strict).
- Ajouter en fin de page = concaténer `doc.content`.
- **Modifier un passage** (outil façon « rechercher / remplacer ») : sérialiser **chaque bloc racine séparément** et les joindre par `\n\n` (le même Markdown est renvoyé à la lecture, pour que le passage recopié corresponde). Trouver les blocs touchés par le passage, ne reparser que ceux-là, garder les autres nœuds JSON tels quels. L'aller-retour n'est pas neutre sur tout (espaces en fin de cellule supprimés, puce vide → paragraphe, `www.site.fr` devient un lien) : reconvertir toute la page altérerait des blocs non modifiés.
- Refuser un passage introuvable ou présent plusieurs fois, avec un message qui dit quoi faire (« relire la page », « allonger le passage »).

### Contrôle de version (écritures concurrentes)

Un autosave qui renvoie toute la page écrase sans bruit une modification faite ailleurs (autre appareil, API, MCP). Contrôle optimiste avec `updatedAt` :

```ts
// API PATCH : le client envoie la version qu'il a chargée
if (baseUpdatedAt && baseUpdatedAt !== current.updatedAt) {
  throw createError({ status: 409, statusText: 'Page modifiée ailleurs' })
}
```

Côté client : garder `baseUpdatedAt` (valeur chargée, puis `updatedAt` renvoyé par chaque sauvegarde réussie) ; sur 409, garder le texte à l'écran et proposer « Recharger » ou « Écraser » (renvoyer sans `baseUpdatedAt`).

## Arborescence

```
mon-app/
├─ app/
│  ├─ app.vue
│  ├─ assets/css/main.css
│  └─ pages/index.vue
├─ server/
│  ├─ api/pages/index.get.ts
│  └─ db/
│     ├─ schema.ts
│     └─ migrations/sqlite/   # généré, commité
├─ .data/                     # base locale, ignorée par git
├─ eslint.config.mjs
├─ nuxt.config.ts
└─ wrangler.jsonc
```

## Pièges rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| `nuxt prepare` plante : `rolldown-plugin-dts … useCaseSensitiveFileNames` | TypeScript 7 installé | `pnpm add -D typescript@~5.9` |
| `WARN [Icon] Collection lucide is not found locally` | icônes chargées depuis l'API Iconify | `pnpm add -D @iconify-json/lucide` |
| `wrangler login` : « You are logged in with an API Token » | `CLOUDFLARE_API_TOKEN` défini (ex. `~/.bashrc`) | utiliser le token, pas besoin de login |
| `d1 create` ajoute un 2ᵉ binding au nom de la base (`mon_app`), parfois avec `"remote": true` | nom proposé par défaut par wrangler | garder une seule entrée, binding `DB`, sans `remote` |
| Juste après le 1er déploiement : page affichée mais fichiers `/_nuxt/*.js` en 404, boutons inertes | fichiers statiques pas encore propagés, ou page restée ouverte pendant le déploiement | attendre quelques secondes, recharger avec **Ctrl+Shift+R** |
| `pnpm deploy` ne lance pas le build | commande intégrée de pnpm | `pnpm run deploy` |
| `nuxt dev` : « Another Nuxt dev server is already running » | ancien serveur resté en arrière-plan | `kill <PID>` indiqué dans le message |
| En prod, `/api/_auth/session` en 500, log `Empty password` ; tout mot de passe refusé | `wrangler secret put` lancé sans terminal interactif (ex. `!` dans Claude Code) : secret enregistré **vide**, sans erreur | renvoyer la valeur par stdin : `echo … \| wrangler secret put NOM` |
| Hash tronqué / login toujours refusé en local | `$` du hash interprétés dans `.env` | mettre la valeur entre quotes simples |
| Erreur 500 en prod sans détail | — | `pnpm wrangler tail <worker> --format pretty` pendant qu'on recharge |
| Vercel : URL `mon-app-<suffixe>.vercel.app` au lieu de `mon-app.vercel.app` | sous-domaine déjà pris par un autre compte | renommer le projet ou ajouter un domaine dans les réglages |
| Valeur de `.env` tronquée une fois passée à `vercel env add` | `$` interprétés si on source `.env` avec des valeurs sans quotes | quotes simples dans `.env`, ou transmettre la valeur brute |
| Vercel : déploiements Git en « Error » en 3 s, `nuxt: command not found` | Root Directory du projet à `.` alors que l'app est dans un sous-dossier | Root Directory = `src` (section 4 bis) |
| `.env.example` ignoré par git après `vercel link` ou `vercel blob create-store` | la CLI ajoute `.env*` au `.gitignore` | retirer la ligne (`.env` et `.env.*` suffisent) |
| `vercel logs --since 2h` : « outside the available retention » | plan Hobby : 30 min de logs | reproduire en local (`nuxt dev`) |
| Classe Tailwind sans effet sur un élément de `UEditor` (ex. `pt-10` sur un `pre`) | le thème cible `[&_pre]:…` depuis le parent, plus spécifique | suffixe `!` : `max-sm:pt-10!` |
| Barre d'actions qui déborde sur mobile | libellés des boutons | `:ui="{ label: 'max-sm:hidden' }"` + `aria-label` |
| Mode sombre terne : textes surchargés restent ceux du mode clair | `:root { --ui-… }` hors `@layer` : une règle hors couche bat toujours celles de `@layer theme`, dont `.dark` de Nuxt UI | déclarer les surcharges dans `@layer theme`, et les redéclarer sous `.dark` |
| `turso db create --from-dump dump.sql` : base créée **vide**, sans erreur | — | créer la base vide puis `turso db shell <base> < dump.sql` |
| Markdown de `@tiptap/markdown` plein de `&amp;`, `&lt;` (ex. `List&lt;int&gt;`), passage recopié introuvable | `serialize` encode `& < >` dans tout texte hors code (décodés au `parse`) | remplacer la méthode `encodeTextForMarkdown` de l'instance : n'encoder que `&` devant une entité et `>` en début de ligne (sans extension HTML, `<` reste du texte) |

## Références

- NuxtHub : <https://hub.nuxt.com/docs/database>
- Nuxt UI : <https://ui.nuxt.com/docs/getting-started/installation/nuxt>
- Nitro, preset Cloudflare : <https://nitro.build/deploy/providers/cloudflare>
- Wrangler, D1 : <https://developers.cloudflare.com/d1/wrangler-commands/>
- NuxtHub sur Vercel / Turso : <https://hub.nuxt.com/docs/database>
- Nitro, preset Vercel : <https://nitro.build/deploy/providers/vercel>
