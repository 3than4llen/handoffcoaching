# handoffcoaching.com: start here

This repo is the source of the live website, handoffcoaching.com, the site of Handoff AI Coaching. It is a plain static site on GitHub Pages: whatever is on `main` is live. This repo is public, so nothing private goes in it.

## What holds for every change

- Nothing goes live until Ethan has OK'd a read-back of exactly what changes. Pushing to `main` publishes.
- The words of a page change only with Ethan's OK to the exact words.
- A change to a fact, a price or a line goes everywhere it appears in the same job: the pages, the structured data in `index.html`, `llms.txt` and `sitemap.xml`.
- 2Crew is "a plugin for Claude", never "an add-on". It has its own site, 2crew.ai (source: `3than4llen/2crew-website`). This site only points to it.
- The 2Crew block on the home page (`.lbf` in `styles.css`) uses 2Crew's own logo, type and light-mode colors. 2Crew's purple is not used as a ground or a button here, because it clashes with Handoff's green.
- After any change to `styles.css` or `script.js`, change the `?v=` date on their links in all four pages in the same push. Without it, browsers keep the old file for a while and show the new page with the old look (happened Dec 30, 2026).
- Never commit a key. The Web3Forms key in the forms is a public one.

## Where things are

- `index.html`: the home page. `ai-product.html`: AI product design. `about-handoff-ai-coaching.html`: facts about the business. `privacy.html`.
- `logbook.html`: a page that only sends old links on to https://2crew.ai/. Keep it.
- `styles.css`, `script.js`, `assets/`: shared by every page.
- `39ec4902c2e541b79f45c64a77ee5647.txt`: the key file for IndexNow, which tells search engines about changed pages.

## After a push

Check each changed page on handoffcoaching.com itself, send the changed addresses to IndexNow, and pull the copy on Ethan's Mac.
