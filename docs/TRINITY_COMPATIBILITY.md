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

## TrinityVision (`.tvd` / `TVL1`)

Implementation: `runtime/client/core/cl_tv.c` (client playback), server recording in the TV server subsystem. This is **match/demo playback** (seekable recordings and live follow streams), not the separate [idTech3 TV live-stream publisher](IDTECH3_TV.md) (`cl_stream_*` / RTMP).

Open a local `.tvd` with `demo <file.tvd>` (routed through `CL_TV_Open`). Connect to a live map-spanning stream with `tv_openlive <url>`. Status cvars (`cl_tvTime`, `cl_tvDuration`, `cl_tvViewpoint`, …) are **read-only** (ROM); the engine updates them each frame.

### Playback commands

| Command | Purpose |
|---------|---------|
| `tv_forward` | Skip forward by `cl_tvSkip` seconds (seekable `.tvd` only). |
| `tv_backward` | Skip backward by `cl_tvSkip` seconds (seekable `.tvd` only). |
| `tv_seek <ms>` | Seek to absolute time in milliseconds (`.tvd` only). |
| `tv_view <n>` | Jump to viewpoint index `n`. |
| `tv_view_next` / `tv_view_prev` | Cycle viewpoints (aliases: `tv_next`, `tv_prev`). |
| `tv_openlive <url>` | Start live `TVL1` follow mode. |
| `tv_resync` | Force stream resync after a stall (live). |

Live `TVL1` streams support viewpoint switching but **reject** `tv_forward`, `tv_backward`, and `tv_seek` (`Cannot seek a live TV stream`).

### Client cvars

| Cvar | Default | Notes |
|------|---------|-------|
| `cl_tvSkip` | `10` | Seconds for `tv_forward` / `tv_backward` (range 1–600, archive). |
| `cl_tvDownload` | `1` | HTTP TVD download at match end: `0` off, `1` prompt, `2` auto (`runtime/client/media/cl_download.c`). |
| `cl_tvdOffer` | *(ROM)* | Pending download offer filename when prompting. |
| `cl_tvTime` / `cl_tvDuration` | `0` | Current playback time and total duration (ms, ROM). |
| `cl_tvViewpoint` | `0` | Active viewpoint index (ROM). |
| `cl_tvMapName` / `cl_tvMapSerial` | — | Live map identity; serial bumps after in-place map changes (ROM). |
| `cl_tvPendingMap` / `cl_tvAssetsReady` | — | Live asset fetch handshake for missing map pk3s. |
| `cl_tvStreamClosed` / `cl_tvLiveEnded` | `0` | Live stream edge flags (loader vs playback). |

Static gate: `tests/scripts/test_trinity_compatibility.sh`.

### Example binds

```text
bind leftarrow  tv_backward
bind rightarrow tv_forward
bind uparrow    tv_next
bind downarrow  tv_prev
seta cl_tvSkip 10
```
