# Security vital signs (Wazuh 5.0)

The Wazuh 5.0 version of the demo. Its live data comes from the 5.0 lab
(the Wazuh server at .232) through wazuh_middleware_v5; the 4.x version
(vital-signs-demo, fed by .230) keeps running until the switch-over.

A security dashboard drawn like a bedside patient monitor. Three traces sweep
across the screen, one sweep per 15-second update:

- **Activity**: something happened. Spike height shows how serious it is, and
  colour shows the plain answer (normal, keep an eye on it, act now).
- **Exposure**: openings that stay until fixed, such as weak settings or
  out-of-date software.
- **Health**: is monitoring working? One beat per check-in; a flat line when
  machines stop reporting.

Public address: this repository's own Vercel project (see "Deploy on
Vercel" below). securityvitalsigns.mareci.com moves here from the 4.x
version at the switch-over.

The page has two views, switched at the top:

| View | Address | Data | Lines |
|---|---|---|---|
| Mockup | `/#mockup` (default) | Simulated, with "Try a situation" buttons | Activity, Exposure |
| Live | `/#live` | Real data from the test lab, via `/api/latest` | Activity, Exposure, Health |

The Mockup groups its 35 simulated machines into six clusters. The Live view
shows one card per real machine (no clusters), runs about one update behind
real time, and says so plainly when the feed is paused or not connected yet.
Until the feed exists it offers a preview with sample data, clearly labelled.

Address options:
- `?sweep=5` speeds up the Mockup (5-second sweeps).
- `?feed=sample` opens the Live view with sample data straight away.

The live data format is described in [docs/live-data-format.md](docs/live-data-format.md).

## Where the demo runs

| | Public site (Vercel) | Lab copy (.232, port 52686) |
|---|---|---|
| Site files | this repository's `main`, served by Vercel | the same files, from a clone updated with `git pull` |
| `/api/latest` | `api/latest.js` reads Upstash | wazuh_middleware_v5's `vitals_server.py`, built from the middleware |
| `/api/history` | `api/history.js` reads Upstash | `vitals_server.py`, kept in memory (fills over 24 hours after a restart) |

The site files are never edited on the lab copy: every change comes through
this repository (branch, Vercel preview, merge), so both places run the same
page. Only the delivery of the Live data differs; both follow
`docs/live-data-format.md`. The lab copy's `/health` shows which commit it runs.

## Files

```
index.html        page, Mockup | Live switch
css/style.css     navy and gold styling
js/monitor.js     the monitor engine: traces, banner, machines, activity
js/simulator.js   made-up data for the Mockup
js/live.js        the Live view's model: turns live snapshots into traces
js/sample-feed.js sample data in the live format (preview and testing)
js/app.js         switches between the views; polls /api/latest, reads /api/history once
api/latest.js     the last 15 minutes of snapshots (public site)
api/history.js    the last 24 hours of activity lines (public site)
docs/             the live data format
```

No build step and no dependencies: it is plain HTML, CSS and JavaScript.

## Simulate an alert (Mockup)

The Mockup's "Simulate an alert" button walks through the Wazuh 5.0
knowledge base, one entry per click on a machine picked at random,
and opens that machine with an "About this alert" panel: the entry's
plain-language explanation, a randomly chosen answer (its usual one, or one
of the cases its routine / act-now patterns recognise), and what to check
and do. The entries live in `js/kb-demo.js`, a cleaned-up copy made by:

    python3 tools/export_kb.py ../wazuh_middleware_v5/kb/rules.json

Run it again after the knowledge base changes and commit `js/kb-demo.js`
and `js/kb-explain.js`. Each entry's cases are its routine patterns (No
action) and warning signs (Act now), shown by their reasons only. The
page shows a 5.0 rule by the first 8 characters of its ID ("Rule
c90baadd"). Each rule's Wazuh level (spike height) comes from
`tools/rule_levels.json`: informational 3, low 5, medium 8, high 12,
critical 15.

## About this activity (both views)

The "Activity in last 24 hours" card lists every line of the last 24 hours
for the machines in view, newest first; about six show and the rest scroll.
In the Live view the page starts with the last 24 hours from `/api/history`;
the Mockup's list starts empty and keeps its lines for 24 hours while open.

Clicking a line in Activity in last 24 hours puts its machine on the monitor
and shows, in place of that card, an "About this activity" panel ("Back to
Activity in last 24 hours" returns): when and where, the answer, and the
knowledge base's explanation (what it means, what to check, what to do, when
it's harmless and when to act). The page finds the explanation by the line's
title in `js/kb-explain.js`, made by the same `export_kb.py`. On the Live
view it also shows the alert's own user, program, parent program and file
under "This alert", when the publisher sends them (see
docs/live-data-format.md, `details`).

The same panel has a column for the team's private AI model's own answer
to each simulated alert. For Wazuh 5.0 it is empty for now ("No private AI
answers yet"): the answers (`js/ai-demo.js`) are made again once the model
evaluation restarts, after all the 5.0 upgrades.

## Preview on your own computer

```
cd vital-signs-demo
python3 -m http.server 8080
```

Then open http://localhost:8080 in a browser.

## Deploy on Vercel (Hobby plan)

1. The repository is `vital-signs-demo-v5` on GitHub.
2. On vercel.com: **Add New… → Project**, import `vital-signs-demo-v5`.
3. Leave **Framework Preset** as **Other**, with no build command and no
   output directory, then **Deploy**.
4. Vercel gives the site an address ending in `.vercel.app`. Every later push
   to `main` redeploys it; pushes to other branches get their own preview
   address.
5. Database: in the project, **Storage → Create Database → Upstash (Redis)**,
   free plan, connected to this project. Vercel then sets `KV_REST_API_URL`
   and the tokens that `api/latest.js` and `api/history.js` read. This is a
   new database, not the 4.x demo's; the publisher on .232 writes to it with
   its URL and read-write token (wazuh_middleware_v5's README).
6. Switch-over (later): move `securityvitalsigns.mareci.com` from the 4.x
   project to this one (Settings → Domains), then stop the 4.x publisher on
   .230 and remove the old database.

## Live data

`api/latest` returns the newest lab summary from Upstash Redis.
`demo_publisher.py` (in the wazuh_middleware_v5 repository, on .232) sends it
every 15 seconds. Machines appear under their real agent names (Wayne's
choice). Levels are 5.0's words sent as the same 0-15 numbers as above. Only names, roles, counts, the plain diagnosis and
plain-language alert titles leave the lab: never IP addresses, user names,
file paths, commands or passwords.
