# Site Sol Distribuidora

Site de www.distribuidorasol.com.br. Hospedado na Davet (Apache + PHP) como
site estático exportado deste projeto.

## Trabalhar em outra máquina

Requisitos: Node.js 22.13 ou mais novo, Git e, para publicar, o WinSCP.

```bash
git clone https://github.com/Marketing-Sol/Site-Principal-Sol-Distribuidora.git
cd Site-Principal-Sol-Distribuidora
npm install
npm run dev
```

O código do site fica em `app/` (`app/site.tsx` tem as páginas, `app/globals.css`
os estilos e `app/tracking.ts` o rastreamento do GTM/GA4). As imagens ficam em
`public/`.

## Publicar na Davet

1. Gerar o build: `npm run build`
2. Subir o servidor do build em outro terminal: `npx vinext start --port 4173`
3. Exportar o site estático: `node scripts/export-davet.mjs` (cria `davet-out/`
   com as páginas, o `.htaccess`, os payloads `_rsc/` e `api/contato.php`)
4. Conferir antes de subir: `node scripts/serve-davet-local.mjs davet-out 8090`
   e abrir http://localhost:8090 (o formulário não envia leads nessa prévia)
5. No WinSCP (FTP, `ftp.distribuidorasol.com.br`, porta 21), enviar todo o
   conteúdo de `davet-out/` para a raiz do site, substituindo os arquivos.

O ID do GTM (GTM-K4ZPB6FJ) está em `app/layout.tsx`. O container do GTM é gerado
por `scripts/gtm-container-ga4.mjs`.

---

## Base técnica (vinext)

A clean full-stack starter running on
[vinext](https://github.com/cloudflare/vinext), with optional Cloudflare D1 and
Drizzle support.

## Prerequisites

- Node.js `>=22.13.0`

## Quick Start

```bash
npm install
npm run dev
npm run build
```

This starter does not use `wrangler.jsonc`.

## Included Shape

- edit site code under `app/`
- `.openai/hosting.json` declares optional Sites D1 and R2 bindings
- `vite.config.ts` simulates declared bindings for local development
- `db/schema.ts` starts intentionally empty
- `examples/d1/` contains an optional D1 example surface
- `drizzle.config.ts` supports local migration generation when needed

## Workspace Auth Headers

OpenAI workspace sites can read the current user's email from
`oai-authenticated-user-email`.

SIWC-authenticated workspace sites may also receive
`oai-authenticated-user-full-name` when the user's SIWC profile has a non-empty
`name` claim. The full-name value is percent-encoded UTF-8 and is accompanied by
`oai-authenticated-user-full-name-encoding: percent-encoded-utf-8`.

Treat the full name as optional and fall back to email when it is absent:

```tsx
import { headers } from "next/headers";

export default async function Home() {
  const requestHeaders = await headers();
  const email = requestHeaders.get("oai-authenticated-user-email");
  const encodedFullName = requestHeaders.get("oai-authenticated-user-full-name");
  const fullName =
    encodedFullName &&
    requestHeaders.get("oai-authenticated-user-full-name-encoding") ===
      "percent-encoded-utf-8"
      ? decodeURIComponent(encodedFullName)
      : null;

  const displayName = fullName ?? email;
  // ...
}
```

## Optional Dispatch-Owned ChatGPT Sign-In

Import the ready-to-use helpers from `app/chatgpt-auth.ts` when the site needs
optional or required ChatGPT sign-in:

- Use `getChatGPTUser()` for optional signed-in UI.
- Use `requireChatGPTUser(returnTo)` for server-rendered pages that should send
  anonymous visitors through Sign in with ChatGPT.
- Use `chatGPTSignInPath(returnTo)` and `chatGPTSignOutPath(returnTo)` for
  browser links or actions.
- Pass a same-origin relative `returnTo` path for the destination after sign-in
  or sign-out. The helper validates and safely encodes it.
- Mark protected pages with `export const dynamic = "force-dynamic"` because
  they depend on per-request identity headers.

Dispatch owns `/signin-with-chatgpt`, `/signout-with-chatgpt`, `/callback`, the
OAuth cookies, and identity header injection. Do not implement app routes for
those reserved paths. Routes that do not import and call the helper remain
anonymous-compatible.

SIWC establishes identity only; it does not prove workspace membership. Use the
Sites hosting platform's access policy controls for workspace-wide restrictions,
or enforce explicit server-side membership or allowlist checks.

Use SIWC for account pages, user-specific dashboards, saved records, and write
actions tied to the current ChatGPT user. Leave public content anonymous.

## Useful Commands

- `npm run dev`: start local development
- `npm run build`: verify the vinext build output
- `npm test`: build the starter and verify its rendered loading skeleton
- `npm run db:generate`: generate Drizzle migrations after schema changes

## Learn More

- [vinext Documentation](https://github.com/cloudflare/vinext)
- [Drizzle D1 Guide](https://orm.drizzle.team/docs/get-started/d1-new)
