# Exam Drill — Vercel -ready static website

This folder is ready to deploy as a plain HTML website on Vercel. `index.html` is at the project root; there is no build step, framework, package installation, or Git connection required.

## Deploy from VS Code without Git (Windows)

1. Extract this ZIP to a normal folder.
2. Open that extracted folder in VS Code (`File` → `Open Folder`). Make sure `index.html` is directly inside the folder you opened.
3. In Vercel, open your existing **exam-drill** project and enable **Web Analytics** in the project's Analytics section. Do this before the new deployment.
4. In VS Code, open **Terminal → New Terminal**. Confirm the terminal is in the folder containing `index.html`.
5. Run:

   ```powershell
   npx vercel
   ```

6. If asked, sign in to Vercel in the browser. When asked whether to set up/link a project, choose the existing **exam-drill** project (not a new project). Accept the current folder as the project directory. For a plain HTML site, use the default/Other framework and leave the build command empty; there is no build output folder to configure.
7. When the preview deployment finishes, publish to production by running:

   ```powershell
   npx vercel --prod
   ```

   If the CLI asks to link a project again, choose the same existing **exam-drill** project. Keep your existing production domain attached to that project.

## Web Analytics setup and verification

The main `index.html` already contains Vercel's documented plain-HTML tracking bootstrap and script:

```html
<script>
  window.va = window.va || function () {
    (window.vaq = window.vaq || []).push(arguments);
  };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

No `npm install` and no analytics package are required for this plain HTML site.

**Important:** A `404` for `/_vercel/insights/script.js` commonly means Analytics was enabled after the code was deployed. Enable Analytics in the Vercel project first, then deploy again and promote the latest deployment to Production. The 404 cannot be fixed just by changing the HTML if Analytics is not enabled for the Vercel project.

After production deployment:

1. Open the live website in a new browser tab.
2. Open browser Developer Tools (`F12`) → **Network**.
3. Reload the page and filter for `insights`.
4. Check that `/_vercel/insights/script.js` loads successfully (not 404), and that a request to `/_vercel/insights/view` is sent.
5. In the Vercel project, open **Analytics** and select the Production environment. Data may take a little time to appear.

If the script still returns 404, check that Analytics is enabled on the exact Vercel project receiving the deployment, then redeploy that project. Also make sure the live domain is attached to that same project.

## Included

- `index.html` — Exam Drill application and the Web Analytics script.
- `privacy.html` — privacy information page.
- App icons and existing project notes.

The app loads Three.js and Google Fonts from their public CDNs, so those features need an internet connection.

## Notes

- This is a static frontend. It does not add student accounts, a database, cloud sync, or an admin backend.
- Study progress and preferences remain browser-local as described on the privacy page.
- Web Analytics records site traffic; it does not create user accounts or save student study progress.
