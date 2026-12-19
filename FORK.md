# Self-Maintained Fork (`sean2077/uu-remote-linux`)

Branch layout:

- `main`: pure mirror of `upstream/main` (`VallierDev/uu-remote-linux`), fast-forward only.
- `patched`: `main` + local patches listed below. Pull upstream by merging `main` into `patched` (never rebase or force-push).

## Local Patches

1. **Bounded peer/tracker/hook shutdown waits & lock-free peer close** (`src/main.rs`, `src/webrtc.rs`, `src/system_actions.rs`)
   - Bound `WebRtcSession::wait_for_desktop_end` (5 s, aborts stalled tracker task on timeout), `wait_for_desktop_trackers` (5 s), and `wait_for_session_hooks` (12 s) so a broken peer teardown cannot wedge the main signaling loop or block `SIGTERM` until systemd's 90 s `SIGKILL`.
   - Drop `webrtc_sessions` mutex before awaiting `close_peer` or `PortalDesktop::end_idle` across all `serve()` handlers and `idle_watch`, and run synchronous `PortalDesktop::end_idle` on a bounded `spawn_blocking` worker (5 s) off Tokio core threads.

2. **Portal video & CONTROL initialization bounds and diagnostics** (`src/webrtc.rs`, `src/video.rs`)
   - Bound `CONTROL_DATA_CHANNEL` initialization `channel.send` calls (5 s) and log early exits in `DesktopStream::spawn`, pre-ready metrics send, and `desktop_session::wait_ready` instead of returning silently.
   - Bound the `stream_desktop_at` SCTP readiness wait to 3 s once `PeerConnection` is `Connected` so lock-screen Portal restores cannot stall encoder startup indefinitely.

3. **OS-thread main-loop watchdog** (`src/main.rs`)
   - Dedicated `"uu-watchdog"` OS thread checks a monotonic heartbeat updated on every `serve()` iteration (plus a 5 s liveness tick). If the main event loop stalls for `UU_WATCHDOG_TIMEOUT_SECS` (default 90 s; `0` disables), log an error and exit with status 1 so systemd (`Restart=always`) immediately recovers the host.
