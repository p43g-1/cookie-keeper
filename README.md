cookie-keeper

Update host for the Cookie Keeper Firefox add-on. This repo isn't the source code — it exists purely so the add-on can update itself.

File	What it's for
updates.json	The update manifest Firefox polls
cookie_keeper-*.xpi	AMO-signed builds
Why this repo exists

Cookie Keeper is distributed unlisted on addons.mozilla.org — signed by Mozilla, but not published in the public gallery. Unlisted add-ons get no updates from AMO:

Add-ons hosted on addons.mozilla.org automatically receive updates to new versions posted there. Other add-ons must specify the location of their update manifests.

So the add-on's manifest points update_url here. Without this repo, every machine stays pinned to whatever was last installed by hand, silently, forever.

Three things that must not change
Repo name stays cookie-keeper and the owner stays p43g-1. The URL https://p43g-1.github.io/cookie-keeper/updates.json is baked into every signed build. Renaming the repo breaks updates for every installed copy, and the only fix is re-signing and re-installing everywhere by hand.
Repo stays public. Pages on a private repo needs a paid plan.
.xpi filenames must match update_link in updates.json exactly. AMO hands back a mangled filename on download — always rename it to cookie_keeper-<version>.xpi before committing.

Files live at the repo root. Not in a subfolder.

Cutting a new release
Bump version in the extension's manifest.json
web-ext build --overwrite-dest
Upload the zip to AMO → Manage Status & Versions → Upload a New Version → "On your own" (unlisted — not "On this site")
Download the signed .xpi, rename it to cookie_keeper-<version>.xpi
Regenerate the manifest:
bash
   node make-update-manifest.mjs ./cookie_keeper-<version>.xpi https://p43g-1.github.io/cookie-keeper
Commit both the .xpi and the updated updates.json, then push

Machines pick it up within roughly a day. To force one immediately: about:addons → gear → Check for Updates.

Note web-ext lint reports MANIFEST_UPDATE_URL — "update_url" is not allowed. That rule is about Mozilla-hosted add-ons; for self-distribution it's required. Lint with --self-hosted and it's clean.

Verifying a release

Both of these must load in a browser:

https://p43g-1.github.io/cookie-keeper/updates.json
https://p43g-1.github.io/cookie-keeper/cookie_keeper-<version>.xpi

A valid updates.json pointing at a 404 .xpi fails exactly as silently as no manifest at all. Check both, every time.

The add-on itself

Clears cookies, localStorage and IndexedDB when you leave a site, except for a whitelist that syncs across machines via storage.sync — which is the part Firefox's own cookie exceptions can't do, since they live in permissions.sqlite and Sync has never touched it (bug 1662804, bug 470699).

Whitelist entries cover their own subdomains but not their parents — google.com protects calendar.google.com, but calendar.google.com does not protect the .google.com cookie your session actually depends on. Always whitelist the base domain.
