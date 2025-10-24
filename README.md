
# SEOScribe — Next.js + shadcn/ui Frontend (App Router)

Production-ready starter wired to your Cloudflare Worker backend.

## 1) Quickstart (Local)

```bash
# 1) Clone & install
unzip seoscribe-next-shadcn.zip && cd seoscribe-next-shadcn
npm i

# 2) Configure env
cp .env.example .env.local
# (optional) change NEXT_PUBLIC_API_URL if needed

# 3) Run
npm run dev
# open http://localhost:3000
```

## 2) Deploy (Vercel)

```bash
# from project root
npm run build
# push to GitHub
git init
git add .
git commit -m "feat: next.js + shadcn/ui frontend"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
# then import the repo in vercel.com and set NEXT_PUBLIC_API_URL env
```

## 3) Pages included

- `/` Home (hero, features, pricing CTA)
- `/article-writer`, `/ai-writer`, `/writing-tool` — landing pages with Demo component wired to your Worker endpoint
- `/pricing`
- `/blog`
- `/terms`, `/privacy`

All UI built using **shadcn style** components locally (no runtime dependency on the CLI).

## 4) API wiring (to your Worker)

`lib/api.ts` uses `NEXT_PUBLIC_API_URL` (defaults to `https://seoscribe.frank-couchman.workers.dev`). It POSTs to `/v1/generate-draft` for the demo flow.

Update or add more functions mirroring your Worker routes.

## 5) Claude Pro + MCP + Playwright (give Claude “eyes”)

### A. Install Claude Desktop (Pro plan is fine)
- Open **Settings → Extensions** and add a new MCP server:
  - **Command**: `npx`
  - **Args**: `@playwright/mcp@latest`

This creates a “playwright” tool inside Claude.

Alternatively, create `.mcp/config.json` with:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

### B. Sanity check prompt (inside Claude Desktop)
```
Using the playwright MCP:
1) Open http://localhost:3000
2) Click “Try Demo” or go to /article-writer
3) Type “Best AI writer for agencies” as topic, submit
4) Read back the generated title and first H2.
5) Report any console errors and missing aria-labels.
```

### C. More useful MCP prompts
- **SEO audit**
  > Visit /article-writer and /ai-writer. Extract <title>, meta description, canonical, H1–H3, list of internal links. Flag duplicates or missing tags and propose fixes.

- **Conversion check**
  > Scroll the home page. Do the CTA buttons remain visible? Count clicks to reach the demo form. Suggest microcopy to reduce friction.

- **Regression**
  > Navigate the app and capture a PDF of each page (if pdf capability enabled).

## 6) Netlify or Vercel?

Prefer **Vercel** for Next.js. If using Netlify, enable Next.js runtime in the build settings.
* Build command: `npm run build`
* Publish directory: `.next` (Netlify adapter may vary)

## 7) Styling and UX

- Tailwind tokens in `styles/globals.css` (easy theming)
- Components in `components/ui/*`
- Sections in `components/sections/*`

## 8) Supabase / Stripe / Auth

This starter doesn’t include full auth/Stripe wiring. Add pages & server actions as needed, and use your Worker as the single API surface. Expose _only_ safe keys on the client (NEXT_PUBLIC_).

---

**You’re ready to ship.** Start Claude Desktop and ask it to drive the app via the Playwright MCP for QA and SEO checks.
