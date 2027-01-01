# Training

David McDonald's training dashboard. A single static page: no build step, no
server, nothing to install.

## Putting it online

1. Create a repository called `training` (it can be public or private; GitHub
   Pages needs a public one on the free plan).
2. Upload every file in this folder to the root of that repository.
3. Settings, then Pages, then set Source to "Deploy from a branch", branch
   `main`, folder `/ (root)`. Save.
4. After a minute the page is live at
   `https://<your-username>.github.io/training/`.

## Putting it on the Home Screen

Open that address in **Safari**, then Share, then Add to Home Screen. It
launches full screen: no address bar, no toolbar, just the status bar over the
dashboard.

## Keeping it current

`data.js` is the only file that changes after a session. Replacing that one
file updates everything.
