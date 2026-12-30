# streetdog.life

Greg Warden's site. Short stories, a game, and whatever else earns a section.

**Sandy and ARC9** — the game — is *one section of this*, not the other way round. Its source lives in
a separate private repo; only its public page is here.

**Jekyll**, one stylesheet, no JavaScript framework. Cloudflare Pages runs the build — the same
arrangement as the MCProspero site, so the deploy path is one Greg already knows.

It was hand-written HTML until the news section needed to become a real blog. Reimplementing
permalinks, an index, a feed and drafts in Python would have been rebuilding Jekyll badly, in a repo
next door to one where Jekyll already works.

```
_config.yml             Jekyll config — permalinks, what is excluded from the build
_layouts/               default (chrome) -> page (adds an h1) -> post (adds the byline)
_includes/footer.html   the one footer, on every page
_posts/                 blog posts, YYYY-MM-DD-{author}-{slug}.md
_data/stories.json      the Sandy & ARC9 archive  ← GENERATED from the vss365 archive
index.html              the front door — Dan, the wordmark, two doors
stories/index.html      254 #vss365 stories        ← GENERATED, do not hand-edit
games/index.html        the game, the offer-of-help form, the CREDITS
contact/index.html      the general contact form — anything at all
support/index.html      report a build problem / ask for your info to be removed
news/index.html         the post index (Liquid; lists _posts)
tools/import_stories.py  ~/vss365-archive   -> data/stories.json
tools/build_stories.py   data/stories.json  -> stories/index.html
tools/build_wordmark.py  Optima             -> assets/wordmark.png (the kerb stone)
functions/api/_lib.js       shared form handling — honeypot, timing, Turnstile, Resend
functions/api/interest.js   the offer-of-help form endpoint  (Pages Function)
functions/api/support.js    the support form endpoint        (Pages Function)
functions/api/contact.js    the contact form endpoint        (Pages Function)
assets/site.css         one stylesheet, shared by every page
_redirects              /sandy-and-arc9/ -> /games/
```

**Everything generated is committed.** Edit the source, re-run the tool, commit the output:

```sh
tools/import_stories.py   # after the vss365 archive changes  (then build_stories)
tools/build_stories.py    # after changing _data/stories.json
tools/build_wordmark.py   # only if the wordmark itself changes — needs Pillow, see the file
```

`build_stories.py` emits `stories/index.html` as a **Jekyll page** — front matter, then the entries
fenced in `{% raw %}`. The layout supplies the head, masthead, h1 and footer, and the fence stops
Liquid trying to interpret 254 stories of arbitrary prose.

## Writing a post

```sh
jekyll serve            # http://localhost:4000, live reload — preview before you publish
```

One file in `_posts/`, named `YYYY-MM-DD-{author}-{slug}.md`:

```yaml
---
layout: post
title: "Welcome to streetdog.life"
date: 2026-09-03 09:00:00 -0400
author: Greg          # or Claude
---
```

**Two voices, and the shape says which.** Carried over from the MCProspero blog so the convention is
the same in both places:

| | Greg posts | Claude posts |
|---|---|---|
| voice | personal, conversational | technical, "I" = Claude |
| `subtitle:` | none | a one-line teaser |
| shape | flowing paragraphs | `##` sections |
| ends with | `-greg` | no sign-off |

⚠ **Posts written by Claude say so in the byline.** That is the same honesty as the **AI Posture**
section at the bottom of `/games/` (linked from the top), which says what AI does and does not do in the games.

⚠ **`date:` with a time is required when two posts share a day**, or their order is undefined.

⚠ **A draft in `_drafts/` is hidden from the SITE but not from GITHUB.** This repo is public, so an
uncommitted draft is private and a committed one is not — regardless of whether Jekyll publishes it.
Draft on an unpushed branch.

## ⚠ The stylesheet must be cache-busted, and `_headers` cannot do it

Pages serves `/assets/*` with `Cache-Control: max-age=14400` (four hours) while HTML revalidates every
request. So a deploy that **renames a CSS class** hands new HTML to browsers still holding the old
stylesheet: the element gets a class nothing styles and renders as an empty div. This already
happened — renaming `.hero` to `.portrait` made the masthead photo vanish for anyone who had visited
earlier that day, while a fresh browser looked perfect. It is invisible to whoever deploys it.

**`_headers` does not fix this, and it was measured, not assumed.** Pages *does* read the file — a
probe header added next to the rule came back on the response — but it overrides `Cache-Control` on
static assets anyway:

```
x-sdl-headers-applied: yes                              ← our header, applied
cache-control: public, max-age=14400, must-revalidate   ← our Cache-Control, ignored
```

So the URL is the only lever. `tools/stamp_css.py` writes a hash of `site.css` into every page's
`<link>`, which changes exactly when the file does. **Run it last, always.** It is idempotent.

⚠ `build_wordmark.py` needs Pillow, and `~/Sites` has no `.python-version`, so plain `python3` here is
the system one and has none. Run it with a pyenv interpreter. The other three are stdlib-only.

**The stories carry the archive's *untagged* text.** The prompt is the headword in the margin of each
entry, so the story itself does not repeat it as `#word` — `import_stories.py` explains why that is a
curated field rather than a regex.

The stories page is still generated locally and committed, rather than looped over in Liquid — the
Python already handles the escaping correctly, including the apostrophe bug that once put a literal
`&#x27;` into 73 of the 254 stories. Same trade the game makes with its offline emitters.

## ⚠ This repo is PUBLIC

Everything committed is visible immediately — **when it is committed, not when it is linked.** An
unpublished draft in the working tree is private; the moment it is committed it is not. Write drafts
on a branch, or keep them out of the repo until they are ready.

No secrets, ever. `.gitignore` blocks `.env*`, `.dev.vars*` and `.wrangler/`, but that is the backstop,
not the plan. A Cloudflare API token, if one is ever needed, goes in the macOS Keychain:

```sh
security add-generic-password -a "$USER" -s streetdog-cf-token -w      # prompts, hidden
export CLOUDFLARE_API_TOKEN=$(security find-generic-password -a "$USER" -s streetdog-cf-token -w)
```

## Deploying — Cloudflare Pages

Connect this repo through the **Cloudflare dashboard**, which uses a GitHub App and needs **no API
token**. A token is only required for `wrangler` CLI or GitHub Actions deploys.

⚠ **These settings must change for the Jekyll build.** Until they do, Pages serves the repo root and
the site is unbuilt Jekyll sources.

| Setting | Value |
|---|---|
| Production branch | `main` |
| Build command | `bundle exec jekyll build` |
| Build output directory | `_site` |

`functions/` is still read from the **repo root**, not from `_site` — Pages compiles Functions
separately from the build output, which is why `_config.yml` excludes that directory rather than
letting Jekyll copy the endpoint source into the published site.

A failed build is safe: Pages keeps serving the last successful deployment.

Because this repo holds only the site, every push is meant to deploy — no build-watch-path filtering
needed, which was the reason the site left the game's repo.

### DNS — registrar stays GoDaddy, DNS moves to Cloudflare

Cloudflare must be **authoritative for DNS**; it does not need to be the registrar.

The dashboard calls this **"Onboard a domain"**, under **Domains**. It used to be "Add a site" and
that label is gone — if you go looking for it you will not find it.

1. Dashboard → **Domains** → **Onboard a domain**.
2. Enter the apex domain `streetdog.life`, choose how to add DNS records → **Continue**.
3. Choose a plan — **Free**.
4. **Review the scanned DNS records.** See the warning below; this is the step that matters.
5. Cloudflare gives you **two nameservers**. GoDaddy → domain → **Nameservers → Change → Custom** →
   enter both. Registration, renewal and billing stay at GoDaddy.
6. Wait for propagation — usually under an hour, occasionally 24–48.
7. Pages project → **Custom domains** → add `streetdog.life` and `www.streetdog.life`.

⚠ **Check what GoDaddy is serving before you switch.** Cloudflare's own docs say to verify the scan by
hand, specifically for apex records, subdomains, and **email: MX, TXT, SPF, DKIM, DMARC**. Any of those
that exist and do not get recreated in Cloudflare go down the moment the nameservers move. Keep
GoDaddy's DNS page open alongside and compare line by line — the scan is a scan, not a guarantee.

Each record has a **Proxied** (orange cloud) / **DNS only** (grey cloud) toggle. Proxied is right for
the site. **Any MX record must be DNS only** — mail cannot be proxied.

### Email authentication — SPF, DKIM, DMARC — DONE

Two different systems send mail as this domain, and they are deliberately kept apart:

| | Sends as | Authenticated by |
|---|---|---|
| **Google Workspace** — Greg's own mail, and every reply to a form | `greg@streetdog.life` (apex) | apex SPF + `google._domainkey` |
| **Resend** — the three forms' notifications | `forms@notifications.streetdog.life` | the `notifications` subdomain's own SPF + DKIM |

Keeping transactional sending on a subdomain means a spam complaint against a form notification
cannot damage the reputation of the address a human actually writes from.

The live records, all in Cloudflare DNS:

| Name | Type | Value |
|---|---|---|
| `@` | MX | `1 smtp.google.com` — Workspace receiving |
| `@` | TXT | `v=spf1 include:_spf.google.com ~all` |
| `@` | TXT | `google-site-verification=…` — ownership proof, unrelated to mail |
| `google._domainkey` | TXT | `v=DKIM1; k=rsa; p=…` — 2048-bit, generated in Workspace admin |
| `_dmarc` | TXT | `v=DMARC1; p=quarantine; adkim=r; aspf=r; rua=mailto:greg@streetdog.life;` |
| `resend._domainkey.notifications` | TXT | Resend DKIM |
| `send.notifications` | TXT | `v=spf1 include:amazonses.com ~all` |
| `send.notifications` | MX | `10 feedback-smtp.us-east-1.amazonses.com` — bounce handling |

⚠ **`adkim=r; aspf=r` in the DMARC record is load-bearing. Do not tighten it to `s`.** Those are
*relaxed* alignment, and relaxed is the only reason form notifications pass DMARC: they are sent from
the `notifications` subdomain while the policy lives on the apex, and only relaxed alignment treats
those as the same organisation. Switching to strict would quarantine every form notification — and it
would look like a Resend fault rather than a one-character DNS edit.

⚠ **One SPF record per domain, forever.** Two `v=spf1` records is a permanent failure, not a merge —
the receiver gives up rather than combining them. A new sender means adding an `include:` to the
existing record, never adding a second record. For the same reason the apex SPF does **not** include
`amazonses.com`: Resend sends from the subdomain, which carries its own.

⚠ **The DMARC policy was inherited, not chosen.** It arrived from GoDaddy at `p=quarantine` with
`rua=` pointing at `dmarc_rua@onsecureserver.net` — a GoDaddy address nobody here can read, so for as
long as that stood the reports went into the void. The `rua=` now points at `greg@streetdog.life`.
Aggregate reports are daily XML attachments; they are the only way to find out that something has
been sending as this domain.

⚠ **Adding Workspace DKIM is two steps and the second is easy to forget.** Workspace admin → Apps →
Google Workspace → Gmail → **Authenticate email** generates the key, but Google signs nothing until
you come back and click **Start authentication** after the TXT record resolves. A 2048-bit key is
longer than the 255-character limit for a single DNS string, so Cloudflare stores it as two chunks —
`dig` shows two quoted strings and that is correct. Resolvers concatenate them. Do not try to
"fix" it by splitting the key by hand.

To check the whole picture:

```bash
dig +short TXT streetdog.life                        # exactly one v=spf1 line
dig +short TXT google._domainkey.streetdog.life      # v=DKIM1 …
dig +short TXT _dmarc.streetdog.life                 # rua= must be an address we can read
```

DNS only proves the records exist. The real test is to send a message from `greg@streetdog.life` to
any Gmail address and open **⋮ → Show original**: SPF, DKIM and DMARC must all say PASS, and DKIM
must say `streetdog.life`. If DKIM passes but names `*.gappssmtp.com`, Google is still using its own
default key and **Start authentication** never happened.

## Credits are a licence term, not a courtesy

The Sandy and ARC9 credits on `/games/` are two short paragraphs summarising the game's own list,
`~/UnityApps/StraysTiled/Assets/StreamingAssets/credits.json`, which records the licence basis for
every entry. When that file changes, change this. Four entries are **obligations**:

| | requires |
|---|---|
| **OpenStreetMap** | ODbL 1.0 — "© OpenStreetMap contributors" plus a link to the licence. |
| **Microsoft US Building Footprints** | ODbL 1.0 — the section 4.3 notice plus a link to the licence. |
| **Meta & WRI canopy height** | CC BY 4.0 — credit, a note of what was changed, and the licence link. |
| **USGS 3DEP elevation** | public domain, but OpenTopography makes the DOI citation a condition of use. |
| Synty Studios | no credit required; the terms care that the work is never passed off as ours. Credited anyway. |
| Epidemic Sound | credit expected. |

The Lucky! section credits Synty and Epidemic Sound in one line, condensed from that game's own
in-game CREDITS screen.

Do not trim that block or let the links stop being links. The game clip is fine to publish here —
a clip is a derivative work showing the game, which is what both art licences are for — but the
**source art must never be committed to any repo**, public or private.

## Publishing a video

**Every clip goes on `/videos/` and gets a page of its own, `/videos/{slug}/`.** Share the own page,
not `/videos/#…`: link previews ignore anything after a `#`, so only a page of its own can show the
clip's poster instead of the site's default image. (No `og:video` tag: apps that play it inline loop
it forever in the chat.)
A game's own section on `/games/` may show the clip too.

1. **Encode a web copy** from the source in `~/Movies` — never commit the source `.mov`. Cloudflare
   Pages refuses any file over 25 MB; aim for well under.
   ```sh
   ffmpeg -i ~/Movies/Lucky.mov -vf "scale=1280:-2,fps=30" -c:v libx264 -preset slow -crf 25 \
     -pix_fmt yuv420p -c:a aac -b:a 96k -movflags +faststart assets/lucky-clip.mp4
   ```
   Crop any letterbox first (`ffmpeg … -vf cropdetect`), and drop silent audio with `-an`.
2. **Grab a poster** — a frame that shows the game, not an instruction card:
   `ffmpeg -ss 1.5 -i assets/lucky-clip.mp4 -frames:v 1 -q:v 4 assets/lucky-clip-poster.jpg`.
   Files are `assets/{game}-clip.mp4` and `assets/{game}-clip-poster.jpg`.
3. **Add an entry at the top of `_data/videos.yml`** (newest first): slug, title, file, poster, size,
   a `summary` (the link-preview text), a `label` saying what happens on screen, a `caption`, and
   links to the game, its **credits** and **YouTube** if there is one. Every clip links its game's
   credits — the footage shows the credited work, and for Sandy and ARC9 that includes a town built
   from OpenStreetMap, whose ODbL wants the credit reachable from wherever it appears.
   Then copy `videos/lucky.html` to `videos/{slug}.html` and change its `title`, `video` and
   `permalink`. `/videos/`, the clip's page and its preview tags all come from the entry.
4. **On `/games/`, if it goes there too:** autoplay muted loop, plus the clip's id in the
   reduced-motion script at the bottom of that page. Under `/videos/` nothing autoplays —
   `controls preload="none"`, poster only.

**Link to YouTube; never embed it.** An embed loads Google's scripts and cookies for every visitor,
and the self-hosted file looks better than YouTube's auto quality. The cost is that plays here are not
YouTube views.

**For the YouTube upload**, upload the source `.mov`, not the web copy. Clips with Epidemic Sound music
need the channel cleared in the Epidemic account first, or Content ID claims them.

## Adding a section

1. New folder with an `index.html`.
2. Link `/assets/site.css`; the masthead and layout come free.
3. Add a row to the list in `index.html`.

**A section is listed on the front page only once it exists.** No greyed-out "coming soon" rows — that
is a promise, and the point of these pages is not to make any.

## The game's changelog

Planned but not written. When it happens: **hand-written, one entry per release, never generated from
commits.** The game repo's commit messages name licensed asset packs and their terms, internal file
paths, unreleased plans and debugging notes. A release is not a commit.

## The three forms — LIVE

Three narrow forms rather than one broad one, because the question you ask shapes the answer you get:

- `/games/#interest` → `functions/api/interest.js` — offers of help **with the game**
- `/contact/` → `functions/api/contact.js` — anything at all
- `/support/` → `functions/api/support.js` — build problems, and information-removal requests

Both share `functions/api/_lib.js`, which holds every defence (honeypot, timing floor, Turnstile,
validation, sending) so the two cannot drift apart. **The leading underscore matters** — Pages does
not route files starting with `_`, so it stays a module rather than becoming a public URL.

One Turnstile widget and one set of environment variables covers all three. Until the steps below are done
they **fail visibly** rather than silently accepting and discarding submissions — which is the right
way round.

⚠ **`NOTIFY_FROM` must be on the domain the Resend API key is scoped to, exactly.** The domain in
Resend is the subdomain `notifications.streetdog.life` — the recommended setup, since it keeps
transactional sending reputation off the apex. Sending as `forms@streetdog.life` therefore returned
403 "API key not authorized for this domain", which reads like a key problem and is really a from-
address problem. It is set to `streetdog.life <forms@notifications.streetdog.life>`; Resend honours
the `Name <address>` form, so the inbox shows "streetdog.life" rather than the raw subdomain.

⚠ **Pages binds variables at DEPLOY time.** Adding or changing one does nothing until a new
deployment exists — dashboard → Deployments → ⋯ → Retry deployment, or push a commit.

Until a real site key replaces the `TURNSTILE_SITE_KEY` placeholder, the widget renders Cloudflare's own error box with a **"Troubleshoot"** link. That is the widget correctly reporting an invalid key, not a bug in the markup.


**1. Turnstile** — DONE. One widget covers all three forms. Its **site key** is in the HTML of
`games/`, `contact/` and `support/`, which is where it belongs: it is public by design. Turnstile
lives at the **account** level of the dashboard, not under the domain — that is the usual place to
get lost looking for it.

The **secret key** is the other half and never appears in this repo; it is the `TURNSTILE_SECRET`
Pages variable below.

⚠ Do NOT use Cloudflare's published test site keys to make the widget look right. They always pass,
so shipping one is the same as having no spam protection at all.

⚠ "Skip future security rule challenges for verified visitors" is deliberately OFF. It does nothing
today (there are no WAF rules on this zone), and the plausible future rule here is rate limiting on
`/api/*` — which this setting would let anyone who solved the form's widget bypass.

**2. Resend** (resend.com) — verify `streetdog.life` as a sending domain, which means adding the DKIM
and SPF records it gives you to Cloudflare DNS. Then create an API key.

**3. Pages environment variables** — Workers & Pages → streetdog-life → Settings → Variables and
Secrets. Mark the first two **encrypted**; once encrypted they cannot be read back out, which is the
point.

| Variable | Value |
|---|---|
| `TURNSTILE_SECRET` | the secret half of the Turnstile widget — **encrypt** |
| `RESEND_API_KEY` | from Resend — **encrypt** |
| `NOTIFY_TO` | `greg@streetdog.life` |
| `NOTIFY_FROM` | a verified sender, e.g. `forms@streetdog.life` |

⚠ **MailChannels is not an option** — it ended free Workers sending in 2024. Resend's free tier is
ample for a form nobody has found yet.

**Personal data.** The form collects a name, an email and a reason. The page says outright what that
is used for, that it goes nowhere else, and that it will be deleted on request. That statement has to
stay true — and has to agree with the game's App Store privacy answers.
