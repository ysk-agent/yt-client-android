# Downloader + offline player: request-delivery design

Status: **design only — do not build yet** (Yosuke, 2026-11-22).
Scope: how YT Client (the browsing app) hands video IDs to a future
downloader app (yt-dlp embedded) that also serves as the offline
player. Stream acquisition — URLs, signature handling, PoToken —
belongs to this downloader/player domain, not to YT Client (Yosuke's
ruling, 2026-11-22).

## Requirement that drives the design

Downloads take time, so the interaction must be publish/subscribe in
character: **the moment a video is selected, its download starts.**
No "collect a batch, then confirm" step. Selection is continuous —
the user keeps browsing and tapping while earlier picks are already
downloading.

## Chosen mechanism: ContentProvider as broker, queue as truth

- **Publish = one row insert.** For each selected video, YT Client
  inserts one row into the downloader's ContentProvider
  (`contentResolver.insert`). This is a lightweight Binder call: no
  screen transition, no foreground steal, safe to fire per tap.
- **The queue table is the source of truth.** Rows live in the
  downloader's own SQLite. The insert is the doorbell; the row is
  the durable request. Either app dying loses nothing.
- **Payload contract.** `videoId` is the only required field — the
  same ID-only contract the three Python clients already use between
  themselves. Title / channel name may ride along as display-only
  metadata; the downloader re-fetches authoritative info by ID.
  Quality (default 360p per the yt-player spec) is an optional field.
- **Idempotence.** Unique constraint on `videoId` + INSERT OR IGNORE:
  re-selecting a queued/downloaded video is a no-op by construction.
- **Cancel = delete.** Unselecting before pickup deletes the row.
  A one-way message channel cannot offer this; a queue can.
- **Status read-back on the same substrate.** Rows carry state
  (queued / downloading / done / failed); YT Client queries the same
  provider to render badges. No second channel needed later.

## Downloader lifecycle: event-driven, never resident

No always-running daemon. Android's model replaces it:

- A provider access starts the downloader's process on demand — the
  insert itself is the wake-up.
- On insert, the downloader registers the work with WorkManager
  (expedited for immediacy). WorkManager persists the request, so a
  killed process does not lose the download; the system re-runs it.
- While downloading, the worker runs as a foreground service with a
  progress notification, which also makes the process kill-resistant.
- `BOOT_COMPLETED` recovery rescans the queue after a reboot.
- Partial files resume via HTTP Range. State lives in rows, the
  process is disposable.

Concurrency and ordering are the downloader's internal policy
(FIFO, ~2–3 downloads in parallel); YT Client knows nothing of it.

## Rejected alternatives

- **One intent per video, fired in sequence.** An activity intent
  steals the foreground on every send and churns the receiver
  process; ordering is not guaranteed. Intents remain acceptable as
  a single-shot doorbell (e.g. one video from a detail screen), but
  even that path can simply insert a row — one mechanism preferred.
- **Batch intent on confirm.** Violates the core requirement:
  downloads must start at selection time, not at confirm time.
- **Shared file / shared SQLite.** App sandboxes do not share files;
  the provider exists precisely as the OS-sanctioned bridge.
- **Bound-service streaming (AIDL/Messenger).** True pub/sub shape,
  but binding lifecycle and process death force a persistent queue
  underneath anyway — at which point the provider queue alone is
  simpler.

## Open points (decide when building)

- Signing: if both apps share one signing key, a signature-level
  permission can close the provider to everyone else. YT Client and
  the yt-player line currently use different keys — align or not.
- Behaviour when the downloader is not installed (hide the action,
  or fall back to opening YouTube).
- Where downloaded files live and how the offline player (same app)
  exposes them to its library model — the yt-player design already
  assumes one common model for streams and local files.
