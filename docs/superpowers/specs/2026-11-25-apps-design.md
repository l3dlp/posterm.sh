# Apps: only paired apps reach the hub

Status: design, awaiting approval. Date: 2026-11-25.

## Intent

Today the operator's hub is kept private by Caddy allowing a handful of IP
addresses. That works, but:

- every new spoke server must be added to Caddy by hand;
- the operator wants to give access to a partner who must never think
  about IP addresses;
- an IP says little about who is behind it (shared or carrier-grade NAT).

What the hub can do (shells on servers, agents with write access) calls for
**serenity**: two independent locks, both checked on every request, and
each revocable per person or per device in one command.

The replacement: **the hub answers only paired POSTERM apps** (a Tauri app
for macOS, a vanilla Android APK), and **each person logs in with their own
token**. IP allowlisting goes away.

## Goals

1. **Device lock, in front of the hub.** The reverse proxy refuses any
   request that does not carry a known device key, before the hub's own
   routes see it. Every request counts: page, API, SSE, the terminal
   WebSockets, uploads, downloads.
2. **Apps are mandatory.** A plain browser is refused at the door, even
   with a valid token. The apps announce themselves with the User-Agent
   `posterm.sh`; the proxy checks it too, as a filter against ordinary
   browsers, **not** as a lock (it is trivially spoofed). The device key
   is the lock.
3. **Pairing, once per device.** `posterm device add <name>` on the hub
   prints a one-time pairing code (short-lived). Pasted into the app on
   first launch, it gets the app a long-lived device key, stored as an
   `HttpOnly` cookie in the app's webview. `posterm device rm <name>`
   revokes it instantly; `posterm device ls` lists devices with their
   creation and last-seen time.
4. **Token lock, unchanged in spirit.** After the device check, the hub
   still asks for a token on arrival, and asks again when the token has
   changed (same behaviour as today's login page and cookie).
5. **One token per person.** `posterm operator add <name>` prints a new
   operator token once; the hub keeps only its SHA-256 (same model as
   per-spoke tokens, `src/spokes.go`). `posterm operator rm <name>`
   revokes it, open sessions included. The existing token stays the main
   operator's, and `posterm token rotate` keeps rotating only it. Every
   operator has the same rights.
6. **The journal names the person.** Audit events record which operator
   acted (today only `web` or `api`).
7. **Spokes need nothing new.** `/join` stays open at the proxy (no device
   key, no app), guarded as today by the per-spoke token. A new spoke
   server needs no proxy change.
8. **Apps in the repo**, under `apps/`: `apps/desktop/` (Tauri, macOS) and
   `apps/android/` (vanilla Android: Java or Kotlin, the platform WebView,
   no framework). Both are thin shells around the hub's existing web UI.

## Non-goals

- Roles or per-lab permissions: all operators have the same rights.
- Windows or Linux desktop builds (macOS only for now; Tauri leaves the
  door open).
- An app store release (App Store, Play Store). Distribution is by
  download/sideload.
- Re-implementing the UI natively: the apps load the hub's own page.
- Replacing the hub's token auth with the device key, or the other way
  round. They stay independent.

## Anti-goals (would make this a failure even if it works)

- Any device key or operator token baked into an app build or committed to
  the repo (the repo is public).
- The User-Agent treated as a security boundary anywhere in code or docs.
- A lost phone forcing a token change for everyone, or a departing partner
  forcing a re-pairing of every device: the two locks must be revocable
  independently, per device and per person.
- Spokes breaking, or needing an app or a device key.
- Installation-specific values (domain, names) in code, `config/` or docs.
- A hub that cannot be used at all without the proxy: running without the
  device lock (local `127.0.0.1`, other installations) must keep working
  exactly as today. The device lock is opt-in.

## Constraints

- Project rules (`CLAUDE.md`): one Go binary, one port, no database, no JS
  build step; user-facing strings only in `src/web/i18n/{en,fr}.json`;
  README and README.fr updated together; `docs/design.md` kept true;
  installation-neutral docs and samples.
- Secrets live under `$POSTERM_DATA/secrets/` or as hash-only files written
  by whoever runs the command (as `spokes.json` is), never readable or
  writable by labs.
- The Caddy CSP forbids inline scripts.
- The hub keeps its existing defences (Origin check, login rate limit,
  constant-time compares).

## How it works (decided)

### Device check at the proxy: `forward_auth`

Decided by the designer (Claude), approved direction by the operator:
the proxy asks the hub whether the device is known, with Caddy's native
`forward_auth`. Reasons: keys stay hash-only in the hub, revocation needs no
proxy reload, and it works the same for every POSTERM installation.

- The hub exposes one small endpoint (name left to the builder, e.g.
  `/auth/device`) that only checks the device cookie against the hashed
  device list and the User-Agent, answering 2xx or 401/403. It reads no
  body and touches nothing else.
- The proxy config: `forward_auth` on everything except `/join` and the
  pairing endpoint; failures get the public page the site shows today.
  `config/Caddyfile.example` and `docs/caddy.md` get the reference block.
- The hub's own guard does not enforce the device lock (the proxy does);
  the endpoint is what makes it enforceable. Whether the hub should also
  enforce it itself when configured is left to the builder (see below).

### Pairing

- `posterm device add <name>` writes the device (hash of a fresh key, plus
  a hash of a one-time pairing code with an expiry, ~15 minutes) and prints
  the code. Same file ownership model as `spokes.json`.
- The app's first screen asks for the hub URL and the pairing code, then
  calls the pairing endpoint, which (if the code is valid and unused)
  answers with `Set-Cookie` for the device key (`HttpOnly`, `Secure`,
  long-lived) and burns the code. The app then loads the hub; the normal
  token login follows.
- The pairing endpoint is reachable without a device key, rate-limited like
  the login.

### Operators

- Operator tokens: hash-only registry, same model as spokes.
- The session cookie becomes per-operator (today it is one value derived
  from the single token), so that revoking an operator kills their
  sessions and the journal knows who acted. A rotated or revoked token
  makes the app fall back to the login page: that is the "asked again when
  it changed" behaviour.

### Apps

- Both apps: a single webview on the hub URL, User-Agent exactly
  `posterm.sh` (Tauri: window/webview user agent; Android:
  `WebSettings.setUserAgentString`), a first-run pairing screen, the hub URL
  remembered, and nothing else of their own. Downloads (the `ll` links),
  uploads (drag and drop / file picker), clipboard, and notifications
  should keep working as well as the platform webview allows.
- Icon: the PTSH post-it (`src/web/icon.svg`).

## Calls made by the designer (Claude), to be checked by the operator

- **Who writes what (pairing).** The hub drops privileges, so it cannot
  write a root-owned registry nor return a key it only knows the hash of.
  Decision: `posterm device add` (as root) writes the device name and the
  hash of a one-time code to a root-owned, hash-only file (like
  `spokes.json`). The device key is *derived*, not stored: HMAC of the
  device name and code with a root-only secret in `secrets/`, read by the
  hub at startup before dropping privileges. The hub can then compute the
  key at pairing and check it on every request, and nothing a lab can write
  lets it mint a valid key. Used codes and "last seen" go to a small file
  the hub owns: a lab could forge "last seen" or delete the used-code list,
  which only matters within the code's ~15-minute window and still needs
  the code itself. The per-operator session key follows the same model
  (root-only secret, derived cookie). The docs must say exactly this, no
  more.
- **What a refused request gets.** The reference proxy config answers
  `403` (with an optional static page). Never `200`: the apps treat `403`
  on the hub URL as "device not paired or revoked" and go back to the
  pairing screen. An installation may show its own page, as long as the
  status stays `403`.

## Left to the builder

- Endpoint names and the exact registry file format(s).
- Whether the hub additionally enforces the device lock itself when an
  option is set (defence if the proxy is misconfigured): the builder's
  call, opt-in, off by default.
- Key and code lengths, code expiry, "last seen" granularity.
- Kotlin or Java for Android; minimum Android version; how the APK and the
  macOS app are built and signed (CI or local), and whether they ship with
  the GitHub release.
- How push notifications behave inside the apps (Web Push support differs
  per webview); it is acceptable for a first version to have none in the
  apps.
- Order of work. Suggested: operators, then devices + proxy, then the
  Android app, then the macOS app.
