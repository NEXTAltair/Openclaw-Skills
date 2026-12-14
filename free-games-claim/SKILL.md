---
name: free-games-claim
description: "Find and claim free-to-keep games on Epic Games Store, Steam and GOG with the OpenClaw browser on a signed-in, headed profile. Lists current/upcoming giveaways from public endpoints, claims pending ones, and keeps a ledger so nothing is clicked twice."
metadata:
  openclaw:
    requires:
      bins: [node]
    dependsOnSkills: []
    localWrites: ["free-games-claim/state/claims.json"]
    modifiesRemoteData: ["Epic Games / Steam / GOG account libraries (adds free licenses)"]
---

# Free games claim

Use when asked to check or claim free games (Epic weekly freebies, Steam free-to-keep promos, GOG giveaways), or when a scheduled run fires.

Detection is a script (no sign-in). Claiming is browser work on the user's own signed-in store accounts: the same buttons a person would press.
Store knowledge comes from [spin311/epic-free-games-claim](https://github.com/spin311/epic-free-games-claim) (GPL-3.0). Nothing was copied; re-check that repo when a store page changes.

## 1. Detect

```bash
node {baseDir}/scripts/free_games.mjs pending            # what needs a claim attempt now
node {baseDir}/scripts/free_games.mjs list               # current + upcoming, with ledger status
node {baseDir}/scripts/free_games.mjs pending --stores epic,gog
```

- `pending` = free right now, not yet `claimed|owned|unavailable|skipped`, and under 3 `failed|captcha` attempts.
- Exit code 2 means a store parse/fetch failed; the `errors` array names it. Report it as "store page changed or unreachable", do not guess.
- Zero pending is normal (Steam and GOG often have nothing). Then stop; no browser.

## 2. Browser route (must be headed and signed in)

Epic sits behind Cloudflare: a headless managed browser gets stuck on "Just a moment..." (verified 2026-12-14). Use a profile that runs a visible browser and already holds the store logins:

- `profile="user"` (existing-session, the user's real Chrome) when they are at the computer, or
- a dedicated managed/remote profile with `headless: false` that the user signed into once via Browser handoff (Take control).

On this host the profile is `games` (managed, `headless: false`, cdpPort 18803, shown through WSLg via a Gateway systemd drop-in that sets `DISPLAY=:0`). A headed Chromium passed Epic's Cloudflare check in ~8 s (2026-12-14). Pass `profile="games"` on every browser call. Elsewhere, check `browser action=profiles` and use the profile recorded in the workspace notes for this skill.

First-time setup: open `https://store.epicgames.com/`, `https://store.steampowered.com/login/` and `https://www.gog.com/` in `games`, and hand off to the user to sign in to each. The logins persist in that profile. Never type store passwords; sign-in, 2FA and captchas are the user's (handoff). If no usable headed profile exists, report that as the blocker with the detected list instead of trying headless.

## 3. Claim per store

Keep one tab per game, pass `targetId` from each response, snapshot after any navigating click. Close the tab when done.

### Epic (`store.epicgames.com/.../p/<slug>`)
1. Open the listed URL with `?lang=en-US` appended (button labels are matched in English).
2. Read the buy button (`[data-testid="purchase-cta-button"]` or the sidebar buy button):
   - `In Library` / `Owned` -> record `owned`.
   - `Get` -> click it.
   - Header shows `Sign in` -> record `signed-out`, ask the user to sign in.
   - Region/content gate saying it is unavailable in your region -> record `unavailable`.
   - Mature-content age gate -> answer with the page's own control, then continue.
3. After `Get`, a checkout appears (often in an iframe; snapshot with `frame` or full snapshot). Handle in a loop for up to ~60 s:
   - `Device not supported` modal -> `Continue`.
   - EULA/refund dialog -> `I Agree` / `Accept`.
   - `Place Order` or `Add to library` -> click once.
   - hCaptcha/"security check" -> stop clicking, hand off to the user, record `captcha` if they don't clear it.
4. Success = a thank-you/"Download launcher" prompt, or the buy button turning `In Library`. Record `claimed`. Anything else: `failed` with a short `--note`.

Mystery-game slots have no slug yet; their URL is the free-games hub. Open it, pick the tile that says `Free Now`, and continue from step 2.

### Steam (`store.steampowered.com/app/<id>/...`)
1. Open the URL with `?l=english`.
2. Age check page -> pick a birth year making the user an adult and `View Page`.
3. `In Library` / "You own ..." banner -> `owned`.
4. In the purchase box marked free-to-keep / 100% off, click `Add to Account`. Ignore permanently free-to-play `Play Game` boxes; those are not giveaways.
5. Success dialog or "now in your library" -> `claimed`. Not signed in (`login` link in header) -> `signed-out`.

### GOG (`www.gog.com/en/game/<slug>`)
1. Open `https://www.gog.com/en/` on the signed-in profile.
2. Run in page (`act kind=evaluate`):
   `async () => { const r = await fetch('/giveaway/claim', {credentials:'include', headers:{Accept:'application/json'}}); return {status:r.status, body:await r.text()}; }`
   GET on purpose: GOG answers POST with 403.
3. `200` + `{}` or empty -> `claimed`; body mentions "already claimed" -> `owned`; 401/403 -> `signed-out`; 404 -> no giveaway running, `skipped`.

## 4. Record every outcome

```bash
node {baseDir}/scripts/free_games.mjs record --store epic --url "<listed url>" --outcome claimed --title "<title>"
```

Outcomes: `claimed owned unavailable failed captcha signed-out skipped`. Use the URL exactly as `pending` listed it (the key ignores locale and query).
`signed-out` does not count toward the attempt cap. `ledger` dumps the state.

## 5. Report

Reply in the user's language: what was claimed, what was already owned, what needs them (sign-in, captcha) with the tab/store, and what's coming next (`list` upcoming with dates in JST). Skip the report entirely on a scheduled run that claimed nothing and needs nothing.

## Scheduling

Epic rotates Thursdays 16:00 UTC (Fri 01:00 JST). One daily run (e.g. 01:30 JST) catches Epic, Steam and GOG. Create it with the `automations` tool, prompt "free-games-claim スキルで無料ゲームを確認して受け取り、必要なことだけ報告", isolated session. The browser profile must be running/reachable at that time.
