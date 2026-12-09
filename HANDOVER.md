# enowdivine.com handover

Last updated: 25 Nov 2026. Read this first when picking up work on the site in a new chat.
(This file is excluded from the published site in `_config.yml`.)

## What it is

Divine Enow's personal website, **https://enowdivine.com**.

- Repo: `divinofire/divinofire.github.io` (branch `main`).
- Hosting: GitHub Pages, which builds the site with Jekyll on GitHub's servers.
  - There's nothing to install.
  - Push to `main` and the change is live within a minute or two.
  - Build errors show under the repo's Actions tab.
- Domain: `CNAME` holds `enowdivine.com`. DNS is in the owner's Cloudflare account; the records point to GitHub Pages and are set to DNS only, not proxied.
- `README.md` explains how to add posts and products and has a folder map. Read it too.

## Site structure

- `index.html` is the homepage. Its sections are hero (`#top`), latest posts, about, focus, research, projects, experience and contact.
- **Hero:**
  - a navy header with a cut-out portrait (`assets/images/profile/headshot-cutout.webp`, made from the owner's Photoroom PNG; the original is `headshot.jpg`);
  - the portrait sits on a "whiteboard" of handwritten equations (`assets/images/profile/equations.svg`, Kalam font converted to paths);
  - photo badge: "MSc Mechatronics · Ashesi University × ETH Zürich".
- **Posts** (`posts/`): one folder per post, written in Markdown, copied from `posts/_new-post-template/`.
  - Each post has a share button, and YouTube embeds go in with `{% include youtube.html id="..." %}`.
  - There's an RSS feed at `feed.xml`, and the homepage's "Latest writing" strip lists posts automatically.
- **Shop** (`shop/`): one folder per product, copied from `shop/_new-product-template/`. Each product links to its **Selar** checkout (`buy_url`).
  - The Shop is in the menu only, not on the homepage.
  - Prices stay hidden while `shop_show_prices: false` in `_config.yml`. Turn them on only when the owner asks.
- **Card pictures:** the 8 research and project cards have pictures in `assets/images/research/` and `assets/images/projects/`.
- **Images:** all pictures are compressed (WebP where possible), and pictures in posts and products load lazily.
- `archive/` is an old version of the site. It isn't linked from anywhere.

## Current content

- Posts:
  - `posts/fingerprint-payment-system/`: building the fingerprint payment system.
  - `posts/every-engineering-course/`: "I've Taken 100+ Engineering Courses". It links the YouTube channel https://www.youtube.com/@RelaxedTutor.
  - `posts/ten-sessions-of-mentorship/`: "What I Learned from 10 Sessions of Mentorship" (GMI, mentor Abayomi), with the GMI certificate. Tag: Career.
  - `posts/building-ohms-in-48-hours/`: "From Idea to Demo in 48 Hours: How We Built OHMS" (Ashesi Dean of Engineering's Design Challenge 2026). Its project files are not public; the post invites readers to get in touch for them.
- Shop:
  - `shop/fingerprint-payment-system/`: the project files, sold on Selar. It's presented as a demo project the owner built, not as a university project.
- ASPIRE research assistantship content was removed (Nov 2026).

## Done (Nov 2026)

1. Connected the custom domain `enowdivine.com`.
2. Removed the ASPIRE content and updated the photo badge.
3. Added the posts section and the first two posts.
   (Dec 2026) Added the mentorship and OHMS posts, and a `{: .pair}` style for two pictures side by side (see README).
4. Added the Shop section with prices hidden.
5. Added pictures to the 8 research and project cards.
6. Compressed images and added lazy-loading.
7. Built the navy hero with the cut-out portrait on the equations whiteboard.

## Open / ideas

- The owner said they'd come back to the site. There's no open task list yet.
- Possible next steps, only if the owner wants them:
  - more posts, for example about SimpliGrade or other projects;
  - more shop products;
  - turning prices on.

## Working rules agreed with the owner

- **Make a backup zip of the site before major changes.** The last one is `enowdivine-site-backup-2026-11-10.zip`, made in a previous session's workspace.
- **Show a preview (screenshot) before pushing visual changes.**
- **GitHub Pages can serve a cached copy for a few minutes after a push.** Check with a cache-busting query, such as `?v=123`, before deciding a change failed.
- **Writing on the site:** plain, human wording, no em dashes, no AI-sounding phrasing.
- **Plain language with the owner,** no jargon.
