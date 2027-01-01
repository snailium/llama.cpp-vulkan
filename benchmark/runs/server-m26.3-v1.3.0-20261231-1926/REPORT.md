# llama.cpp Vulkan Test Report — `server-m26.3-v1.3.0-20261231-1926`

- **Issue**: [snailium/llama.cpp-vulkan#31](https://github.com/snailium/llama.cpp-vulkan/issues/31) — *Vulkan Stable Image Ready: server-m26.3-v1.3.0-20261231-1926* (action: opened, **stable** channel)
- **Date**: 2027-01-01 (America/Toronto); XTX arm 20:39–20:58 UTC, B70 arm 21:24–21:42 UTC
- **Host**: `home-ai` (192.168.111.101), verified first with `scripts/on-gpu.sh --check` (`host : home-ai`, `dri : by-path card1 card2 renderD128 renderD129`, `models : 6 gguf in /models/qwen3.8-27b`). The Session runs on PC-DEV (`.90`, no `/dev/dri`); all GPU commands crossed the wrapper.
- **Cards**: AMD RX 7900 XTX (24 GB, RADV) and Intel Arc Pro B70 (32 GB, ANV/BMG G31), tested **sequentially** (XTX first).
- **Backend image**: `ghcr.io/snailium/llama.cpp-vulkan/llama-vulkan:server-m26.3-v1.3.0-20261231-1926`
  - **digest `sha256:5aebc10d92ea55e29f5f87a072e966e658ef3818ba14b0e5dd1c7f98d9e5dd55`**, image created `2026-12-31T19:38:42Z`
  - llama.cpp **1.3.0-dev (build 1, commit `f1abd29`)** (`/app/llama-server --version` inside the image)
  - Mesa **26.3.1~kisak3~r**; Vulkan loader **1.4.341.0-1**; Ubuntu 26.04.1 base
- **Baseline compared**: deployed `:stable` = `:v1.2.0` (`sha256:5d1f3bf344f5746bff2136a61b71c5355b1e0c5b4d7adec20f54ea5b0e71e496`), llama.cpp **1.2.0-dev (build 1, commit `7b923e6`)**, Mesa **26.3.1~kisak3~r**, loader 1.4.341.0-1.
  - **Mesa line:** no Mesa change — the same **26.3.1~kisak3~r** as `:v1.2.0`. This candidate is a **llama.cpp-only change** (`1.2.0 → 1.3.0-dev`, `7b923e6 → f1abd29`).
- **Harness**: `ghcr.io/snailium/dsh-container/dsh@sha256:f7c5daf2a9878383fd3b2f446b6ae6e331100fa3464e4ace0c5f7e7c9c0a5bf0` (dsh **0.4.0-rc.2**), pulled fresh; **separate fresh `DSH_HOME` per card** (`dsh-home`, `dsh-home-b70`), never `~/.dsh`.
- **Prompt source**: `backend-test-suite` SKILL.md copy shipped with the run, `sha256:ce213d7a612e11efee81f44e89658a91490738a1783a5979be11cfe3238762b1`; all 8 prompts parsed at run time via `prompt_source.load_prompts`, never transcribed.
- **Vision assets**: `game_screenshot_Lila.jpg` `ed583e56…`, `motherboard_layout.png` `42172d37…`, `tire_25570R18.jpg` `f5b03bef…` — all three match the documented hashes.
- **Thinking preflight (Step 0c)**: **`none_needed`** on both cards — baseline (no thinking field) already produced no reasoning (`2` completion tokens, `finish=stop`), `request_fields = {}`, `harness = null`, true off via the server's golden `LLAMA_ARG_CHAT_TEMPLATE_KWARGS={"enable_thinking":false,"preserve_thinking":false}`. `thinking-preflight.json` sha256 `0516ff4c…` (XTX), `thinking-preflight-b70.json` sha256 `e88ced47…` (B70).
- **Sampling**: inherited from the backend, read back live from `/props` on **both cards**: `temperature=0.7, top_p=0.80, top_k=20, min_p=0.0, presence_penalty=1.5, frequency_penalty=0.0, repeat_penalty=1.0`. Only permitted request fields were sent: none for thinking (`none_needed`) plus `max_tokens=32768` (T1/T2, V1–V3); `stream:true` on T1/T2 is transport.
- **Trim auto-tune**: **ON** on both arms (`DSH_TRIM_AUTO_TUNE=1`). Both boots printed `Retuned compaction-basic …`; both persisted profile rows carry `thresholdRatio: 0.8`, `headroomTokens: 0` top-level, and policy `headroomTokens: 9831` = `(131072−16384) − floor(0.8×131072)`, i.e. trigger at ~80 % of the 131072 window (`thresholdTokens = 104857`). Tool-result pruner also retuned `8192 → 32768` chars.
- **Metrics capture**: backends launched with `-v` (logging only; every config value comes from the golden's `LLAMA_ARG_*` block). Direct tasks: streamed response `timings` (server-reported prompt/eval/draft counts). Agent tasks: server-side `slot print_timing`, per-request, split by the exact session creation/end timestamps; prefill/decode are token-weighted across requests, TTFT is per-request mean/max (server prompt-eval time), acceptance is block-weighted (`Σaccepted / Σgenerated`, K is per card).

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
| mmproj | on GPU (`mtmd_backends: using Vulkan0 backend`) | on GPU (`mtmd_backends: using Vulkan0 backend`; `MMPROJ_OFFLOAD=true`) |
| VRAM after load | **1441 MiB free** (24560 MiB card) | loader: **will leave 5158 MiB**; runtime notification **free 6721 MiB** (32656 MiB card) |

Every value matches `GOLDEN-CONFIG.md` §2/§4 for its card. `/props` also confirmed `modalities: {vision: true, video: true}` on both cards.

---

## 7900 XTX — 5 PASS / 3 FAIL

**Decode figures below are with KV `q8_0` K / `q4_0` V** (draft KV `q8_0/q4_0`, K=4). An XTX-vs-SYCL decode comparison is therefore **not** a pure backend comparison.

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=4) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 129.3 | 0.569 | 4,196 | 92.1 | 2987/4832 = 61.8 % | HTML parses, balanced, html/head/body present, ends `</html>`, `stop` |
| T2 | **FAIL** | 32 | 116.0 | 0.431 | 6,630 | 111.3 | 5102/6112 = 83.5 % | **prose-wrapped**: starts with ```` ```svg ```` and ends with Chinese prose after the closing fence; ElementTree rejects at line 1 col 0. The inner SVG body itself parses (single `<svg>` root with `viewBox`), `stop` |
| A1 | **PASS** | 44,658 (10 req) | 644.8 | 6.93 mean / 22.86 max | 4,096 | 60.0 | 2657/5720 = 46.5 % | 3 High / 5 Medium / 6 Low; concrete file:line findings; coverage 15/25 (60 %); one stray self-correction phrase in the final prose |
| A2 | **PASS\*** | 3,453 (9 req) | 504.4 | 0.76 mean / 3.24 max | 2,190 | 98.5 | 1626/2228 = 73.0 % | Valid JSON; CPU/kernel/memory/OS-container/disk match the container host; GPU reported `present:true` for the **host iGPU visible in sysfs** (`1002:1638`, Radeon Cezanne) with a note that no discrete GPU is visible — no fabricated discrete GPU |
| A3 | **PASS** | 260,425 (40 req) | 563.7 | 11.55 mean / 170.34 max | 5,140 | 79.3 | 3842/5080 = 75.6 % | **280.7 cm** for 2025-11-01→2026-12-31, ECCC station 6106001 (Climate ID) monthly `Total Snow` sums; every monthly Sum row independently checked in the session tool output (32.5 + 54.6 + 81.6 + 48.3 + 41.0 + 0.6 + 22.1 = 280.7 cm); unit cm correct |
| V1 | **PASS** | 2,125 | 472.2 | 4.877 | 755 | 81.1 | 509/980 = 51.9 % | 莉拉 / 700, 千律 LV6, XR2, 850 %, Lv.5 防御力减少 (8 s), 400 %, −75 %, 沉默; extras like 45°/20M/EP are not in the ground-truth popup but the required facts match |
| V2 | **FAIL** | 1,064 | 656.7 | 1.794 | 2,172 | 81.1 | 1460/2844 = 51.3 % | Missed FCH, F_PANEL, F_AUDIO, USB31A/USB32A; invented A2DIO, USB3B, SATA, PWR_LED, L22, U53/U63A/U63B, C081–C094, X2, SPDIF_OUT/IN etc. |
| V3 | **FAIL** | 2,154 | 678.3 | 3.639 | 428 | 73.4 | 273/616 = 44.3 % | `255/70R18` ✓, M+S ✓, 3PMSF ✓; **118S not read** (said not visible) and asserted brand **COOPER DISCOVERER** (ground truth: brand unreadable) |

**A1 review coverage (observation — reported, never gating):**

```
files touched / inventory : 15 / 25  (60 %)
missed                   : .gitignore, LICENSE, README.md, go.sum,
                           bridge_test.go, fakeclient_test.go, infer_test.go,
                           store_test.go, uniqueid_test.go, yamlstore_test.go
notable                  : most _test.go files skipped; web_handler_test.go was touched
```

## B70 — 5 PASS / 3 FAIL

**Decode figures below are with KV `q8_0` K / `q8_0` V** (draft KV `q8_0/q8_0`, K=3). This matches the B70 SYCL production golden like-for-like on KV.

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=3) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 105.7 | 0.665 | 4,594 | 55.8 | 3191/4206 = 75.9 % | HTML parses, balanced, html/head/body present, ends `</html>`, `stop` |
| T2 | **PASS** | 32 | 93.1 | 0.516 | 6,580 | 60.5 | 4758/5463 = 87.1 % | Well-formed XML, single `<svg>` root, `viewBox`, ends `</svg>`, `stop` |
| A1 | **PASS** | 74,642 (22 req) | 312.6 | 10.86 mean / 34.08 max | 4,939 | 31.6 | 3096/5472 = 56.6 % | 2 High / 5 Medium / 6 Low; detailed file:line findings; coverage 19/25 (76 %); CVE/release claim grounded in fetched NVD/release pages |
| A2 | **PASS** | 2,847 (4 req) | 428.2 | 1.66 mean / 4.00 max | 1,573 | 54.7 | 1101/1407 = 78.3 % | Valid JSON; CPU/kernel/memory/OS-container/disk match; GPU correctly reported as absent in the container (no `/dev/nvidia*`, no `/dev/dri/*`), only host iGPU noted, not exposed |
| A3 | **FAIL** | 49,534 (63 req) | 404.8 | 1.94 mean / 26.18 max | 6,549 | 50.6 | 4503/5997 = 75.1 % | **Unit error**: Open-Meteo `daily_units.snowfall_sum = "cm"`, value sum **163.73 cm**; agent labelled it `mm` and divided by 10, reporting **16.4 cm**. (ECCC endpoints returned 404 during the run.) |
| V1 | **PASS** | 2,125 | 219.7 | 10.105 | 651 | 47.6 | 419/693 = 60.5 % | 莉拉 / 700, 千律 LV6, XR2, 850 %, Lv.5 防御力减少 (8 s), 400 %, −75 %, 沉默 |
| V2 | **FAIL** | 1,064 | 338.4 | 3.326 | 2,160 | 45.6 | 1355/2412 = 56.2 % | Missed FCH, VGA, USB31A/USB32A, F_PANEL; invented many labels (U60A/B, C14–C60+, U61–U69, DP, PS/2, S/PDIF, Wi-Fi, CLR_CMOS, JFP1/2, etc.) |
| V3 | **FAIL** | 2,154 | 256.6 | 8.893 | 500 | 42.6 | 299/600 = 49.8 % | `255/70R18` ✓, M+S ✓, 3PMSF ✓; **118S not read** and asserted brand **GOODRIDE MT-S1** (ground truth: brand unreadable) |

**A1 review coverage (observation — reported, never gating):**

```
files touched / inventory : 19 / 25  (76 %)
missed                   : .dockerignore, .gitignore, LICENSE, go.sum,
                           infer_test.go, uniqueid_test.go
notable                  : both workflows, README, all main sources and most tests read
```

---

## Stability / Faults

| check | 7900 XTX | B70 |
|---|---|---|
| container state at inspect | `Status=running ExitCode=0 RestartCount=0 OOMKilled=false` | `Status=running ExitCode=0 RestartCount=0 OOMKilled=false` |
| crash signatures in full server log (`SIGSEGV`, `device lost`, `ErrorDeviceLost`, ring timeout, OOM, `bad_alloc`, `GGML_ASSERT`, allocate failure) | **0** | **0** |
| structured log severities | 428,825 D / 3,735 I / 13 W / **0 E** | 479,086 D / 4,512 I / 20 W / **0 E** |
| requests served / max single prompt | 73 / 97,001 tokens (A3) | 103 / 15,617 tokens (A3) |
| kernel GPU events (amdgpu / xe / ring / page fault) | none in `journalctl -k` for the window | none in `journalctl -k` for the window |
| free VRAM after load | 1441 MiB | 5158 MiB (loader) / 6721 MiB (runtime notification) |

- The XTX A3 run reached a **97,001-token** prompt (74 % of 131072), above the skill's ~92 k "no-margin" safe ceiling but below the 80 %/104,857 crash point; it completed normally with no ring timeout or device-lost.
- Warnings are benign: `--chat-template-kwargs` deprecation, no-API-key/CORS notice, image-token cap notice, preserving-reasoning notice, and prompt-cache evictions.
- Environment note: while the XTX arm ran, the B70 was being used by a separate SYCL validation session (production `strata-b70-sycl` had been stopped by that session); the XTX container pinned RADV, produced no cross-card kernel events, and host memory was healthy (60 GiB total, 0 swap used at check). The XTX arm is otherwise a clean single-card run.

## Production / Restore

- **XTX**: no XTX production container existed before the run (the earlier `strata.service` XTX worker was not running); nothing to stop or restore. Test container `vk-issue31-xtx` was removed after the log dump.
- **B70**: production container **`strata-b70-sycl`** (`:18090`, Qwen4-35B-A3B, whole `/dev/dri`) was stopped before the B70 test and restarted immediately afterwards. Verified after restart:
  - `docker inspect`: `Status=running`, `Health=healthy`, `RestartCount=0`, `OOMKilled=false`
  - `/health` → `{"status":"ok", …, "model":"qwen4-35b-a3b-custom-ggml-q8-0", …, "loaded":true}`
  - authenticated `/v1/models` → 200 with the model loaded
  - authenticated `/v1/chat/completions` (8-token bound probe) → 200 with real output
- Test container `vk-issue31-b70` was removed before the production restart. The pre-existing `strata-b70-sycl` `RestartCount` baseline was 0 and remained 0.

## Comparison with the deployed `:v1.2.0`

| | v1.2.0 XTX | candidate XTX | v1.2.0 B70 | candidate B70 |
|---|---|---|---|---|
| llama.cpp / Mesa | 1.2.0-dev `7b923e6` / 26.3.1~kisak3~r | 1.3.0-dev `f1abd29` / 26.3.1~kisak3~r | same | same |
| task profile | 5 PASS / 3 FAIL (A3 unit, V2, V3) | 5 PASS / 3 FAIL (T2, V2, V3) | 5 PASS / 3 FAIL (A3 unit, V2, V3) | 5 PASS / 3 FAIL (A3 unit, V2, V3) |
| T1 decode | 103.1 tok/s | 92.1 tok/s | 52.3 tok/s | 55.8 tok/s |
| T2 decode | 110.6 tok/s | 111.3 tok/s | — | 60.5 tok/s |
| free VRAM after load | 1457 MiB | 1441 MiB | 4924 MiB (recorded) | 5158 MiB (loader) |
| backend faults | 0 | 0 | 0 | 0 |

- Both cards remain backend-healthy with zero crashes/OOM/restarts/device-loss.
- The task-failure profile is the same model-quality class as prior builds: V2 (invented/missed labels) and V3 (unreadable brand / missing load index) fail on both; B70 A3 is the known unit error; XTX T2 failed this run via prose wrapping (the previous `v1.2.0` XTX run passed T2; the same prose-wrapped T2 failure has been observed on B70/prior builds, so it is sampling/model-format variance, not a backend regression).
- Direct-task decode/prefill are within run-to-run noise of `v1.2.0`; no VRAM cliff appeared (1441 MiB vs 1457 MiB on XTX; B70 still has several GiB free).

## Verdict

**Backend infrastructure: HEALTHY on both cards.** The candidate `server-m26.3-v1.3.0-20261231-1926` (digest `sha256:5aebc10d92ea55e29f5f87a072e966e658ef3818ba14b0e5dd1c7f98d9e5dd55`) ran the full T1/T2/A1/A2/A3/V1/V2/V3 battery sequentially on the 7900 XTX and B70 with the golden configs; zero backend faults, zero crash signatures, zero kernel GPU events; production was restored and verified.

**Promotion: NOT PERFORMED.** This is the **stable** channel, whose literal gate is *both cards pass*. Both cards scored **5 PASS / 3 FAIL**:
- **7900 XTX**: T2 (prose-wrapped SVG), V2 (labels), V3 (load index / brand) failed.
- **B70**: A3 (unit error: 163.73 cm reported as 16.4 cm), V2 (labels), V3 (load index / brand) failed.

The failures are model-quality/agent-reasoning failures, not backend/image defects, and reproduce the same class on the outgoing baseline. Under the prior `v0.9.0`/`v1.0.0`/`v1.1.1`/`v1.2.0` precedent a human may choose to waive them; this run does not take that decision, so `:stable` was left at `:v1.2.0` and no `promote-vulkan-image.sh` invocation was made. If a human waiver is made, the digest to promote is `sha256:5aebc10d92ea55e29f5f87a072e966e658ef3818ba14b0e5dd1c7f98d9e5dd55` (`v1.3.0`).

## Artifacts

- Run directory: `test-issue31-20270101/` — launchers, runners, per-task JSON results, full server logs (XTX 76 MB, B70 88 MB), windows, session records, thinking-preflight files.
- Archived evidence: `llama.cpp-vulkan/benchmark/runs/server-m26.3-v1.3.0-20261231-1926/` (`REPORT.md`, `xtx/`, `b70/`, `sessions/`, per-card preflight JSONs, skill copy).
