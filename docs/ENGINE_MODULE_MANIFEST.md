# Engine module manifest

Authoritative inventory for the **2026 build profile diet**. Every optional source must appear here with its CMake gate, tier, and validation script.

**Build profiles** (`IDTECH3_PROFILE`, default `game`):

| Profile | Purpose |
|---------|---------|
| `core` | Q3/OA compat + Vulkan forward; no open world / research / generative |
| `game` | SP conversion default — open world, nav, FreeUSD |
| `full` | Kitchen-sink parity with pre-2026 `./scripts/compile_engine.sh vulkan` |
| `research` | `full` + explicit research tooling emphasis (same gates as `full`) |

Profile bundles: [`cmake/IdTech3Profile.cmake`](../cmake/IdTech3Profile.cmake), [`cmake/profiles/`](../cmake/profiles/).

---

## Tier legend

| Tier | Meaning |
|------|---------|
| **core** | Always linked in every profile |
| **module** | World/gameplay stack; gated by feature flags |
| **extension** | Research, generative ML, neural renderer pack |

---

## Qcommon — engine core

CMake: [`cmake/EngineQcommonSources.cmake`](../cmake/EngineQcommonSources.cmake) -> `idtech3_init_qcommon_sources()` (replaces `AUX_SOURCE_DIRECTORY` on the old flat qcommon tree).

Gated files stripped from glob and re-appended via extension macros / CMakeLists (`vm_*`, `net_dtls`, `net_sdr`, open-world `.cpp`/`.c`).

---

## Botlib — AI / AAS

CMake: [`cmake/modules/BotlibSources.cmake`](../cmake/modules/BotlibSources.cmake) -> `idtech3_init_botlib_sources()`.

| Path | Tier | Gate |
|------|------|------|
| `modules/botlib/*.c` | core | always (dedicated server + `bot_enable`) |

Test: `test_botlib_bounded_strings.sh`.

---

## Audio — MP3 codec

CMake: [`cmake/modules/AudioMp3Sources.cmake`](../cmake/modules/AudioMp3Sources.cmake) -> `idtech3_append_mp3_client_sources()` when **`USE_MP3`**.

| Path | Tier | Gate |
|------|------|------|
| `modules/audio/mp3/*.c` | core | `USE_MP3` |

---

## Server — runtime core

CMake: [`cmake/server/ServerSources.cmake`](../cmake/server/ServerSources.cmake) + [`ServerExtensionSources.cmake`](../cmake/server/ServerExtensionSources.cmake).

| Path | Tier | Gate |
|------|------|------|
| `runtime/server/{core,client,gameplay,net,services,world}/*.c` | core | explicit domain manifest |
| `runtime/server/world/sv_openworld.c` | module | `USE_OPEN_WORLD` |

---

## Qcommon — research extensions

Gate: **`USE_RESEARCH_EXTENSIONS`** (OFF in `core`/`game`, ON in `full`/`research`).

CMake: [`cmake/IdTech3QcommonExtensions.cmake`](../cmake/IdTech3QcommonExtensions.cmake) -> `idtech3_append_research_qcommon_sources()`.

| Path | Tier | Runtime cvar / notes | Test |
|------|------|----------------------|------|
| `extensions/research/vuda/` | extension | `r_vuda`, `cl_vuda` | `tests/scripts/test_vuda.sh` |
| `extensions/research/vksplat/` | extension | `r_vksplat` | `tests/scripts/test_vksplat.sh` |
| `extensions/research/curast/` | extension | `r_curast` | `tests/scripts/test_curast.sh` |
| `extensions/research/infernux/` | extension | Infernux batch | `tests/scripts/test_python.sh` |
| `extensions/research/mimir/` | extension | `r_mimir` | `tests/scripts/test_mimir.sh` |
| `extensions/research/iris/` | extension | `r_iris` | `tests/scripts/test_iris.sh` |
| `extensions/research/radiusfps/` | extension | `cl_radiusfps_*` | `tests/scripts/test_radiusfps.sh` |
| `extensions/research/gccfer/` | extension | `cl_gccfer_*` | `tests/scripts/test_gccfer.sh` |
| `extensions/research/dax/` | extension | `cl_dax_*` | `tests/scripts/test_dax.sh` |
| `extensions/research/x3dpra/` | extension | `cl_x3dpra_*` | `tests/scripts/test_x3dpra.sh` |
| `extensions/research/howdark/` | extension | `cl_howdark_enable` — Filip & Vávra black materials | `tests/scripts/test_howdark.sh` |
| `extensions/research/nebrdf/` | extension | `cl_nebrdf_enable` — Shen et al. neural-enhanced BRDF | `tests/scripts/test_nebrdf.sh` |
| `extensions/research/rtfem/` | extension | `cl_rtfem_enable` — Parker & O’Brien SCA 2009 FEM scaffold | `tests/scripts/test_rtfem.sh` |
| `extensions/research/vgs/` | extension | `cl_vgs_enable` — McGraw MIG 2024 Gram-Schmidt voxel scaffold | `tests/scripts/test_vgs.sh` |
| `extensions/research/cem/` | extension | `cl_cem_enable` — Xie et al. arXiv:2508.04076 Crack Element Method | `tests/scripts/test_cem.sh` |

Optional CUDA: `USE_RADIUSFPS_CUDA`, `USE_VUDA`, `USE_MIMIR_CUDA` (platform + profile dependent).

---

## Qcommon — open world module

Gate: **`USE_OPEN_WORLD`** (OFF in `core`, ON in `game`/`full`/`research`).

CMake: `idtech3_append_open_world_qcommon_sources()`.

| Path | Tier | Runtime cvar / notes | Test |
|------|------|----------------------|------|
| `modules/world/world_district.cpp` | module | `r_district` | `tests/scripts/test_districts.sh` |
| `modules/world/world_open.cpp` | module | `r_openWorld` | `tests/scripts/test_openworld.sh` |
| `modules/world/world_residency.cpp` | module | residency hooks | `tests/scripts/test_openworld_residency.sh` |
| `modules/world/world_zone.cpp` | module | zone residency masks | `tests/scripts/test_openworld_residency.sh` |
| `modules/world/sector_graph.cpp` | module | sector graph | `tests/scripts/test_graph_compute.sh` |
| `modules/world/fog_biology.cpp` | module | `r_fogBiology` | `tests/scripts/test_fog_biology.sh` |
| `modules/world/genetic_gan.cpp` | module | genome slots | `tests/scripts/test_genetic_gan.sh` |
| `modules/world/world_proc.cpp` | module | `r_proc` | `tests/scripts/test_proc.sh` |
| `engine/core/cluster_graph.cpp` | core | always linked (BSP cluster graph; cm_load) |
| `engine/core/cm_stream_merge.c` | core | always linked (cm_stream collision overlay) |
| `engine/core/com_openworld_smoke.c` | core | smoke harness TU |

---

## Client — domain layout (2026)

CMake: [`cmake/client/ClientSources.cmake`](../cmake/client/ClientSources.cmake) (explicit manifest; no `AUX_SOURCE_DIRECTORY` on the old flat client tree).

| Folder | Tier | Notes |
|--------|------|-------|
| `runtime/client/core/` | core | `cl_main`, `CL_Frame`, connect, gameframe, `cl_tv.c` (TVD/TVL) |
| `runtime/client/world/` | module | `USE_OPEN_WORLD` via extension cmake |
| `runtime/client/media/` | core | demo, download, cinematics |
| `runtime/client/platform/` | core | curl, steam, voip, OpenHMD (optional codec strips) |
| `runtime/client/shell/` | core | console, UI, sprites shell |

Tests: `test_client_modular.sh`, `test_client_domains.sh`.

---

## Client — generative extensions

Gate: **`USE_FLUX`**, **`USE_TRELLIS`**, **`USE_GENETIC_GAN`** (from profile).

CMake: [`cmake/client/ClientExtensionSources.cmake`](../cmake/client/ClientExtensionSources.cmake).

| Path | Tier | Gate | Test |
|------|------|------|------|
| `extensions/generative/cl_flux.c` | extension | `USE_FLUX` | FLUX docs / manual |
| `extensions/generative/cl_trellis.c` | extension | `USE_TRELLIS` | `tests/scripts/test_trellis` (if present) |
| `extensions/generative/cl_genetic_gan.c` | extension | `USE_GENETIC_GAN` | `tests/scripts/test_genetic_gan.sh` |
| `extensions/generative/cl_ml_worker.c` | extension | `USE_GENETIC_GAN` | same |
| `extensions/generative/cl_generative.c` | extension | any generative flag | wiring grep in tests |
| `runtime/client/world/cl_district.cpp` | module | `USE_OPEN_WORLD` | `test_districts.sh` |
| `runtime/client/world/cl_openworld.cpp` | module | `USE_OPEN_WORLD` | `test_openworld*.sh` |
| `runtime/client/world/cl_proc.cpp` | module | `USE_OPEN_WORLD` | `test_proc.sh` |
| `src/extensions/emulator/emulator_*.c` | extension | `USE_IDTECH3_EMULATOR` | `test_idtech3_emulator.sh`, `unit_emulator_contract` |
| `renderers/vulkan/extensions/scaffold/vk_emulator_screen.c` | extension | always linked; active when `r_emulatorScreen 1` + `USE_IDTECH3_EMULATOR` build | same |

Headers: `extensions/generative/*.h`, `runtime/client/cl_flux.h`, `runtime/client/cl_trellis.h`, `extensions/emulator/emulator_types.h`.

---

## Vulkan renderer

Gate: **`USE_EXPERIMENTAL_RENDERERS`** (neural/splats/rtx-experimental/scaffold OFF in `game`/`core`).

CMake: [`cmake/renderers/VulkanExtensionSources.cmake`](../cmake/renderers/VulkanExtensionSources.cmake), [`cmake/renderers/VulkanCoreSources.cmake`](../cmake/renderers/VulkanCoreSources.cmake).

| Folder / manifest | Tier | Gate |
|-------------------|------|------|
| `extensions/neural/` — `VK_NEURAL_EXTENSION_SRCS` | extension | `USE_EXPERIMENTAL_RENDERERS` |
| `extensions/splats/` — `VK_SPLATS_EXTENSION_SRCS` | extension | `USE_EXPERIMENTAL_RENDERERS` |
| `extensions/rtx/` — `VK_RTX_CORE_SRCS` (`vk_rtx*`) | core+RTX | always linked; stubs when `USE_VULKAN_RTX` OFF |
| `extensions/rtx/` — `VK_RTX_EXPERIMENTAL_SRCS` | extension | `USE_EXPERIMENTAL_RENDERERS` |
| `extensions/scaffold/` — `VK_SCAFFOLD_EXTENSION_SRCS` | extension | `USE_EXPERIMENTAL_RENDERERS` |
| `renderers/vulkan/*.c` (root) | core | [`VulkanCoreSources.cmake`](../cmake/renderers/VulkanCoreSources.cmake) - `idtech3_init_vulkan_core_sources()` |
| `vk_experimental_renderer_stubs.c` | core | used when experimental OFF |

Test: `test_vulkan_extensions_layout.sh`.

---

## Client — game AI middleware

Gate: **`USE_GAME_AI_MIDDLEWARE`** (OFF in `core`, ON in `game`/`full`).

CMake: [`cmake/modules/ClientGameAiSources.cmake`](../cmake/modules/ClientGameAiSources.cmake).

| Path | Tier | Gate |
|------|------|------|
| `runtime/game/middleware/g_director.c` ... `g_bt.c` (middleware TUs) | module | `USE_GAME_AI_MIDDLEWARE` |
| `runtime/game/systems/g_engine_systems.c` | core | always (telemetry/replay/save/quest) |
| `runtime/game/middleware/game_middleware_stubs.c` | core | when middleware OFF |

Test: `test_game_ai_middleware.sh`.

---

## Always-on core (do not gate without manifest update)

- `engine/core/*` (except gated net/world/research above)
- `runtime/client/*` except extension strips in ClientExtensionSources
- `runtime/server/*`, `runtime/game/*` except AI middleware strip list, `modules/audio/*`, `engine/platform/*`
- `renderers/common/*`, `renderers/vulkan/*` minus extension manifests

---

## ÜberTools clean-room (Babble / TIKI)

Gate: **`USE_UBERTOOLS_COMPAT`** (+ **`USE_BABBLE`**, **`USE_TIKI`**). OFF in `core`; ON in `game`/`full`/`research`.

| Path | Tier | Runtime | Test |
|------|------|---------|------|
| `modules/dialogue/babble_*.c` | module | `g_babble`, `cl_subtitles` | `unit_babble_parse`, `test_ubertools_clean_room` |
| `renderers/common/tr_model_tiki.c` | module | `com_tiki` | `unit_tiki_parse` |
| `renderers/vulkan/tr_model_tiki_register.c` | module | `.tik` via `RE_RegisterModel` | — |
| `runtime/client/shell/cl_subtitles.c` | module | `cl_subtitles` | — |
| `runtime/client/shell/cl_uber_effects.c` | module | `cl_uberEffects` | — |
| `renderers/vulkan/vk_authored_flares.c` | module | `r_authoredFlares` | — |

Docs: [UBERTOOLS_CLEAN_ROOM.md](UBERTOOLS_CLEAN_ROOM.md), [BABBLE.md](BABBLE.md), [TIKI.md](TIKI.md). **No Miles.**

---

## Governance

- New unconditional `list(APPEND QCOMMON_SRCS` / `CLIENT_SRCS` in root `CMakeLists.txt` is **forbidden** - use cmake module macros; CI: `scripts/ci/audit_unconditional_sources.sh`.
- Physical moves require manifest/docs/tests updates. Do not add new `src/*` forwarding shims; if a temporary bridge is still needed, track it in [`docs/core/SHIM_REMOVAL_CHECKLIST.md`](core/SHIM_REMOVAL_CHECKLIST.md).
- PR checklist: manifest updated when sources move or gates change.

---

## Deferred (Phase 5+)

- Top-level `engine/`, `runtime/`, `modules/`, `extensions/`, `renderers/`, `third_party/` physical roots - done; see [REPOSITORY_LAYOUT_2026.md](core/REPOSITORY_LAYOUT_2026.md)
- `third_party/` rename - done
- ~~`USE_GAME_AI_MIDDLEWARE`~~ - wired; `g_engine_systems.c` always on; `game_middleware_stubs.c` in `runtime/game/middleware`
- MSVC project codegen from CMake
