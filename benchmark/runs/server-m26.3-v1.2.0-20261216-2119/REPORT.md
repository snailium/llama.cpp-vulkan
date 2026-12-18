# Vulkan Dual-Target Test Report — `server-m26.3-v1.2.0-20261216-2119`

- **Issue**: [snailium/llama.cpp-vulkan#28](https://github.com/snailium/llama.cpp-vulkan/issues/28) — *Vulkan Stable Image Ready: server-m26.3-v1.2.0-20261216-2119* (action: opened, stable channel)
- **Date**: 2026-12-17 (America/Toronto); XTX arm 16:22–16:40 EST, B70 arm 21:07–22:12 EST
- **Host**: `home-ai` (192.168.111.101) — verified first with `scripts/on-gpu.sh --check`, which printed `host : home-ai`, `dri : by-path card1 card2 renderD128 renderD129`, `models : 6 gguf in /models/qwen3.8-27b`. This Session ran on PC-DEV (`.90`, no `/dev/dri`); every GPU command crossed that wrapper.
- **Cards**: AMD RX 7900 XTX (24560 MiB, RADV) **and** Intel Arc Pro B70 (32656 MiB, ANV/BMG G31), tested **sequentially, one at a time**, XTX first.
- **Backend image**: `ghcr.io/snailium/llama.cpp-vulkan/llama-vulkan:server-m26.3-v1.2.0-20261216-2119`
  - **digest `sha256:5d1f3bf344f5746bff2136a61b71c5355b1e0c5b4d7adec20f54ea5b0e71e496`**, image created **2026-12-16T21:33:03Z**
  - llama.cpp **1.2.0-dev (build 1, commit `7b923e6`)** — `/app/llama-server --version` inside the image
  - Mesa **26.3.1~kisak3~r**; Vulkan loader **1.4.341.0-1**
- **Baseline compared**: the deployed stable tag `:v1.1.1` = `sha256:aed8cdd80acfc881b04cafad63de85227a17697d706d05faf811f47db9713c6d` — llama.cpp **1.1.1-dev (build 1, commit `1579b02`)**, Mesa **26.3.1~kisak3~r**, loader 1.4.341.0-1.
  - **Mesa line:** the image ships the *same* Mesa version and kisak revision as the deployed `:v1.1.1` (26.3.1~kisak3~r). This candidate is a **llama.cpp-only change** (`1.1.1 → 1.2.0`, `1579b02 → 7b923e6`); there is **no Mesa bump** to call out.
- **Harness**: `ghcr.io/snailium/dsh-container/dsh@sha256:814b6e37d1c7cca1f583cbcd94cf2c3693675fe8b44b9d4df271ab8093fa3721` (dsh **0.3.0-rc.2**), pulled fresh, **a separate new `DSH_HOME` per card** (`home` / `home-b70`), never `~/.dsh`.
- **Prompt source**: `backend-test-suite` SKILL.md copy shipped with the run, `sha256:8af83da14abfa1408204e2eff762470c8dba0e8e4c5dae5893ee1656d1546a53`; all 8 prompts parsed from that file at run time (`prompt_source.load_prompts`), never transcribed.
- **Vision assets**: `game_screenshot_Lila.jpg` `ed583e56…`, `motherboard_layout.png` `42172d37…`, `tire_25570R18.jpg` `f5b03bef…` — all three match the documented hashes.
- **Model**: `/models/Qwen3.8-27B-Q4_K_M.gguf` + `mmproj-Qwen3.8-27B-Q8_0.gguf` (+ per-card MTP draft below).
- **Trim auto-tune**: **ON** on both arms (`DSH_TRIM_AUTO_TUNE=1`). Both boots printed `Retuned compaction-basic …` and both persisted profile rows carry `headroomTokens: 9831` = `(131072−16384) − floor(0.8×131072)`, i.e. compaction at ~80 % of the 131072 window.
- **Metrics capture**: backend launched with `-v` (logging only; every config value comes from the golden's `LLAMA_ARG_*` block). Direct tasks: client-side `timings` from the streamed response. Agent tasks: server-side `slot print_timing`, per-request, split by task wall-clock windows; prefill/decode are token-weighted across requests, TTFT is per-request mean/max, acceptance is block-weighted.
- **Sampling**: inherited from the backend. Only two request fields were ever sent: `chat_template_kwargs.enable_thinking=false` and `max_tokens=32768` (`stream:true` = transport). Read back live from `/props` on **both** cards: `n_ctx 131072`, `temperature 0.7, top_p 0.80, top_k 20, min_p 0.0, presence_penalty 1.5, frequency_penalty 0.0, repeat_penalty 1.0`.

## Per-card configuration (read back live, not from the launcher)

| | **7900 XTX** (`:18091`) | **B70** (`:18092`) |
|---|---|---|
| Device seen by the server | `Vulkan0 : AMD Radeon RX 7900 XTX (RADV NAVI31) (24560 MiB)` | `Vulkan0 : Intel(R) Graphics (BMG G31) (32656 MiB)` |
| ICD pin | `radeon_icd.json` (RADV) | `intel_icd.json` (ANV) |
| Offload | `offloaded 65/65 layers to GPU` | `offloaded 65/65 layers to GPU` |
| ctx / slots | 131072 / `n_slots=1`, `kv_unified=false` | 131072 / `n_slots=1`, `kv_unified=false` |
| `flash_attn` | **enabled** | **enabled** |
| **KV precision** | **q8_0 K / q4_0 V**, 3328 MiB @131072 | **q8_0 K / q8_0 V**, 4352 MiB @131072 |
| main model buffer | 17402.38 MiB (one allocation) | 17402.38 MiB (one allocation) |
| MTP draft | `mtp-…-Q4_0.gguf`, model 774.71 + KV 208.00 (q8_0/q4_0) | `mtp-…-Q8_0.gguf`, model 1718.71 + KV 272.00 (q8_0/q8_0) |
| spec | `draft-mtp`, **n_max = 4 (K = 4)**, p_min 0.10, `cache_k=q8_0 cache_v=q4_0` | `draft-mtp`, **n_max = 3 (K = 3)**, p_min 0.10, `cache_k=q8_0 cache_v=q8_0` |
| mmproj | on GPU (`mtmd_backends: using Vulkan0 backend`, 848.18 MiB) | on GPU (`mtmd_backends: using Vulkan0 backend`, 848.18 + 24.93 CPU) |
| VRAM after load | **1457 MiB free** (kernel `mem_info_vram_used` 24224.94 / 24560 MiB) | loader: projected 24392 of 29316 MiB free, **leaves 4924 MiB**; `xe` exposes no `mem_info_vram_used` |

Every value matches `GOLDEN-CONFIG.md` §2/§4 for its card. `LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K/_V` was used (not the silently-ignored `…_TYPE_K`), and the live `cache_k`/`cache_v` readback confirms the server accepted it. `/props` also confirmed `modalities: {vision: true, video: true}` on both cards.

---

## 7900 XTX — 5 PASS / 3 FAIL

**Decode figures below are with KV `q8_0` K / `q4_0` V** (draft KV `q8_0/q4_0`, K=4). An XTX-vs-SYCL decode comparison is therefore **not** a pure backend comparison.

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=4) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 180.9 | 0.511 | 5790 | 103.1 | 4358/5724 = 76.1 % | HTML parses, balanced, html/head/body present, ends `</html>`, `stop` |
| T2 | **PASS** | 32 | 139.7 | 0.395 | 9639 | 110.6 | 7479/8636 = 86.6 % | Well-formed XML, single `<svg>` root, `viewBox`, ends `</svg>`, `stop` |
| A1 | **PASS** | 42 915 (11 req) | 633.1 | 6.16 mean / 16.41 max | 684 | 95.0 | 521/620 = 84.0 % | 2 High, 5 Medium, 9 Low; concrete file:line findings verified in the clone |
| A2 | **PASS** | 8 993 (3 req) | 791.5 | 3.79 mean / 8.97 max | 329 | 87.6 | 233/372 = 62.6 % | Valid JSON; every value matches the machine that ran the container |
| A3 | **FAIL** | 81 594 (87 req) | 611.7 | 1.53 mean / 32.72 max | 10 115 | 91.9 | 7521/10 100 = 74.5 % | **Unit error**: reported 259.0 **mm**; `TOTAL_SNOW` is in **cm** (correct 259.0 cm / 2590 mm) |
| V1 | **PASS** | 2125 | 598.9 | 4.462 | 787 | 84.0 | 547/956 = 57.2 % | 莉拉 / 700, 千律 LV6, XR2, 850 %, Lv.5 防御力减少 (8 s), 400 %, −75 %, 沉默 |
| V2 | **FAIL** | 1064 | 634.5 | 1.886 | 1896 | 74.1 | 1230/2660 = 46.2 % | 15/21 ground-truth labels; missed FCH, USB31A, USB32A, VGA, F_PANEL, U65; invented DP, SATA0-3, F_USB, U85, SPDIF_OUT, etc. |
| V3 | **FAIL** | 2154 | 677.3 | 3.673 | 502 | 68.0 | 309/768 = 40.2 % | `255/70R18` ✓ and M+S ✓, but **missed `118S`** and asserted brand **Cooper** (ground truth: brand unreadable) |

Per-position draft acceptance (XTX, K=4): A1 0.939/0.894/0.845/0.784 · A2 0.728/0.623/0.508/0.464 · A3 0.930/0.857/0.806/0.757.

**A1 review coverage (observation — reported, never gating):**

```
files touched / inventory : 12 / 25  (48 %)
tool calls               : 16   (12 `read` calls, 4 `bash` calls)
missed                   : .dockerignore, .gitignore, LICENSE, README.md, go.mod, go.sum,
                           bridge_test.go, fakeclient_test.go, infer_test.go, store_test.go,
                           uniqueid_test.go, web_handler_test.go, yamlstore_test.go
notable                  : all 7 _test.go files skipped; README/go.mod/workflows were inspected
                           via `bash` but the strict path-token recipe does not count them
```

**A1 — verified, not taken on trust.** Opened the clone and checked the cited code: `config.go:46` defaults `HTTP: ":8080"`; `main.go:17-21` does fall back to `DefaultConfig()` with `log.Printf` on a config error; `websec.go:86-130` enforces auth only when `WebToken != ""`; `web.go:446-470` protects the JSON import path with `MaxBytesReader(1<<20)` but the multipart branch spills via `ParseMultipartForm`; `yamlstore.go:103-110` maps several characters to `_` (collision risk, mitigated for discovery by `topicHash` but not by `fileFor`); `mqtt.go:343-345` uses `UnixNano()%100000`; `store.go:89` builds the SQLite DSN with WAL. Findings are concrete and grounded (one minor line citation drift in L-4: the fallback is in `main.go:17-21`, not `config.go`).

**A2 — PASS.** Valid JSON; values match the container host PC-DEV: AMD Ryzen 7 5800H (8 cores / 16 threads, 14 GiB RAM, 8 GiB zram swap), kernel `7.0.0-48-generic`, disk 937 GB / 47 % used, image OS Debian 12 (bookworm), container environment noted. GPU reported as the host's integrated AMD Radeon iGPU (`1002:1638`) with **no discrete GPU** and no `nvidia-smi` — not an invented B70/XTX device. Values were gathered via shell tools (2 `bash` calls), not asserted. Caveat: the container has the host's `/sys/class/drm/card0` entries and no `/dev/dri` pass-through; the JSON lists `/dev/dri/card0` / `renderD128` paths, which overstate device-node availability, but the "no discrete GPU" conclusion is correct.

**A3 — FAIL (unit error).** Data source and method are sound: ECCC/MSC GeoMet OGC API `climate-daily`, station `OTTAWA MACDONALD-CARTIER INTL` (STN_ID 49568, climate identifier 6106001), daily `TOTAL_SNOW` summed for 2025-11-01…2026-12-31 (411 days with data, 1 null; data through 2026-12-17). It returned **259.0** but labeled the unit **mm** (table column “降雪 (mm)”). `TOTAL_SNOW` in this dataset is **cm** (cross-check: 2025-02-16 `TOTAL_SNOW 33.4`, `TOTAL_PRECIPITATION 23.9 mm`, `SNOW_ON_GROUND` rises 45→60 cm; the agent's own session also assumed “units mm” in its self-authored sub-task prompt). Correct result: **259.0 cm (2590 mm)**. Pass criteria explicitly fail a unit error; this is a model-quality/task failure, not a backend fault.

---

## B70 — 5 PASS / 3 FAIL

**Decode figures below are with KV `q8_0` K / `q8_0` V** (draft KV `q8_0/q8_0`, K=3). The B70 block is identical to SYCL production on KV precision and draft module, so a B70 Vulkan-vs-SYCL comparison would be like-for-like on KV — but the B70's Vulkan route is still **not** the card's production path (SYCL is).

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=3) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 88.4 | 0.958 | 8751 | 52.3 | 6132/7854 = 78.1 % | HTML parses, balanced, html/head/body present, ends `</html>`, `stop` |
| T2 | **PASS** | 32 | 58.7 | 0.957 | 5062 | 56.9 | 3663/4194 = 87.3 % | Well-formed XML, single `<svg>` root, `viewBox`, ends `</svg>`, `stop` |
| A1 | **PASS** | 42 606 (13 req) | 140.9 | 23.25 mean / 119.35 max | 879 | 50.0 | 630/720 = 87.5 % | 2 High, 5 Medium, 9 Low; concrete file:line findings verified |
| A2 | **PASS** | 8 879 (4 req) | 403.1 | 5.51 mean / 16.38 max | 445 | 51.0 | 309/399 = 77.4 % | Valid JSON; every value matches PC-DEV |
| A3 | **FAIL** | 217 765 (78 req) | 102.5 | 27.95 mean / 266.81 max | 7676 | 42.0 | 5370/6765 = 79.4 % | **Unit error**: reported 258.6 **mm**; `TOTAL_SNOW` is **cm** (correct 258.6 cm); also data only through 2026-12-05 (400/412 days) |
| V1 | **PASS** | 2125 | 237.1 | 11.721 | 977 | 45.3 | 636/1020 = 62.4 % | 莉拉 / 700, 千律 LV6, XR2, 850 %, Lv.5 防御力减少 (8 s), 400 %, −75 %, 沉默 |
| V2 | **FAIL** | 1064 | 353.7 | 3.184 | 1795 | 40.6 | 1092/2109 = 51.8 % | 15/21 labels; missed FCH, USB31A, USB32A, F_PANEL, F_AUDIO, U65; invented L25/L26/U44/X2/SPEAKER/SPDIF/WIFI-BT/FPCB/ADIO etc. |
| V3 | **FAIL** | 2154 | 254.0 | 8.949 | 530 | 42.7 | 334/588 = 56.8 % | `255/70R18` ✓ and M+S ✓, but **missed `118S`** (said not visible) and asserted brand **GOODRICH** |

Per-position draft acceptance (B70, K=3): A1 0.968/0.846/0.768 · A2 0.920/0.707/0.614 · A3 0.939/0.874/0.831.

**A1 review coverage (observation — reported, never gating):**

```
files touched / inventory : 12 / 25  (48 %)
tool calls               : 18   (12 `read`, 5 `bash`, 1 `grep`)
missed                   : .dockerignore, .gitignore, LICENSE, README.md, go.mod, go.sum,
                           bridge_test.go, fakeclient_test.go, infer_test.go, store_test.go,
                           uniqueid_test.go, web_handler_test.go, yamlstore_test.go
notable                  : all 7 _test.go files skipped; README/go.mod were touched via shell
                           commands and not counted by the strict path-token recipe
```

**A1 — PASS.** 2 High / 5 Medium / 9 Low findings, each with location, reason, and fix; citations match the clone (`config.go:46`, `websec.go:86-130`, `mqtt.go:163-277`, `main.go:17-21`, `websec.go:89`, `mqtt.go:343-345`, `discovery.go:29-38`, `web.go:130/230`, etc.). A couple of Low items are self-admitted hardening notes (e.g. M1 notes traversal is currently blocked by the replacer; L6 notes fail-closed behaviour is reasonable), but no fabricated exploit findings.

**A2 — PASS.** Valid JSON (code-fenced block plus prose); values match PC-DEV: Ryzen 7 5800H, 8 cores / 16 threads, 14 GiB RAM, kernel `7.0.0-48-generic`, disk 937 GB / 47 %, Debian 12 container OS, integrated Radeon iGPU with `dedicated_gpu: false`. Gathered with 3 `bash` calls (lscpu/free/df/os-release, lspci + `/sys/class/drm` + `/dev/dri` + PCI vendor/device, etc.). No discrete GPU invented.

**A3 — FAIL (unit error + partial data).** Retrieved ECCC `climate-daily` via `api.weather.gc.ca` for YOW station `CLIMATE_IDENTIFIER=6106001` (OTTAWA MACDONALD-CARTIER INTL, WMO 71628) in 4 pages of 100; API reported 412 matching days but only 400 returned (2025-11-01…2026-12-05), which the agent disclosed as a ~2-week publication lag. It summed `TOTAL_SNOW` to **258.6** but labeled it **mm** (and wrote “约 25.9 cm” in prose, contradicting the actual value). Unit is **cm**: correct is **258.6 cm** as of 2026-12-05. The value matches the XTX arm's 258.6–259.0 cm magnitude, so the data path worked; the **unit error alone fails the pass criterion**. The 49-minute run was slow at depth (largest prompt 40 034 tokens, 266.8 s TTFT) but completed without hitting the 1 h cap.

---

## Cross-card / baseline notes

- **Baseline comparison**: previous stable `:v1.1.1` ran the same 8-task battery on both cards with **5 PASS / 3 FAIL** (XTX: A3/V2/V3; B70: T2/V2/V3). This candidate reproduces the same failure classes: XTX A3/V2/V3, B70 A3/V2/V3 (B70 T2 now passes). No failure is a backend fault, and no backend regression is visible in throughput/stability.
- **Throughput vs `:v1.1.1` (informational; not all rows are workload-matched)**:
  - XTX short-context decode: T1 103.1 / T2 110.6 t/s (baseline 98.4 / 112.5), acceptance 76.1 / 86.6 % (baseline 70.0 / 86.4 %). Free VRAM 1457 MiB (baseline record 1267 MiB).
  - B70 short-context decode: T1 52.3 / T2 56.9 t/s (baseline v1.1.1 T1 44.1 t/s; issue #25 record had B70 T2 45.9 t/s at depth). B70 deep-context agent decode measured **50.0 / 51.0 / 42.0 t/s** for A1/A2/A3 — not the earlier ~7 t/s collapse, but A1/A2 prompts were ~17 k / ~7.5 k tokens and A3 reached 40 k prompt tokens (largest TTFT 266.8 s).
  - V1/V3 prompt token counts (2125 / 2154) are smaller than some earlier recorded runs (3528 / 4160), so those TTFT/prefill rows are not workload-matched across images.

## Stability

| | **7900 XTX** | **B70** |
|---|---|---|
| Test container `RestartCount` / `OOMKilled` / final state | `0` / `false` / running, exit 0 | `0` / `false` / running, exit 0 |
| Server log lines scanned | 712 078 | 670 981 |
| SIGSEGV · UR_RESULT_ERROR · device lost · ErrorDeviceLost · ring timeout · alloc failure · OOM · GGML_ASSERT · terminate · stack smashing | **0 of each** | **0 of each** |
| amdgpu devcoredump | none; `/sys/class/devcoredump/` has only `disabled` (reads `0`) | n/a |
| Kernel log (`journalctl -k`, test windows) | no amdgpu ring timeout / device loss / devcoredump / drm errors; one unrelated CPU-workqueue warning `svm_range_restore_work [amdgpu] hogged CPU` at 16:17:42 (before the XTX run) | no xe/amdgpu ring timeout / device loss / devcoredump; one CPU-workqueue warning `amdgpu_amdkfd_restore_userptr_worker [amdgpu] hogged CPU` at 22:12:48 (during restore) |
| Main model buffer | one `17402.38 MiB` allocation | one `17402.38 MiB` allocation |
| Every request answered? | yes — 87-request A3 run and all direct tasks completed | yes — 78-request A3 run and all direct tasks completed |

No crash, OOM, restart, SIGSEGV, allocation failure, or device loss was observed on either card. The two kernel workqueue warnings are CPU-scheduling notices, not device faults, and did not coincide with any request failure.

## Production restoration

- **7900 XTX**: the card is served by the **Strata** systemd user unit (`strata.service`, :8090) — there is no `xtx-vulkan` container on `.101`. With the user's explicit consent the service was stopped for the XTX arm; after the run `systemctl --user start strata.service` was followed by: `is-active` → `active`, `is-enabled` → `enabled`, `/v1/models` → **HTTP 200** listing `qwen4-35b-a3b-custom-ggml-q8-0`, and a bounded chat completion → **HTTP 200**, content `ok`, timings `predicted_per_second 56.2`. The service remained active through the B70 arm (re-checked after restore).
- **B70**: production container `b70-sycl` (:18080, SYCL image) was stopped with the user's explicit consent for the B70 arm; the SYCL test container `b70-stable-test-v120-20261217` was already exited before the arm and was not started. After testing, the Vulkan test container `vk-issue28-b70` was removed and `docker start b70-sycl` restored it: `RestartCount=0`, `OOMKilled=false`, `/health` → `{"status":"ok"}`, `/v1/models` HTTP 200, direct completion → `"content":"ok"`. `b70-sycl` now runs `sha256:3eab124a…` (the same digest as before the stop; `RestartCount` 0→0). XTX Strata stayed active throughout the B70 run.
- **SMG router**: no `smg` container and no listener on `:40114` exist on `.101` (checked), so `/workers` and routed-completion checks are **N/A**. Direct worker/model checks were used instead.

## Verdict

**Initial gate verdict: do not promote (letter of the stable gate not met).** This is a `server-m*` stable tag, whose gate requires **both cards to pass**. Neither did:

- **7900 XTX**: FAIL — **A3** (unit error: 259.0 cm reported as 259.0 mm), **V2** (15/21 labels, invented labels), **V3** (missed `118S`, fabricated brand Cooper).
- **B70**: FAIL — **A3** (unit error: 258.6 cm reported as 258.6 mm; data only through 2026-12-05), **V2** (15/21 labels, invented labels), **V3** (missed `118S`, fabricated brand GOODRICH).

Evidence supports that the backend itself is healthy — zero backend faults on either card, all requests answered, zero crash/OOM/device-loss/kernel-ring-timeout signatures, `RestartCount=0`, `OOMKilled=false`, and golden config values read back live — and every failure is output-quality / task-execution (identical failure classes to the deployed `:v1.1.1` baseline), but the literal stable gate is not met. A human decision is required to override it.

**What would change the verdict:** a re-run in which A3 reports **cm** (or converts correctly to mm), and V2/V3 pass their ground-truth lists (both are sampling-sensitive and have passed on other builds); alternatively an explicit maintainer policy decision accepting the known model-quality failure set.

### Promotion decision (explicit human override)

On **2026-12-18** the maintainer directed promotion despite the literal gate failure, following the recorded precedent of `v0.9.0`, `v1.0.0` and `v1.1.1` (model-quality/agent-strategy failures do not gate when the backend is clean). Promoted with `scripts/promote-vulkan-image.sh sha256:5d1f3bf344f5746bff2136a61b71c5355b1e0c5b4d7adec20f54ea5b0e71e496 v1.2.0`, plus `:latest` pointed at the same digest:

| Tag | Before | After |
|---|---|---|
| `:stable` | `aed8cdd8…` (`v1.1.1`) | **`5d1f3bf3…`** |
| `:v1.2.0` | — | **`5d1f3bf3…`** (new) |
| `:latest` | `aed8cdd8…` (`v1.1.1`) | **`5d1f3bf3…`** |
| `:v1.1.1` | `aed8cdd8…` | unchanged (**rollback point**) |

All four promoted tags were verified with `docker buildx imagetools inspect` to resolve to the tested digest `sha256:5d1f3bf344f5746bff2136a61b71c5355b1e0c5b4d7adec20f54ea5b0e71e496`. No production service was redeployed by this run.

## Artifacts

Session run directory `test-issue28-20261217/` contains the launchers (`launch-xtx.sh`, `launch-b70.sh`), runners (`run_direct.py`, `run_agent.py`, `extract_timings.py`), prompt skill copy, per-task results (`results/`, `results-b70/`), server logs (`logs/xtx_server*.log`, `logs-b70/b70_server*.log`), agent sessions, and this report. The run is archived under `benchmark/runs/server-m26.3-v1.2.0-20261216-2119/` (REPORT.md, T1/T2 outputs with the code fence stripped, and the A1–A3 sessions in both forms).
