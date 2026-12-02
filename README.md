# privacy-site

Privacy policies for all Rangawak apps, served by the Cloudflare Worker `privacy`:
https://privacy.rangawak.workers.dev/

`public/` is the master copy. Cloudflare keeps no per-file manager: **every upload replaces the whole site**, so always upload the entire `public/` folder.

## Layout

```
privacy-site/
├── public/                              ← upload THIS folder
│   ├── index_.html                      list of all policies (renamed so the bare domain shows no index)
│   └── com.rangawak.dimme_privacy.html  DimMe
├── template_privacy.html                starting point for a new app (not uploaded)
└── README.md
```

## Live URLs (give Play Console the URL without .html)

| App | Package | Privacy URL |
|---|---|---|
| DimMe | com.rangawak.dimme | https://privacy.rangawak.workers.dev/com.rangawak.dimme_privacy |

## Add a new app

1. Copy `template_privacy.html` to `public/<package>_privacy.html`.
2. Replace `{{APP_NAME}}` and `{{DATE}}`, fix the data/permission sections, delete the TEMPLATE comment.
3. Add a link in `public/index_.html` and a row in the table above.
4. Cloudflare → Workers & Pages → `privacy` → upload a new version with the **whole `public/` folder**.
5. Open the new URL and the existing ones to check they all load.

## Edit or remove

- Edit: change the file, update its "Last updated" date, upload `public/` again.
- Remove: delete the file (and its index link), upload `public/` again.
- Never rename a file a Play listing already points to.
- Bad upload: `privacy` → Deployments → roll back to the previous version.

The DimMe page also lives in the DimMe repo at `docs/com.rangawak.dimme_privacy.html`; keep both in sync if it changes.
