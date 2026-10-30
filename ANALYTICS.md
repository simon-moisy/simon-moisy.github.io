# Analytics

Umami Cloud, cookieless. Pageviews (how many visits and when) plus one custom
event: `section`, fired when a visitor clicks a navbar link. No session
instrumentation, no third-party script on the page.

## Setup

Done. The site is registered at <https://cloud.umami.is> and the Website ID is
set in [`inject-analytics.py`](inject-analytics.py). Read the numbers in the
Umami dashboard — section clicks are under **Events**, broken down by the
`section` property.

Both are sent as a `fetch` POST to `gateway.umami.is/api/send`, guarded by a
`location.hostname` check, so local previews and `file://` opens don't inflate
the count.

## Which section people read

The navbar "tabs" are in-page anchors (`href="#work"` and the rest) — they
scroll, they don't navigate, so they produce no second pageview and would be
invisible otherwise. A delegated `click` listener on `document` catches any
element carrying `data-spy` and sends `name: 'section'` with the section id in
`data.section`. `data-spy` is the builder's own scroll-spy hook, so the template
needs no edit and this survives a re-export.

Clicks only. Scrolling past a section is deliberately not counted: a
scroll-depth event per section would outnumber the pageviews and bury the
signal. Verified against a local copy on 2026-10-30 — one event per click, with
the right section name.

## Where the visit came from

UTM does not help with the sections above — it is read on arrival and says
nothing about in-page clicks. It does answer the other question, which studio
opened the link, and it needs no code: `url` already carries
`location.search`, so a link sent as

    https://simon-moisy.github.io/?utm_source=linkedin&utm_campaign=<studio>

shows up as its own row in the dashboard. Umami also parses `utm_*` into its
own breakdown.

## After every page export

`index.html` is generated wholesale by the page builder, so the beacon is lost
on each export. Re-attach it before committing:

```bash
python3 inject-analytics.py
```

Idempotent. `--remove` strips it back out. Exits non-zero if it can't find its
anchor — which means the builder changed its bootstrap and the placement needs
rechecking.

Placement is not cosmetic. The bootstrap runs
`document.documentElement.replaceWith(doc.documentElement)`, which destroys
anything in the authored `<head>`. The beacon goes at the tail of the
`DOMContentLoaded` handler, after that swap and outside the `try/catch` so it
still runs if unpacking fails.

## Why a fetch and not Umami's script tag

Loading `cloud.umami.is/script.js` broke the page for ad-block users. The
bootstrap's error sink registers with `capture: true`, so it catches resource
load failures as well as exceptions; a blocked script fires an `error` event
with no `message`, and the sink renders `'[bundle] ' + e.type` — a red
`[bundle] error` bar across the bottom of the page.

An `onerror` on the script tag cannot suppress that: capture runs
window-to-target, so the sink always fires first. Posting the pageview directly
raises no error event at all, and the rejection is caught.

So: **don't reintroduce a tracker script tag here.** Any blocked third-party
script will resurface the same banner.

## Caveat

`gateway.umami.is` is on the common ad-block lists and this audience runs
blockers, so the count is a floor rather than a census — it now fails silently
instead of visibly. Proxying behind a first-party path would fix the
undercount, but that needs a custom domain and this repo has no `CNAME`.
