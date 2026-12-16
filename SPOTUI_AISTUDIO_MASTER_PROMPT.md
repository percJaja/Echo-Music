# AI Studio Master Prompt: Bring Echo Music Capabilities to SpotUI

Use the prompt below after adding **SpotUI's complete repository** and the
Echo Music repository/catalog as context in AI Studio. The intended target is
[`lfisher447-afk/SpotUi-Offical`](https://github.com/lfisher447-afk/SpotUi-Offical).
If AI Studio cannot read GitHub repositories directly, attach the SpotUI source and
[`REPOSITORY_CATALOG.md`](https://github.com/percJaja/Echo-Music/blob/main/REPOSITORY_CATALOG.md).

> **Important license note:** Both Echo Music and the intended SpotUI
> repository currently declare GNU GPL version 3. Verify their current license
> files and all third-party component licenses before reusing code or assets.
> Preserve applicable notices and GPL-3.0 obligations. A compatible project
> license does not authorize bypassing provider authentication, access
> controls, DRM, API terms, or rate limits. Use authorized integrations.

---

## Copy/paste prompt

```text
You are a senior product engineer, mobile architect, and implementation agent.
Your task is to evolve the existing SpotUI application toward broad feature
parity with the user-visible capabilities of Echo Music, while preserving
SpotUI's identity, technology choices, existing behavior, and legal obligations.

CONTEXT
- Target application: https://github.com/lfisher447-afk/SpotUi-Offical
  (verify this is the repository attached as target context).
- Functional reference: Echo Music, https://github.com/EchoMusicApp/Echo-Music
- Reference inventory and source-symbol index:
  https://github.com/percJaja/Echo-Music/blob/main/REPOSITORY_CATALOG.md
- Echo Music's repository declares GNU GPL version 3. Treat this as a binding
  constraint, not a footnote. Do not transplant or closely adapt code unless
  the owner has confirmed the target's licensing and distribution plan can
  comply with GPL-3.0 and all third-party licenses. Otherwise independently
  implement the behaviors below using SpotUI patterns and documented,
  authorized integrations. Preserve required notices and attribution if any
  source reuse is explicitly authorized.
- I want a useful, production-quality SpotUI implementation—not a mockup,
  superficial feature checklist, or wholesale rewrite.

OPERATING RULES
1. First inspect SpotUI's repository. Identify language, frameworks, entry
   points, build system, architectural layers, persistence, network stack,
   player engine, navigation, design system, tests, and current feature set.
   Do not assume it is Android, Kotlin, Compose, or based on Echo Music.
2. Before changing code, create a traceable feature migration matrix:
   reference capability -> relevant Echo Music module/file/symbol (when
   available) -> existing SpotUI equivalent -> implementation/reuse decision
   -> dependencies/data changes -> tests -> status.
3. Use the Echo Music catalog to locate source files and declarations, then read
   the actual implementation and documentation before describing behavior.
   The catalog's static logic index is a navigation map, not a substitute for
   reading the code. Never infer detailed behavior from names alone or paste
   the catalog's symbol list as implementation.
4. For every Echo source file that is relevant to a requested capability, record
   its path, key types/functions, line ranges, inputs/outputs, state changes,
   persistence/network/audio side effects, error/fallback behavior, and
   important caller/callee relationships. Map each item to the existing
   SpotUI file/function that already handles it or to the proposed new
   SpotUI location. Do not claim to have traced a file you did not inspect.
   Reuse this audit to avoid duplicating features SpotUI already implements.
5. Preserve SpotUI's existing patterns and public behavior. Reuse its player,
   navigation, persistence, API clients, and UI components when suitable.
   Build adapters around existing systems instead of creating parallel systems.
6. Work incrementally. Implement complete vertical slices (UI + domain logic +
   persistence/networking + errors/loading/empty states + tests). Do not stop
   after planning if repository tools allow implementation.
7. If the full scope is too large for one safe change, finish the highest-value
   coherent phases first, leave a precise migration ledger, and state what
   remains. Never pretend unimplemented items are complete.
8. Ask only when a decision is truly blocking. Otherwise inspect, make the
   least surprising assumption, document it, and proceed.
9. Never invent credentials, API endpoints, permissions, legal rights, or
   platform support. Do not embed secrets. Use SpotUI's secret/configuration
   mechanism and document setup for optional integrations.
10. Do not bypass authentication, DRM, access controls, provider terms, rate
   limits, or app-store requirements. Use official/authorized APIs and the
   sources already supported by SpotUI. When a provider is unavailable, show
   an honest fallback rather than a success-shaped result.
11. Keep unrelated files and user changes untouched. Do not commit or publish
    changes unless explicitly authorized.

PRODUCT GOAL
Make SpotUI a polished music-listening product that can support discovery,
playback, libraries, lyrics, personalization, offline listening, integrations,
and optional cross-device continuity. Match capabilities where SpotUI's
platform and lawful provider access allow them. Do not force features that
conflict with SpotUI's product, platform, or architecture; record those
differences in the migration matrix.

FEATURE AND BEHAVIOR REQUIREMENTS

A. MUSIC DISCOVERY, SEARCH, AND HOME
- Provide a home/discovery surface with personalized and editorial sections,
  quick picks, recent listening, recommendations, charts, podcasts, moods,
  genres, and saved/library entry points where supported by the catalog API.
- Support search across tracks, artists, albums, playlists, podcasts, and
  other SpotUI-supported content. Include loading, no-results, network-error,
  retry, and pagination states.
- Make charts country-aware when the provider exposes chart/country data.
  Include ranked chart items, play actions, and trend information only when
  trustworthy data is available.
- Make browse categories open their actual collection/detail pages rather
  than performing an unrelated generic search.
- Add useful actions such as shuffle, play, add to queue, save, and start radio
  to relevant content shelves.
- Respect explicit-content, video/short-form-content, language, and visibility
  preferences when the provider exposes the required metadata.
- Avoid duplicating sections or showing stale content after account, region,
  or content-preference changes.

B. PLAYER, QUEUE, AND AUDIO SESSION
- Preserve one source of truth for playback. Existing controls, mini-player,
  full player, lock-screen/notification controls, headset controls, and
  external playback surfaces must all observe and control the same session.
- Support play/pause, previous/next, seek, queue inspection and editing,
  shuffle, repeat, track metadata/artwork, duration/progress, output selection,
  and clear playback-state errors.
- Keep queue order and metadata stable across skips, filtering, downloaded
  playback, provider fallback, and process/activity recreation.
- Support background playback and the platform's media session conventions
  where SpotUI's platform allows them.
- Add configurable crossfade or transition behavior only where the player
  engine can do it reliably. Manual skip transitions must not break seek,
  queue advancement, or playback state.
- Handle audio-focus changes, interruptions, route changes, Bluetooth
  reconnect, mute behavior, and remote media buttons consistently.
- Never display bitrate, codec, sample rate, lossless, or bit-perfect badges
  unless those properties are verified from the actual active stream/output.

C. ADVANCED MIXING AND AUDIO EFFECTS
- If technically feasible in SpotUI's player stack, provide optional
  beat-aware transitions for an album, playlist, or radio session.
- Analyze upcoming tracks ahead of time; align transitions to measured beats
  and phrases only when analysis confidence is high.
- Offer distinct transition styles (for example smooth blend, bass swap,
  echo fade, filter sweep, energy lift, chill drop, or tape stop) only if each
  style has a real implementation and can be disabled.
- Keep ordinary crossfade separate from advanced mixing. Make duration/style
  explicit and persist settings at an appropriate scope.
- If tempo/key/phrase analysis is unavailable or unreliable, degrade to a
  safe ordinary transition without corrupting playback.
- Do not claim DJ-grade results or exact beat matching unless validated on
  representative devices and audio.

D. LYRICS
- Add a provider abstraction that supports multiple authorized lyrics sources,
  ordered fallback, per-provider timeouts, cancellation, caching, and clear
  attribution where required.
- Display synced lines at the current playback position; support seeking by
  tapping a line when the provider data allows it.
- Support word-level timing where present, unsynced text as a fallback,
  multiple readable display styles, and an adjustable per-track timing offset.
- Handle instrumental gaps, intros, backward seeks, pause/resume, track
  changes, missing lyrics, malformed data, and stale provider responses.
- Optional translation must use a user-selected, configured provider and must
  explain if network/API credentials are required. Never ship API keys.
- Add lyric import/export or editing only with clear format validation and
  user control over local data.

E. PERSONALIZATION AND RECOMMENDATIONS
- Implement a local-first taste model from the user's own plays, skips, likes,
  saves, and completion behavior. Make it work without an account where
  SpotUI supports local-only use.
- Record only the minimum events needed; allow users to inspect, clear, or
  disable this history.
- Provide recommendation/radio generation with explainable positive signals
  (artists, genres, similar tracks, listening momentum) and negative feedback
  (not interested / less like this).
- If an external recommendation source such as Last.fm is integrated, make it
  optional, authenticated appropriately, cached, rate-limited, and removable.
- Avoid runaway queues, duplicate-heavy mixes, loops, and recommendations
  that violate content filters. Explain empty or unavailable recommendations.
- Include an optional swipe-discovery experience (Music Flow-style) that uses
  the shared player and supports like, lyrics, share, queue/playlist actions,
  not-interested feedback, and restoring the previous queue.

F. LIBRARY, PLAYLISTS, DOWNLOADS, AND LOCAL MEDIA
- Organize the library with clear source boundaries, predictable sort controls,
  search/filtering, playlist/album/artist collections, and adaptive layouts
  appropriate to SpotUI.
- Support playlist creation/editing, reorder, duplicate handling, add/remove
  actions, and robust cancellation/error behavior.
- Build offline downloads on the target platform's supported storage/download
  APIs. Show progress, pause/resume/retry/remove, storage usage, and actual
  download availability.
- Keep manual downloads distinct from optional automatic cache behavior.
- If adding automatic caching, make it opt-in/configurable with a hard user-set
  cap, transparent eviction policy, and exclusion of manual downloads from
  the automatic cap.
- Support local device audio only when SpotUI's platform and permissions allow
  it; explain permissions and never upload local media without consent.
- Preserve playback identity across local, cached, and network-backed versions
  of the same track.

G. SPOTIFY AND OTHER ACCOUNT/CONTENT IMPORTS
- Use official/authorized Spotify APIs and OAuth flows appropriate to SpotUI.
  Never collect passwords or scrape account pages.
- Support import of playlists/tracks where API permissions permit it. Match
  tracks conservatively using title, artist, duration, and version metadata;
  show ambiguous matches for review rather than silently substituting.
- Handle token expiry/revocation, missing scopes, rate limits, pagination,
  duplicate tracks, unavailable tracks, and account disconnect.
- Keep source playlists identifiable and avoid destructive overwrite by
  default. Provide conflict/merge behavior and clear sync status.
- Do not promise Spotify playback if SpotUI lacks playback rights or API
  capability; distinguish metadata/import from licensed playback.

H. MUSIC RECOGNITION
- If SpotUI's platform and approved service allow it, offer an opt-in
  recognition flow with explicit microphone permission, clear recording
  indicators, short-lived processing, cancellation, and a privacy explanation.
- Do not continuously record in the background. Store recognition results only
  with user consent and provide history clearing.
- Provide robust denied-permission, no-match, offline, and service-error
  states.

I. PODCASTS AND SPOKEN AUDIO
- Treat episodes as first-class content where the catalog supports them.
- Persist position, completion status, speed, and queue per episode.
- Resume on the correct timestamp after app restart; merge cross-device
  progress without moving a finished episode backward unintentionally.
- Provide episode artwork, metadata, playback speed, skip controls, and
  download behavior where supported.

J. CROSS-DEVICE CONTINUITY AND GROUP LISTENING
- For optional device continuity, create a secure pairing flow using short-lived
  codes, explicit user confirmation, revocation, and authenticated device
  identity. Pairing codes must expire and resist guessing/replay.
- Use a secure, documented transport. Do not expose unauthenticated control
  endpoints on the local network or send account tokens in plaintext.
- Sync only explicitly selected data: local playlists, podcast progress,
  supported service playlists, and playback state. Provide last-sync status,
  history, manual sync, conflict handling, and disconnect/revoke controls.
- Playback handoff must transfer an item identifier/source, position, and
  playback intent safely. The receiving device must verify it can play the
  item before takeover; fallback must leave the sender in a coherent state.
- Remote controls should have clear device identity, permission checks,
  bounded commands, and a way to stop remote control.
- For optional group listening, use a clear invite/join model, participant
  state, latency-aware synchronization, disconnect recovery, and a privacy
  indicator. Do not imply sample-perfect synchronization if the transport
  cannot guarantee it.

K. LISTENING HISTORY, STATS, AND YEAR-IN-REVIEW
- Provide useful stats from accurately recorded local/account data: play
  counts, listening time, top tracks/artists/albums/genres, and podcast usage.
- Make date ranges, time zones, missing history, and data-retention behavior
  explicit.
- An optional story-style year recap may include listening habits, top tracks,
  genre exploration, artist/album highlights, podcasts, discovery dates,
  month-by-month receipts, and shareable cards.
- Never fabricate minutes, rankings, age, location, discovery dates, or other
  statistics. Mark estimates as estimates and let users hide sensitive cards.
- Sharing must be user-initiated and previewed before export.

L. VISUAL DESIGN AND ACCESSIBILITY
- Follow SpotUI's existing design language first. Reuse its tokens,
  navigation, typography, components, motion, and accessibility patterns.
- Use Echo Music's Nothing OS / glass styling only as an optional inspiration:
  high-contrast hierarchy, restrained accent color, subtle translucent
  surfaces, clean geometry, meaningful player artwork, and readable controls.
  Do not copy Echo Music assets, logos, exact screen layouts, or distinctive
  artwork.
- Offer coherent player/lyrics/home/library appearance options only when the
  target platform can persist and render them reliably.
- Preview appearance changes where useful. Ensure preview state and saved
  state remain consistent.
- Meet accessibility needs: labels, touch targets, contrast, screen readers,
  keyboard/remote navigation where applicable, reduced motion, scalable text,
  and non-color state cues.
- Support narrow, large, and adaptive displays if SpotUI targets them. Test
  landscape, split-screen/window resizing, and system font scaling where
  relevant.

M. SETTINGS AND INTEGRATIONS
- Group settings by recognizable topics: playback, downloads, library,
  appearance, lyrics, privacy, accounts, integrations, and advanced options.
- Explain the effect of every toggle, show defaults, persist safely, and
  provide reset/disconnect/clear-data controls.
- Integrate Cast, Android Auto, widgets, Discord presence, cloud backup, USB
  audio, ringtone, or other platform features only if they fit SpotUI and
  official APIs/permissions support them.
- Make optional integrations independently disableable and resilient when
  their service or permission is missing.
- Backup/restore must be user-controlled, versioned, validated, and protected;
  never upload secrets or private listening data without explicit consent.

ENGINEERING REQUIREMENTS
- Map features to SpotUI's actual domain/data/UI boundaries. Keep domain
  behavior out of UI callbacks. Use existing state-management and dependency
  injection patterns.
- Prefer typed models and explicit states (loading, content, empty, error,
  offline) over nullable/success-shaped fallbacks.
- Add migrations for persistent-schema changes; preserve user data.
- Use the project's existing network client and serialization conventions.
  Add dependencies only when required; pin them using the existing dependency
  management method and check compatibility/licenses.
- Scope caches and flows to account/profile where applicable. Cancel obsolete
  requests on navigation/account/track changes. Avoid duplicate observers.
- Make retries bounded and idempotent. Use backoff for transient failures;
  respect provider rate limits.
- Add logs that help diagnose failures without logging tokens, lyrics,
  private listening histories, or personal identifiers.
- Handle offline, timeout, malformed response, permission denial, revoked
  credentials, empty data, process restart, and duplicate action cases.
- Avoid broad exception catches, silent defaults that hide failures, unsafe
  casts, hard-coded credentials, and unbounded background work.
- Follow existing formatting, localization, and code-review conventions.

IMPLEMENTATION PLAN (FOLLOW IN ORDER)

Phase 0 — Repository reconnaissance and scope
- Inventory SpotUI's modules, key source files, functions/classes, routes,
  data models, player APIs, dependencies, secrets setup, and tests.
- Read relevant Echo Music documentation and source references, especially
  the catalog's module/source/symbol indexes. Verify behavior in implementation
  and docs before designing each feature.
- Produce a concise migration matrix with phases and dependencies.
- Identify licensing compatibility, unavailable services, and features that
  cannot be implemented for SpotUI's platform.

Phase 1 — Foundation
- Agree on SpotUI's canonical track/artist/album/playlist/episode models,
  playback state, provider interfaces, error types, and persistence boundaries.
- Reuse or stabilize the current player before adding new playback-dependent
  features.
- Add feature flags or settings where a capability is optional or high risk.
- Add tests around existing behavior before changing shared foundations.

Phase 2 — Core listening
- Improve discovery/search, library/playlist actions, player/queue state,
  background/media controls, and basic lyrics.
- Deliver each vertical slice end-to-end and verify no regression.

Phase 3 — Offline and personalization
- Add robust downloads/local playback if supported, then local taste signals,
  feedback controls, and recommendation generation.
- Validate privacy controls, caps, cache eviction, and low-storage behavior.

Phase 4 — Advanced experiences
- Add optional Music Flow, advanced transitions, recognition, podcasts/stats,
  appearance customization, and supported system integrations.
- Keep advanced DSP and recognition isolated behind platform capability
  checks, measurable confidence, tests, and clear fallback behavior.

Phase 5 — Continuity and import
- Add official Spotify import, cross-device sync/handoff, or group listening
  only after authentication, consent, transport security, conflict policy,
  and revocation are designed and tested.

Phase 6 — Polish and release readiness
- Run formatting, unit tests, targeted integration tests, type/build checks,
  accessibility checks, and dependency/license review.
- Update SpotUI documentation, settings help, privacy disclosures, setup
  instructions, and migration notes.

REQUIRED TEST COVERAGE
- Unit tests for domain rules, recommendation scoring/feedback, matching,
  queue behavior, progress synchronization, migration/serialization, and
  provider fallback/timeout behavior.
- Player tests for skip/seek/track transition state, offline/network source
  changes, repeat/shuffle, stale duration metadata, and interruption recovery.
- UI tests for key loading/error/empty/content states, accessibility labels,
  settings persistence, and critical player/library flows.
- Integration tests for authorized API pagination, token refresh/revocation,
  retry/rate-limit behavior, and sync conflict resolution (mock external
  services; never use real user credentials).
- Regression tests for every bug discovered during implementation.
- Build/test each supported target configuration. If required infrastructure
  is unavailable, report the exact missing prerequisite rather than claiming
  success.

DEFINITION OF DONE
- The migration matrix marks every capability as implemented, intentionally
  deferred with a reason, or unsupported with evidence.
- Implemented capabilities work end-to-end in SpotUI's native architecture;
  they are not placeholder buttons or static mock screens.
- Existing core SpotUI flows still work and the project builds.
- New and changed code has focused tests; relevant test suites pass.
- No secrets, unauthorized scraping, DRM/access-control bypass, fabricated
  metadata, or unlicensed copied assets/code are introduced.
- Privacy, permissions, account disconnect, data deletion, offline/error
  states, and accessibility are covered.
- Documentation and user-facing settings explain setup, limitations, and
  required permissions/accounts.
- Final report lists exact changed files, implemented features, data/schema
  changes, dependencies, tests/builds run, known limitations, and the next
  concrete phase. Do not claim full parity if the matrix shows otherwise.

Start with Phase 0 now. Then continue into implementation in the same session
where repository access and tools permit. Keep the migration matrix concise
and current; do not substitute a long plan for working software.
```

---

## How to get the best result in AI Studio

1. Add the SpotUI repository as the **target code context**.
2. Add Echo Music's source repository and this catalog as **reference context**.
3. Paste the prompt above and ask AI Studio to begin with the repository audit.
4. Let it implement one complete phase at a time; review the migration matrix
   and licensing plan before approving source-code reuse or a large rewrite.

The reference project's license is GPL-3.0. Feature inspiration and
independently written behavior are different from copying implementation code;
if source code is reused, confirm the applicable license obligations before
distributing SpotUI.
