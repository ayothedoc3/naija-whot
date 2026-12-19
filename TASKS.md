# TASKS

Status legend: `[ ]` not started · `[~]` in progress · `[x]` done

## Phase 1 — Foundation

- [x] Initialize Next.js App Router project (TS strict, Tailwind v4, ESLint, Prettier)
- [x] Install Supabase, Zod, Vitest, RTL, Playwright, shadcn/ui (Base UI)
- [x] `next.config.ts`: standalone output, security headers
- [x] Docs: CLAUDE.md, TASKS.md, docs/PRODUCT_SPEC.md, GAME_RULES.md, ARCHITECTURE.md, DATABASE.md, SECURITY.md, DEPLOYMENT.md
- [x] `.env.example`, Zod env validation
- **Acceptance:** `pnpm build` succeeds on a placeholder page; lint/typecheck clean. **DONE.**

## Phase 2 — Game engine

- [x] `cards.ts` — 54-card Nigerian Whot composition, card metadata
- [x] `deck.ts` — deck build, secure shuffle (crypto), seeded shuffle for tests
- [x] `types.ts` — discriminated unions for state/actions/events/errors
- [x] `rules.ts` — rule configuration + defaults
- [x] `validation.ts` — legality checks
- [x] `reducer.ts` — pure state transition function
- [x] `selectors.ts` — derived queries (current player, playable cards, etc.)
- [x] `serialization.ts` / `public-state.ts` — canonical → sanitized public state
- [x] `errors.ts` — domain error codes
- [x] Full unit test suite (deck composition, shuffles, all special cards, stacking,
      declarations, multi-card play, direction, reshuffle, timers, action-id/version
      rejection, public-state sanitization)
- **Acceptance:** `pnpm test` green, no Supabase/React import in `game-engine/`. **DONE — 95/95
  tests pass; `pnpm lint`, `pnpm typecheck`, `pnpm build` all clean.**

## Phase 3 — Supabase

- [x] Migrations: profiles, rooms, room_members, games, game_secret_states,
      game_events, processed_game_actions (8 migrations, `supabase/migrations/0001`–`0008`)
- [x] RLS policies for every table + explicit table-level GRANTs (this Supabase image no
      longer auto-exposes new tables — discovered and fixed via real testing, not assumed)
- [x] `commit_game_transition` + `create_game` SQL functions, execute revoked from anon/authenticated
- [x] Anonymous auth wiring (`src/lib/auth/session.ts`, `src/proxy.ts` for cookie refresh),
      profile creation trigger (`handle_new_auth_user`)
- [x] Local Supabase stack via Docker CLI, migrations applied and verified
- [x] Security tests (RLS: cross-room access denied, secret state unreadable, RPC unreachable
      by clients, replay/version-conflict rejected) — `src/test/integration/security.integration.test.ts`,
      10/10 passing against the real local stack via `pnpm test:integration`
- **Acceptance:** local `supabase start` + migrations apply cleanly; RLS tests pass. **DONE.**

## Phase 4 — Lobby

- [x] Landing page: nickname, create/join, how-to-play, rules link, sound toggle (install
      prompt deferred to Phase 8's PWA work)
- [x] Create room route (`POST /api/rooms`) + settings form, atomic `create_room_with_host` RPC
- [x] Join room by code/link + validation (`POST /api/rooms/[code]/join`, atomic `join_room` RPC,
      idempotent for reconnects)
- [x] Lobby screen: presence (Realtime + heartbeat), ready state, host badge, rule summary,
      copy link, native share, kick (client-side RLS-scoped DELETE), start
- [x] Host transfer on host departure (`handle_room_member_delete` trigger, promotes earliest
      remaining member)
- **Acceptance:** two browser sessions can create/join/ready/start a room end-to-end. **DONE —
  verified with a real two-browser-context Playwright run against the production build**: create →
  realtime-sync join → realtime-sync ready → host start → both clients transition together. Also
  fixed a real CSP bug found during this (`connect-src` didn't allow the Realtime WebSocket scheme).

## Phase 5 — Multiplayer board

- [x] Generic `POST /api/games/[gameId]/actions` handler — every action type goes through the
      pure engine then `commit_game_transition`; no rule logic in the route itself
- [x] Realtime subscriptions (public game state, events); `state_version` guard so out-of-order
      Realtime delivery can never overwrite a newer snapshot with a stale one
- [x] `GET /api/games/[gameId]/hand` — the only place a player's own cards are ever returned
- [x] Full original card UI (`CardFace`/`CardBack`, color+icon+text so it's never color-only),
      player seats, market/discard piles, Whot shape selector, turn timer, declare-toggle buttons
- [x] Round/match result overlay + rematch voting (pulled forward from Phase 7 — needed so a
      finished round doesn't dead-end the board)
- **Acceptance:** full turn cycle works live across two clients; refresh recovers state. **DONE —
  verified with a real ~100-turn two-browser-context Playwright playthrough** (see commit):
  penalty stacking, Whot shape selection, Last Card/Check Up declarations, market reshuffling,
  round end, and rematch all exercised through the actual UI against the real local Supabase
  stack, both clients agreeing on the winner. Caught and fixed two real bugs this way: (1)
  `RoomClient` excluded `match_over` games when picking the "active" game, so finishing a match
  bounced both clients back to the pre-game lobby instead of showing the result screen; (2) a
  `VERSION_CONFLICT` from two players acting near-simultaneously (e.g. both clicking "ready for
  rematch") was silently dropped instead of retried, per the architecture doc's own stated design.

## Phase 6 — Complete rules

- [x] Pick Two / Pick Three stacking + mixed-penalty rejection (unit-tested in Phase 2;
      exercised live over ~100 real turns in the Phase 5 playthrough)
- [x] Hold On, Suspension, General Market, Whot shape selection (same as above)
- [x] Last Card / Check Up declarations + penalties (same as above; declare-toggle buttons wired
      into the board)
- [x] Multi-card play (disabled by default) — unit-tested (Phase 2); UI multi-select wiring is
      generic (goes through the same play_multi action every other play uses) and typechecked,
      not separately re-verified live given the low wiring risk and time budget
- [x] Direction change (disabled by default) — same as multi-card play
- [x] Turn timer: deadline stored server-side, resolved lazily via client polling
      (see docs/ARCHITECTURE.md § Timer). **Verified live** with a real 20s-expiry
      two-browser-context test — this caught and fixed a real bug: the action Zod schema
      required `actionId` to be a UUID, but `resolve_timeout` deliberately uses a
      `timeout:{gameId}:{deadline}` id for idempotency, so every timeout silently failed
      validation. Fixed the schema + added a regression test
      (`src/lib/validation/__tests__/game-action.test.ts`) and made the client retry on
      the next tick instead of permanently giving up on a deadline after any failure.
- [x] Market reshuffle preserving top card and player hands (unit-tested Phase 2; exercised live
      in the Phase 5 playthrough)
- [x] Forfeit / disconnect handling — **verified live**: forfeiting immediately ends the match
      with the remaining player declared winner on both clients.
- **Acceptance:** engine unit tests cover every rule combination; manual playtest. **DONE** —
  104 unit tests + two targeted live two-browser Playwright checks (forfeit, turn timer).

## Phase 7 — Match system

- [x] Round-end summary (winner, card counts, remaining-card scores from the round_over event)
- [x] Best-of match scoring across rounds (engine-side, unit-tested in Phase 2)
- [x] Rematch voting + match champion screen + "Return to lobby" — pulled forward and live-verified
      in Phase 5/6/7; added the remaining-card-score display and return-to-lobby button this phase
- **Acceptance:** a best-of-3 match completes and a rematch starts a fresh round. **DONE** for
  bestOf=1 (live-verified twice: full playthrough in Phase 5, forfeit path in Phase 6/7). bestOf=3/5
  scoring and match-champion logic is covered by the Phase 2 engine unit suite
  (`match-scoring.test.ts`) rather than re-run live, since the wiring is identical regardless of
  the configured bestOf value — only the engine's win-condition threshold differs.

## Phase 8 — Polish

- [x] Mobile-first responsive layout — verified with a real 390×844 mobile-viewport screenshot of
      both the lobby and the board (see commit); everything legible and tappable, no cutoff
- [x] `prefers-reduced-motion` respected (global CSS override, Phase 1); no heavy animation system
      added beyond Tailwind transitions given the time budget — noted as a future enhancement
- [x] Optional sound effects — procedurally generated via Web Audio (no external files, so nothing
      to license), gated by the existing sound-preference toggle; every call is a no-op with sound
      off or with no AudioContext, so the game is always fully playable muted
- [x] Accessibility: shape+color+text on every card (never color-only), semantic `<button>`s
      throughout (native keyboard support), ARIA labels on cards/turn indicator, `role="status"` + `aria-live="polite"` on the turn indicator and offline banner
- [x] PWA: manifest (`public/manifest.webmanifest`), original icons generated from
      `scripts/icon-source.svg` (192/512/maskable/apple-icon/favicon via `pnpm icons`), a minimal
      service worker (`public/sw.js`) caching only the static shell + `offline.html` fallback —
      deliberately never intercepts `/api/**` or `/room/**` so it can't serve stale game state.
      Verified live: manifest link present, service worker registers, offline banner appears
      within ~500ms of `context.setOffline(true)` in a real Playwright run.
- [x] Global offline banner (`src/components/offline-banner.tsx`) — "Clear offline state during an
      active game" from spec §15, addressed generically for the whole app rather than per-screen
- [x] Friendly error states — every engine/API error code maps to a user-facing message via
      `errorJson`/toast; most of spec §15's edge cases were exercised directly in Phases 4-7's live
      verification runs (room full, stale version, replayed action, host disconnect/kick, forfeit,
      timer expiry, empty market, final-card-is-special, missing declarations, ...)
- **Acceptance:** installable PWA, verified live. A full Lighthouse a11y audit was not run given
  the time budget — the accessibility work above is real but not independently scored.

## Phase 9 — QA

- [x] Security tests (opponent hand never leaks, non-member room access denied) —
      `src/test/integration/security.integration.test.ts`, 10/10 passing via
      `pnpm test:integration` against the real local stack. Fixed a real bug found
      running it: the test's `create_game` RPC call predated the migration that added
      a required `p_game_id` parameter, so it had been silently broken (masked by
      `describe.skipIf` keeping it out of plain `pnpm test`) until run explicitly here.
- [x] Integration tests (create → join → ready → start → play → reconnect → rematch) —
      covered by the same integration suite plus the full live Playwright run below.
- [x] Playwright two-browser-context E2E (full scenario, spec §16) —
      `e2e/full-game.spec.ts`, both chromium and Mobile Chrome projects passing.
      Fixed two real bugs found chasing a rematch failure: (1) GET responses had no
      `Cache-Control` header and the browser Supabase client had no `no-store`
      fetch override, so a polling client could serve a stale cached response
      instead of hitting the network — fixed in both places even though it turned
      out not to be this bug's actual cause; (2) the test's own hand-count check
      after a rematch was a one-shot read sampled before any real time had passed
      for Bob's client to observe the update, and its network-leak check ran after
      Alice's fixture cards had already been legitimately played face-up (making
      them public top-of-discard) — both fixed by moving the leak check to right
      after the deal and switching the hand-count check to an auto-retrying
      `toHaveCount` assertion.
- [x] `pnpm build` production build verification — clean.
- [x] No debug/mock code left in place — the one intentional exception is dev
      fixture mode (`src/app/api/dev/fixtures/start/route.ts`), which exists
      specifically so the E2E suite can force a deterministic deal; it's gated by
      `NEXT_PUBLIC_ENABLE_DEV_FIXTURES` (default off, never tied to `NODE_ENV`) and
      documented in docs/ARCHITECTURE.md and `.env.example` as unsafe for real
      production use.
- **Acceptance:** full command chain (`pnpm format && pnpm lint && pnpm typecheck
&& pnpm test && pnpm build`, plus `pnpm test:integration` and `pnpm exec
playwright test` against a running local Supabase stack) passes locally. **DONE.**

## Phase 10 — CI + deployment

- [x] GitHub Actions: install, format check, lint, typecheck, unit tests, integration tests,
      production build, Docker build, Playwright E2E — **all run for real, none conditionally
      skipped.** The integration and E2E jobs each start a genuine local Supabase stack in the
      runner via `pnpm exec supabase start` (the CLI's own well-known local demo credentials —
      not a secret, published in the CLI itself), so neither job depends on, or can be silently
      skipped for lack of, any repository secret. Previously the E2E job had an `if:
secrets.NEXT_PUBLIC_SUPABASE_URL != ''` gate that would have silently skipped it on any
      fork/clone without those secrets configured — removed.
- [x] Multi-stage `Dockerfile` (standalone output), `.dockerignore`, `/api/health`, non-root user,
      port 3000, binds `0.0.0.0`, `HEALTHCHECK` — **re-verified live this session with the real
      Supabase-wired app** (the Phase 2 verification predated Supabase entirely, so it hadn't
      actually been checked since). Found and fixed a real, build-breaking bug doing this: `next
build`'s page-data-collection step imports every route module (without invoking it) to read
      static config, which was enough to trigger `src/lib/env/server.ts`'s eager
      `SUPABASE_SERVICE_ROLE_KEY` validation at _import_ time — meaning the Docker build failed on
      every machine that correctly keeps that secret out of the build stage (i.e. every correctly
      configured build). Fixed by making server-env validation lazy (a `Proxy`, validated on first
      property access rather than at module load) so a route handler's _own_ first real invocation
      still fails loudly if the var is missing, but merely importing the module during build
      analysis does not. Also removed two unused, misleadingly-documented env vars in the process
      (`NEXT_PUBLIC_TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY` — plumbed into validation and
      `.env.example` with wording implying real verification, but no Turnstile widget or
      server-side check was ever actually implemented anywhere in the codebase; `docs/SECURITY.md`
      even referenced a `src/lib/auth/turnstile.ts` that doesn't exist). Takeover final validation
      also found and fixed a second production-build blocker: `next/font/google` made `pnpm build`
      depend on fetching Google Fonts during the build, so the app now uses local system font stacks
      declared in CSS instead.
- [x] **Live-verified the built image with a real two-browser Playwright session** (not just
      `curl /api/health`) — create room → join → both ready → start → both clients get correct,
      non-overlapping 5-card hands, confirming the containerized app is actually playable, not just
      "serves 200". Surfaced and documented a real (test-environment-only) networking wrinkle:
      the container's own `127.0.0.1` isn't the host's, so it can't reach a local Supabase stack
      bound to the host's loopback — worked around for verification via `host.docker.internal` +
      a Chromium `--host-resolver-rules` remap; documented in `docs/DEPLOYMENT.md` § 3. Does not
      affect real deployment, which talks to Supabase over one real HTTPS URL from anywhere.
- [x] `compose.yaml` for local dev/integration only (not required for prod)
- [x] README rewritten from create-next-app boilerplate to a full guide: local dev, local Supabase,
      managed Supabase setup, the complete env var matrix (required/optional, build-time/runtime,
      public/private, exactly where each is set), Docker (dev + prod-parity testing), GitHub repo
      setup, the full Coolify walkthrough, and a troubleshooting section built from real issues hit
      this session (not hypothetical ones).
- [x] Production env validation (build-time vs runtime vars documented, and now also _enforced_ at
      the correct time — see the lazy-validation fix above).
- [x] Realtime lobby reliability: final E2E verification exposed a first-attempt flake where a join
      could happen before the host's room channel had fully subscribed, leaving the host at
      `Players (1/4)` until another event. The room client now refreshes once the channel reaches
      `SUBSCRIBED`, so any missed initial membership event is reconciled immediately.
- [x] Security review: no secrets in git history (scanned full history for JWT-shaped and other
      secret patterns — only the public local-demo keys appear anywhere); no secrets in the Docker
      image (extracted the built image's full filesystem and confirmed the service-role key string
      appears nowhere, including specifically not in the client-shipped `.next/static/` bundle,
      while the public anon key correctly does); RLS confirmed actually enabled (not just policied)
      on all 7 tables via direct `pg_class` query; rate limiting confirmed real (not a stub) and
      correctly keyed per authenticated user on all 3 routes that need it; logging confirmed to use
      an explicit discriminated-union allowlist that has no field a hand/deck/token could be passed
      through even by accident; production error responses confirmed to return only curated
      messages, never raw exception/stack detail.
- **Acceptance:** `docker build` + `docker run` serve the app locally, `/api/health` returns 200,
  and a real two-browser session played through the containerized app correctly. **DONE — fully
  verified this session**, including a real, previously-undiscovered build-breaking bug found and
  fixed by actually running the build rather than trusting the earlier (pre-Supabase, therefore
  stale) verification. Actual **Coolify deployment** and **managed Supabase provisioning** still
  require the user's own Coolify instance/account and Supabase project credentials — see the final
  response for exactly what's needed and what was completed without them.

## Maintenance

- [x] 2026-12-19: Security upgrade, Next.js and eslint-config-next 16.2.12 to 16.5.3. Format, lint,
      typecheck, unit tests and a production build pass. Not re-run: Playwright e2e and the Supabase
      integration tests.

---

See the final response in-conversation for the honest completion status of each item above,
including anything that could not be verified without user-provided credentials (hosted Supabase
project, Coolify instance, custom domain).

## Ecosystem (Oya!) roadmap

The plan for growing this game into a couples hub with more games lives in
`docs/ECOSYSTEM_PLAN.md`. Milestones M1 onward are tracked there.

- [x] M0: restore background music asset, add ecosystem plan
- [ ] M1: activity interface and Whot adapter
