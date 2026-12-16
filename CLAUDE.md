# Wedding invitation site

- This is the wedding invite site for Sukesh & Aishwarya, 25 Feb 2027, Sambhrama, Bengaluru.
- All event details (times, events, schedule, venue) live in the `WEDDING` config block
  inside the `<script>` at the bottom of `index.html`. Edit there first.
- This `friends` invite is English only: no Kannada text and no language switch. Don't add Kannada here.
  (The `aishwarya-family` and `sukesh-family` invites have both languages.)
- The page is `index.html`. The Ganesha images are inlined as base64; don't remove them. The temple scene behind the doors is
  `assets/decor/temple-scene.jpg` (moved out of the page so it loads faster); don't remove it either.
  New images go in the `assets/` folder and are referenced by relative path (e.g. `assets/flowers/rose.webp`),
  never by a path on this computer, so they deploy to Vercel with the site.
- Flower photos in `assets/flowers/` are cut-outs from public-domain (CC0) Wikimedia Commons images, so no credits line is needed. Only use CC0/public-domain images (no attribution required).
- Two people (Sukesh and Aishwarya) edit this site from their own computers. The person
  talking to you may not be technical: explain in plain words, no jargon, and show changes
  by opening the page in the browser before publishing.

## Workflow for every change
1. Before changing anything, run `git checkout main` and `git pull` so you have the other
   person's latest changes. If there are uncommitted changes, ask before discarding them.
2. Make the change and check it locally (open `index.html` in the browser, both EN and KN).
   Make sure the HTML is still valid.
3. `git add -A`, commit with a short clear message, then `git push origin main`.
   Vercel deploys automatically.
4. If `git push` fails because of sign-in, tell the user to open GitHub Desktop and click
   "Push origin" (top bar). Then confirm with `git fetch && git status` that it went up.
5. If the push is rejected because the other person pushed first, run `git pull --rebase`,
   re-check the page, then push again.
6. After pushing, tell the user what changed and that the live site updates in about a minute.

## Deployment
- GitHub repo: https://github.com/SukeshBairy/wedding-template. Work on branch `main` only.
- Live site: https://sukesh-weds-aishwarya.vercel.app/ (Vercel project `sukesh-weds-aishwarya`,
  no build step, static output from the root folder). Every push to `main` deploys automatically.
- The "Copy Invite Link" button copies `WEDDING.siteUrl`; update it if the domain changes.
- Backup of the first live version: branch `original-version` and tag `original-version-v1`.
  Never change or delete them. Going back to it is only done when the user clearly asks
  ("go back to the original"): confirm first, because it replaces everything on the live site.
