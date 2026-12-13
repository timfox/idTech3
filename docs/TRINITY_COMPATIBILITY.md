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

## TrinityVision (`.tvd` / `TVL1`) vs RTMP streaming

| System | Doc | Role |
|--------|-----|------|
| **TrinityVision** — seekable `TVD1` demos + `TVL1` live byte streams | this page | In-engine spectator playback (`runtime/client/core/cl_tv.c`, server `sv_tv*.c`) |
| **idTech3 TV** — Owncast/RTMP publish | [IDTECH3_TV.md](IDTECH3_TV.md) | External streaming service; `stream_start` captures frames to FFmpeg |

Trinity-style **bind-friendly** aliases (`tv_next` / `tv_prev`) sit beside the native `tv_view_*` commands registered when TV playback starts.

## Playback commands (client)

Registered while a TV demo or live stream is active (see `CL_TV_Open` / `CL_TV_OpenLive` in `cl_tv.c`):

| Command | VOD (`.tvd`) | Live (`TVL1`) | Notes |
|---------|--------------|---------------|-------|
| `tv_view <n>` | yes | yes | Follow client `n` (non-spectator) |
| `tv_view_next` / `tv_view_prev` | yes | yes | Cycle active players |
| `tv_next` / `tv_prev` | yes | yes | Trinity aliases for view next/prev |
| `tv_forward` / `tv_backward` | yes | **no** | Skip by `cl_tvSkip` seconds (see below) |
| `tv_seek <seconds>` | yes | **no** | Absolute seek from recording start |
| `tv_openlive` | — | WASM only | JS loader entry after feeding the ring buffer |
| `tv_resync` | — | WASM only | Re-arm backlog catch-up on tab foreground |

## Cvars (read-only unless noted)

| Cvar | Default | Notes |
|------|---------|-------|
| `cl_tvSkip` | `10` | Archive; range **1–600** seconds per `tv_forward` / `tv_backward` step |
| `cl_tvViewpoint` | `0` | ROM; current follow target |
| `cl_tvTime` / `cl_tvDuration` | `0` | ROM; playback position and trailer duration (VOD) |
| `cl_tvMapName` / `cl_tvMapSerial` | — | ROM; live map-change bracketing for the web UI |
| `cl_tvStreamClosed` / `cl_tvLiveEnded` | `0` | Fetch-edge vs playback-edge live stream state |

## Suggested bindings

```text
bind leftarrow  tv_backward
bind rightarrow tv_forward
bind uparrow    tv_next
bind downarrow  tv_prev
seta cl_tvSkip 10
```

Skip commands apply only to seekable `.tvd` files. Live `TVL1` streams support viewpoint switching (`tv_view*`, `tv_next`/`tv_prev`) but reject `tv_forward`, `tv_backward`, and `tv_seek`.
