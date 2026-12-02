# privacy-site

Privacy policies for all Rangawak apps, served by the Cloudflare Worker `privacy`:
https://privacy.rangawak.workers.dev/

`public/` is the master copy. Every deploy replaces the whole site with the current contents of `public/`.

**Deploy = push to `main`.** The Worker is connected to this repo (Workers Builds); Cloudflare runs `npx wrangler deploy` on each push, using `wrangler.jsonc`. Manual dashboard uploads are no longer needed, and would be overwritten by the next push.

## Layout

```
privacy-site/
├── public/                              ← everything here is deployed
│   ├── index_.html                      list of all policies (renamed so the bare domain shows no index)
│   └── dimme_privacy.html               DimMe
├── template_privacy.html                starting point for a new app (not deployed)
├── wrangler.jsonc                       Cloudflare deploy config (serves public/)
└── README.md
```

## Live URLs (give Play Console the URL without .html)

| App | Package | Privacy URL |
|---|---|---|
| DimMe | com.rangawak.dimme | https://privacy.rangawak.workers.dev/dimme_privacy |

## Add a new app

1. Copy `template_privacy.html` to `public/<appname>_privacy.html` (lowercase app name, e.g. `dimme_privacy.html`).
2. Replace `{{APP_NAME}}` and `{{DATE}}`, fix the data/permission sections, delete the TEMPLATE comment.
3. Add a link in `public/index_.html` and a row in the table above.
4. Commit and push to `main`; Cloudflare deploys automatically (watch Workers & Pages → `privacy` → Deployments).
5. Open the new URL and the existing ones to check they all load.

## Edit or remove

- Edit: change the file, update its "Last updated" date, commit and push.
- Remove: delete the file (and its index link), commit and push.
- Never rename a file a Play listing already points to.
- Bad deploy: `privacy` → Deployments → roll back, or `git revert` and push.

The DimMe page also lives in the DimMe repo at `docs/dimme_privacy.html`; keep both in sync if it changes.
