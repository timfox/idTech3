# Trinity compatibility and credits

This engine independently integrates compatibility ideas demonstrated by Ernie Miller's GPL-2.0 Trinity ecosystem. Source comments identify each affected implementation site rather than implying that idTech3 authored those ideas.

## Integrated ideas

* **Trinity Engine:** a server advertises `vr_support=1`; clients identify active VR with the value-gated `vr=1` userinfo key; only those clients use 32-bit `usercmd.buttons`. Legacy clients retain the 16-bit wire path.
* **Trinity Engine:** seekable, complete-state `.tvd` recordings and the map-spanning `TVL1` live stream are implemented by the server and client TV subsystems.
* **Trinity game module:** the optional damage-plum presentation setting is exposed as `cg_damagePlums`. Its bind-friendly `tv_forward`, `tv_backward`, `tv_next`, and `tv_prev` playback controls are also supported; `cl_tvSkip` selects the skip interval.
* **Trinity VR:** headset use is treated as a first-class launch profile. Opening an OpenHMD device advertises VR automatically; closing it restores the flatscreen marker.

These compatibility features do not bundle Trinity game data or Quake III assets. Trinity-specific game behavior still requires compatible game modules. The local OpenHMD path supplies orientation and software stereo; it is not a claim of full OpenXR controller, haptics, weapon-wheel, or room-scale parity with Trinity VR.

## Upstream credit

* [Trinity Engine](https://github.com/ernie/trinity-engine) — VR negotiation and TrinityVision design.
* [Trinity](https://github.com/ernie/trinity) — gameplay and presentation ideas.
* [Trinity VR](https://github.com/ernie/trinity-vr) — VR-focused launch and usability ideas.

## TrinityVision playback bindings

```text
bind leftarrow  tv_backward
bind rightarrow tv_forward
bind uparrow    tv_next
bind downarrow  tv_prev
seta cl_tvSkip 10
```

The skip commands apply to seekable `.tvd` files. Live `TVL1` streams support viewpoint switching but intentionally reject backward or forward seeks.

## TrinityVision (in-engine demo playback)

TrinityVision is the client-side **complete-state replay** path: seekable `.tvd` recordings and live `TVL1` byte streams. Implementation lives in `runtime/client/core/cl_tv.c`. It is separate from **[RTMP live publishing](IDTECH3_TV.md)** (`cl_stream_*` / Owncast ingest), which muxes rendered frames to an external service.

### Console commands

| Command | Role |
|---------|------|
| `tv_view` | Select viewpoint index (see `cl_tvViewpoint`). |
| `tv_view_next` / `tv_next` | Next player viewpoint (aliases). |
| `tv_view_prev` / `tv_prev` | Previous player viewpoint (aliases). |
| `tv_seek <msec>` | Absolute seek on seekable `.tvd` (relative to recording timeline). |
| `tv_forward` / `tv_backward` | Relative skip by `cl_tvSkip` seconds (seekable `.tvd` only). |

Live playback rejects `tv_forward`, `tv_backward`, and `tv_seek` (`Cannot seek a live TV stream.`). Viewpoint commands remain valid on `TVL1`.

### Read-only / UI cvars

| Cvar | Notes |
|------|-------|
| `cl_tvTime` | Current playback offset (milliseconds). |
| `cl_tvDuration` | Total recording length (`.tvd` header). |
| `cl_tvViewpoint` | Active viewpoint index. |
| `cl_tvMapName` / `cl_tvMapSerial` | Live map rotation metadata (WASM/browser loader polls these). |
| `cl_tvPendingMap` / `cl_tvAssetsReady` | On-demand pk3 fetch handshake for live map changes. |
| `cl_tvStreamClosed` / `cl_tvLiveEnded` | Fetch vs playback end markers (live edge). |

### Tunable cvar

| Cvar | Default | Range | Notes |
|------|---------|-------|-------|
| `cl_tvSkip` | `10` | `1`–`600` (integer seconds) | Step size for `tv_forward` / `tv_backward`. |

### Validation

Headless static gates (no game data): `tests/scripts/test_trinity_compatibility.sh` (wired into `scripts/smoke_test.sh`).
