# superbinah-site — agent instructions

**Policy:** this repository adopts the Superbinah shared agent instructions, [`perelmananna/superbinah` AGENTS.md](https://github.com/perelmananna/superbinah/blob/main/AGENTS.md) (policy 1.0 or later, as on `main`). Read it before work. Tracking: [SB-151](https://superbinah.atlassian.net/browse/SB-151).

**Precedence:** where the shared instructions and this file differ, follow the stricter rule. If both cannot be followed, stop and report the conflict.

## This repository

- **What it is:** the Superbinah studio website, superbinah.ai: Home, Projects, one page per project (so far only iMitzvah, which links its prototype at imitzvah.vercel.app), Contact, 404 and sitemap. The repository is public.
- **Stack:** Node 18 or later with no dependencies. `build.js` reads `content/site.json` and `content/projects/*.json` and writes `dist/`. `static/` holds `styles.css`, images and the favicon. `middleware.js` (Vercel Routing Middleware) puts `/projects/<slug>/prototype` behind a guest sign-in; it reads the environment variables `GUEST_USERNAME` and `GUEST_PASSWORD` (names only; never record their values).
- **Build and preview:** `node build.js`, then `npx serve dist` (or `npm run preview`). There are no automated tests; check the built pages in `dist/`.
- **Branches:** `main` is production. Topic branches merge into `main` by pull request.
- **Deploys:** Vercel project `superbinah-site` builds every push to `main` using `vercel.json` (build `node build.js`, output `dist`, clean URLs, security headers). Domains superbinah.ai and www.superbinah.ai per the README. A push to `main` is a production release: it needs the Product Owner's approval.
- **Adding a project:** follow the README ("Add a project").
- **Names on the site:** since 2 December 2026 (Anna, SB-151) the site text writes "Superbinah" with a capital S, reversing the text part of commit afeab97 (21 November 2026). The logo SVG and PNG files were not changed; check them against the Figma masters before editing them.

## Working rules

- **Ownership:** the Jira issue owner implements. Others may review; they do not implement the same change. Record owner, branch and scope in Jira before changing files.
- **Names:** write "Superbinah" (capital S) in running text and in the logo. Write "iMitzvah" in running text; "imitzvah" (lowercase) only in the logo or wordmark. Write "handoff" as one word.
- **Changes:** work on a branch and propose changes to `main` by pull request. Merge only with the Product Owner's approval. Never force-push or overwrite another agent's work.
- **Secrets:** never put credentials in commits, Jira, Confluence, prompts or handoffs.

## Standards to follow

- [superbinah — Content Standards](https://superbinah.atlassian.net/wiki/spaces/superbinah/pages/16580660)
- [superbinah — UI Standards](https://superbinah.atlassian.net/wiki/spaces/superbinah/pages/16678957)
- [superbinah — Glossary](https://superbinah.atlassian.net/wiki/spaces/superbinah/pages/17858576)
- For the iMitzvah project page: [imitzvah — Content Standards](https://superbinah.atlassian.net/wiki/spaces/superbinah/pages/16252947), [imitzvah — UI Standards](https://superbinah.atlassian.net/wiki/spaces/superbinah/pages/16875557) and [imitzvah — Glossary](https://superbinah.atlassian.net/wiki/spaces/superbinah/pages/18546689)

Where a standards page and an older instruction disagree, the newer dated decision wins; report the conflict.

Last updated: 2 December 2026
