# GitHub Pages deployment — PS5 WebKit test

This is the public-HTTPS entry: no DNS hijack, no self-signed certificate, no
PSN impact. The PS5 opens the GitHub Pages URL from a PS message link and the
page reports the UA/WebKit version on screen.

## 1. Restore PSN first

- Stop `ps5_dns.py` (Ctrl+C) so it stops answering the console's DNS.
- On the PS5, set DNS back to **Automatic**; restart the network connection.
- Confirm PS messages work. The HTTPS/DNS harness is no longer needed for this
  route.

## 2. Create the page

1. Go to https://github.com/new
2. Repository name: `ps5-webkit-test` (or any name). Visibility: **Public**.
   Create the repository.
3. On the new repo: **Add file → Upload files**. Upload `index.html` from this
   `pages/` directory. Commit changes.
4. Repo **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save.
5. Wait for the Pages build. The URL will be:

   `https://<your-github-username>.github.io/ps5-webkit-test/`

   (If the repo is named `<username>.github.io`, the URL is
   `https://<username>.github.io/`.)

## 3. Open it on the PS5

1. Send the Pages URL to yourself in a PS message (PS App or PS5 Messages).
2. Open the link on the PS5. It should load with a normal valid certificate.
3. The page shows a large `P5VER webkit=... safari=...` line and a details block.
4. Screenshot it and send the screenshot back.

The page is benign: it only reads browser properties and constructs a trivial
`FontFace` object. It does not send data anywhere.

## 4. Next

If the page loads and reports WebKit 605.1.15, we add the FontFace reclaim-leak
page to the same repo and test the 14.10 primitive on 14.23. The leak results are
displayed on the page for a screenshot.

If the page does not load at all, the PS5 modal browser is not usable for this
route and we return to the NpAsmClient root-shell-core chain.

## 5. FontFace reclaim-leak probe (p563)

1. Upload `p563.html` into the repo's `docs/` folder (same folder as
   `index.html`). Pages rebuilds automatically.
2. URL: `https://<username>.github.io/ps5-webkit-test/p563.html`
3. Optional crash-proof result capture: create a free bin at
   https://webhook.site, copy its unique URL, and append
   `?beacon=<urlencoded-webhook-url>` to the p563 URL. The page sends each
   result to that bin; it also prints them on-page and stores them in
   `localStorage`.
4. Send the p563 URL (or the `?beacon=` form) to yourself in a PS message and
   open it on the PS5. The probe is a controlled UAF: it may close/crash the
   browser tab. Reopen the URL; previous results are shown from localStorage.

Report the `P563-HIT-...` or `P563-ALL-CLEAN-...` line. One attempt per fresh
browser process is the meaningful run; close and reopen the browser between
attempts.

Note: the public 14.10 research documents that FontFace reclaim is
console-specific (some consoles never reclaim across cold boots) and that the
FontFace UAF is second-stage only (it needs an address leak). A clean p563 run
does not by itself prove 14.23 patched anything.

## 6. Canvas UAF bidirectional R/W probe (p553) — primary 14.23 test

Public 14.10 research (ZigZagBoi1/PS5-14.10-Research) confirmed the
`getContext('2d')` reentrancy UAF (CVE-2026-43720) as a same-type Canvas2D
reclaim with full bidirectional R/W on 14.10; another researcher confirmed the
same probe on a PS5 Pro **14.20** (3/3 cold boots, identical markers). This page
tests whether 14.23 still ships it.

1. Upload `p553.html` into the repo's `docs/` folder (same folder as
   `index.html`). Pages rebuilds automatically.
2. URL: `https://<username>.github.io/ps5-webkit-test/p553.html`
3. Open it from a PS message link on the PS5.
4. Report the markers:
   - `CANVAS 2d=null` or `CANVAS-ERR` — the modal browser did not expose Canvas2D;
     the probe could not run, so this is not evidence of a patch.
   - `PATCHED no UAF` — 14.23 fixed the reentrancy; the Canvas route is dead on
     this firmware.
   - `CHANNEL-OK` / `WRITE-OK` / `ALIAS-FOUND` / `REVERSE-OK` — live
     bidirectional Canvas2D R/W in the WebProcess; this is the primitive to
     build on.
   - `NO-RECLAIM` / `WRITE-MISS` — trigger exists but this run/boot did not
     reclaim; retry in a fresh browser process.
   - A tab close/crash is possible. Reopen the URL; the previous log is shown
     from localStorage.

The known blocker after a successful p553: the public 14.10 chain has the write
primitive but no ASLR/info leak (DAZ blocks reading heap pointers as float64).
p553 alone is not root; it is the strongest available browser primitive to
confirm on 14.23.

## 7. Optional allocator/JIT probe (p636)

`p636.html` repeats the same-type Canvas reclaim with `lineWidth` and prints the
public 14.10 allocator notes. PS5's WebKit is built with `ENABLE_JIT` off
(LLInt-only), so the page's "JIT-ACTIVE" verdict is a timing artifact, not a JIT
measurement; the same-type Canvas check duplicates p553's stronger test. Run it
only if p553 is inconclusive.

## 8. Fresh-process FontFace leak retry (p563c)

`p563` and `p563b` both ran in the same modal-browser process. The public 14.10
record says the FontFace reclaim window is one success per WebProcess and is
per-boot; a clean second run in the same process is **not** a 14.23 verdict.

1. Reboot the 14.23 console (or fully close and reopen the browser) so the
   WebProcess is fresh.
2. Upload `p563c.html` into `docs/`; open
   `https://<username>.github.io/ps5-webkit-test/p563c.html` **once**.
3. Wait ~6 seconds and screenshot.

Markers:

- `P563C-HIT-...-p58=...-p68=...` — the engine wrote heap pointers into a
  reclaimed ArrayBuffer; this is the first-stage leak.
- `P563C-CLEAN-208-fired-1` — trigger fired, no reclaim in this process.
- `P563C-CLEAN-0-fired-0` — the `then` getter never fired; probe/load problem,
  not a patch result.
- `P563C-T1000-fired-1` — the WebProcess survived the first second.
- If the page closes, reopen it; earlier markers are kept in localStorage.

A clean result on a fresh process is meaningful evidence that 14.23 patched the
FontFace path or that this console cannot reclaim the chunk. Do not keep
rerunning it in the same process.

## Optional: deploy with gh

`gh` is not installed and not authenticated in this environment. If you want the
assistant to create the repo and enable Pages, install/authenticate GitHub CLI
(`gh auth login`) or create the repo with the web UI above. Do not paste a
personal access token into chat.
