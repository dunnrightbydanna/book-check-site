# Book Answer Checks — Website Notes

## What this site is

One small website that holds the online answer checks for both of Danna's
mystery books. A reader finishes a chapter (or the whole book), comes here on
their phone, types the name they found, and the page tells them on the spot
whether they are right. There is **no printed answer key in either book** —
this site is the key.

How the check works: each page holds only a one-way fingerprint (a SHA-256
hash) of the correct name. The reader's typed answer is hashed right on the
page and compared. The real names appear **nowhere** in these files, nothing
is sent to a server, and there are no accounts, ads, or trackers. The pages
are plain static files and work as-is.

## Folder map

```
book-check-site/
├── index.html          Home page — "Dunn Right By Danna — Book Answer Checks"
│                       with two big doors, one per book.
├── check/
│   ├── index.html      The Suspect List — cleared-name checks for
│   │                   Chapters 1–10 (tap your chapter, type the name)
│   └── finale.html     The Suspect List — end-of-book killer accusation
├── fair/
│   └── index.html      Murder at the Harvest Festival — accusation check
└── HOSTING.md          This file
```

## The addresses the books print

| Book | Printed address | Page it opens |
|---|---|---|
| The Suspect List | `dunnrightbydanna.com/check` | Chapter check; the final-accusation page is one tap from there |
| Murder at the Harvest Festival | `dunnrightbydanna.com/fair` | Accusation check |

### ⚠️ Two printed-address fixes still owed (in the book files, not here)

1. **The Suspect List sample printed a placeholder address:**
   `TheSuspectList.com/check`. ✅ FIXED Dec 6, 2026: the final full-book
   files (`murder-mystery-book/full-book/book1-full.pdf`) print
   **`dunnrightbydanna.com/check`** throughout, and the check page now
   covers all ten chapters.
2. **The Harvest Festival sample printed `dunnrightbydanna.com/accuse`.**
   The address this site serves is **`dunnrightbydanna.com/fair`** — the
   final book files should print `/fair`.

## The one decision needed before go-live

**The domain `dunnrightbydanna.com` — about $10–12/year at Porkbun** (where
Danna's other domains already live). It has **not** been purchased. Nothing
else costs anything: hosting for a site this small is free (below).

## Go-live options (all free for a site like this)

- **Cloudflare Pages** — free, fast, easy to attach a custom domain.
  Recommended.
- **Netlify** — free; the simplest upload (drag the folder onto the page).
- **GitHub Pages** — free; a little more technical to set up.

Any of them serves these exact files unchanged. Pick one when the domain is
bought; there is no wrong choice at this size.

## Exact steps to deploy when Danna says go

1. **Buy the domain** at Porkbun: `dunnrightbydanna.com` (~$10–12/yr, WHOIS
   privacy on, auto-renew on — same settings as her other domains).
2. **Create the hosting account** (free): Cloudflare Pages
   (pages.cloudflare.com) — or Netlify if preferred.
3. **Upload this whole folder** (`book-check-site/`) as the site contents:
   - Cloudflare Pages: "Create a project → Upload assets," name it, drop the
     folder in, deploy.
   - Netlify: "Add new site → Deploy manually," drop the folder in.
4. **Attach the domain:** in the hosting dashboard, add the custom domain
   `dunnrightbydanna.com` and follow its DNS instructions. If the domain
   stays at Porkbun, either add the DNS records the host lists, or point the
   domain's nameservers to the host — the dashboard walks through it.
5. **Test on a phone** before telling anyone: open
   `dunnrightbydanna.com/check` and `dunnrightbydanna.com/fair`, type a
   wrong name (should be gently rejected) and the right one (should pass).
6. **Only after the test passes**, update the two book files to print the
   final addresses (see the flags above) and let the books go out.

## Maintenance

None, day to day. When a future book needs a check page, copy an existing
page, swap in that book's fingerprint, and add a door on the home page.
