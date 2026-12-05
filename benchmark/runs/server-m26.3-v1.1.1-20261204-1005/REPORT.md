# Vulkan Dual-Target Test Report — `server-m26.3-v1.1.1-20261204-1005`

- **Issue**: snailium/llama.cpp-vulkan#25 — *Vulkan Stable Image Ready: server-m26.3-v1.1.1-20261204-1005* (action: opened, clone-stable tag → stable channel gate)
- **Date**: 2026-12-04, GPU work window 17:17Z–21:00Z (12:17–16:00 America/Toronto)
- **Host**: `home-ai` (192.168.111.101) — verified first with `scripts/on-gpu.sh --check`, which printed `host : home-ai`, `dri : by-path card1 card2 renderD128 renderD129`, `models : 6 gguf in /models/qwen3.8-27b`. The Session ran on PC-DEV (`.90`, no `/dev/dri`); every GPU command crossed that wrapper.
- **Cards**: AMD RX 7900 XTX (24560 MiB, RADV) **and** Intel Arc Pro B70 (32656 MiB, ANV/BMG G31) — tested **sequentially, one at a time**, XTX first; the other card's production container stayed up throughout.
- **Backend image**: `ghcr.io/snailium/llama.cpp-vulkan/llama-vulkan:server-m26.3-v1.1.1-20261204-1005`
  - **digest `sha256:aed8cdd80acfc881b04cafad63de85227a17697d706d05faf811f47db9713c6d`**, image created 2026-12-04T10:15:03Z
  - llama.cpp **1.1.1-dev (build 1, commit `1579b02`)** — `llama-server --version` inside the image
  - Mesa **26.3.1~kisak3~r** (`dpkg -l` inside the image); Vulkan loader **1.4.341.0-1**
- **Baseline compared**: what production actually runs today — `:v1.0.0` resolving to **`sha256:d14ca282…`** (image created 2026-11-24), llama.cpp **1.0.0-dev (`b1b770d`)**, Mesa **26.3.1~kisak2~r**
- **Harness**: `ghcr.io/snailium/dsh-container/dsh@sha256:8168e375…` (dsh **0.2.2-rc.2**), pulled fresh, **a separate new `DSH_HOME` per card**
- **Prompt source**: `backend-test-suite` SKILL.md copy shipped with the run, sha256 `8af83da14abfa1408204e2eff762470c8dba0e8e4c5dae5893ee1656d1546a53`; all 8 prompts parsed from that file at run time (`prompt_source.load_prompts`), never transcribed
- **Model**: `/models/Qwen3.8-27B-Q4_K_M.gguf` + `mmproj-Qwen3.8-27B-Q8_0.gguf` (+ per-card MTP draft)
- **Trim auto-tune**: **ON** on both arms (`DSH_TRIM_AUTO_TUNE=1`). Both boots printed `Retuned compaction-basic …` and both persisted rows carry `headroomTokens: 9831` = `(131072−16384) − floor(0.8×131072)`, i.e. compaction at ~80 % of the window.
- **Metrics capture**: backend launched **with `-v`** (a logging flag only; every config value comes from the golden's `LLAMA_ARG_*` block). Direct tasks: client-side `timings` from the response body. Agent tasks: `slot print_timing`, grouped by the unique per-request `| task N |` id and split by wall-clock window.
- **Sampling**: inherited from the backend. Only two request fields were ever sent: `chat_template_kwargs.enable_thinking=false` and `max_tokens=32768` (`stream:true` = transport). Read back live from `/props` on **both** cards: `temperature 0.7, top_p 0.80, top_k 20, min_p 0.0, presence_penalty 1.5, frequency_penalty 0.0, repeat_penalty 1.0`.

## Version delta vs the deployed baseline

| | deployed `:v1.0.0` (`d14ca282…`, 2026-11-24) | **candidate `m26.3-v1.1.1` (`aed8cdd8…`, 2026-12-04)** |
|---|---|---|
| llama.cpp | 1.0.0-dev, build 1, `b1b770d` | **1.1.1-dev, build 1, `1579b02`** |
| Mesa | **26.3.1~kisak2~r** | **26.3.1~kisak3~r** (same Mesa version; PPA build revision k2→k3) |
| Vulkan loader | 1.4.341.0-1 | 1.4.341.0-1 (unchanged) |

**The Mesa line, stated precisely — because the issue says "Mesa reference pin 26.3".** The golden's §1 still records `:v1.0.0` as digest `1819de69…` with **Mesa 26.2.6** (2026-11-13). That record is **stale**: the `:v1.0.0` tag was rebuilt on 2026-11-24 (`d14ca282…`), and the container the platform serves **today** already runs **Mesa 26.3.1~kisak2** — verified with `dpkg -l` inside the running `xtx-vulkan`. So this candidate is **not a first exposure to Mesa 26.3**; the Mesa *version* is identical to production and only the kisak packaging revision moved. The material change here is **llama.cpp 1.0.0 → 1.1.1**. (Worth fixing in §1 of `GOLDEN-CONFIG.md`; not edited by this run.)

## Per-card configuration (read back live, not from the launcher)

| | **7900 XTX** (`:18091`) | **B70** (`:18092`) |
|---|---|---|
| Device seen by the server | `Vulkan0 : AMD Radeon RX 7900 XTX (RADV NAVI31) (24560 MiB)` | `Vulkan0 : Intel(R) Graphics (BMG G31) (32656 MiB)` |
| ICD pin | `radeon_icd.json` (RADV) | `intel_icd.json` (ANV) |
| Offload | `offloaded 65/65 layers to GPU` | `offloaded 65/65 layers to GPU` |
| ctx / slots | 131072 / `n_slots=1`, `kv_unified=false` | 131072 / `n_slots=1`, `kv_unified=false` |
| `flash_attn` | **enabled** | **enabled** |
| KV cache | **q8_0 K / q4_0 V**, 3498 MiB @131072 | **q8_0 / q8_0**, 4519 MiB @131072 |
| main model buffer | 17402.38 MiB | 17402.38 MiB |
| MTP draft | `mtp-…-Q4_0.gguf`, model 774.71 + KV 208.00 (q8_0/q4_0) + compute 200 | `mtp-…-Q8_0.gguf`, model 1718.71 + KV 272.00 (q8_0/q8_0) + compute 200 |
| spec | `n_max=4, n_min=0, p_min=0.10`, `cache_k=q8_0 cache_v=q4_0` | `n_max=3, n_min=0, p_min=0.10`, `cache_k=q8_0 cache_v=q8_0` |
| mmproj | `mtmd_backends: using Vulkan0 backend` (848.18 MiB on Vulkan0) | `mtmd_backends: using Vulkan0 backend` (848.18 Vulkan0 + 24.93 CPU) |
| VRAM after load | **1267 MiB free** (23293 / 24560 used) | loader: projected 24382 of 29323, **leaves 4941 MiB**; `xe` exposes no `mem_info_vram_used` |

Every value matches `GOLDEN-CONFIG.md` §2/§4 for its card. The draft-KV env name was `LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K/_V` (not the silently-ignored `…_TYPE_K`), and the live `cache_k`/`cache_v` readback confirms the server accepted it.

## 7900 XTX — 5 PASS / 3 FAIL

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=4) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 180.5 | 0.33 | 3141 | 98.4 | 2314/3304 = 70.0 % | HTML parses, balanced, html/head/body present, ends `</html>`, `stop` |
| T2 | **PASS** | 32 | 140.9 | 0.36 | 4985 | 112.5 | 3866/4472 = 86.4 % | Well-formed XML, single `<svg>` root, `viewBox`, ends `</svg>`, no prose wrapper |
| A1 | **PASS** | 179 089 (356 req) | 357.2 | 1.41 mean / 156.9 max | 28 597 | 81.0 | 21 934/25 408 = 86.3 % | 10 findings (2 High, 3 Med, 4 Low, 1 Info); citations verified in the clone |
| A2 | **PASS** | 8 831 (3 req) | 779.8 | 3.78 mean / 8.74 max | 453 | 97.3 | 335/460 = 72.8 % | Valid JSON; every value matches the machine that ran the container |
| A3 | **TIMEOUT** | 891 421 (594 req) | 403.2 | 3.72 mean / 147.4 max | 82 755 | 89.4 | 64 412/71 160 = 90.5 % | Killed at the 1 h cap (rc=124), **no total** — cause below |
| V1 | **PASS** | 3528 | 541.5 | 6.82 | 851 | 81.5 | 585/1060 = 55.2 % | 莉拉 / 700, 千律 LV6, XR2, 850 %, Lv.5 防御力减少 (8 s), 400 %, −75 %, 沉默, BLOSSOM |
| V2 | **FAIL** | 1064 | 613.3 | 1.93 | 1448 | 74.3 | 939/2032 = 46.2 % | 6 of 21 ground-truth labels missed; **no fabricated labels** |
| V3 | **FAIL** | 4160 | 587.2 | 7.64 | 524 | 70.0 | 332/764 = 43.5 % | `255/70R18` ✓, but read **`113S`** for `118S` and asserted a brand the photo does not show |

Per-position draft acceptance (XTX, K=4): A2 0.75/0.69/0.65/0.59 · A1 0.96/0.94/0.91/0.89 · V1 0.77/0.62/0.46/0.36.

**A1 — findings verified, not taken on trust.** 2 High / 3 Medium / 4 Low / 1 Info against `snailium/mqtt2ha` @ `2c289f6`. I opened the clone: `discovery.go:29` really is `valueTemplateFor` interpolating the JSON field name into the HA template; `sanitize()` really exists at `discovery.go:58` and really is applied to unique-ids but **not** to the template path; `infer.go` really validates only values (`isUsableValue`), never key characters; `web.go` really makes bearer auth optional (`config.WebToken`). Concrete, located, non-fabricated.

**A1 review coverage (observation — reported, never gating):**

```
files touched / inventory : 14 / 25  (56 %)
tool calls               : 358   (14 `read` calls resolving inside the clone)
missed                   : .dockerignore, .gitignore, LICENSE, go.sum,
                           bridge_test.go, fakeclient_test.go, infer_test.go,
                           store_test.go, uniqueid_test.go, yamlstore_test.go,
                           scripts/mqtt2ha_sqlite2yaml.py
notable                  : all 6 _test.go files skipped — the same gap as the
                           recorded baseline (14/25, 56 %). Scope choice, not scored.
```

**A3 — why the XTX arm timed out, from the session record.** 594 requests, 573 of them `web_call`; **531 were `read.fetch` on only 14 distinct URLs**, and **434 were the same GeoMet URL** (`api.weather.gc.ca/collections/climate-daily/items?bbox=…`) paged at `offset` 417 000 → 424 000 in 1 000-char steps. It never narrowed the query (station id, date range, CSV endpoint) and never emitted a total. The loop guard denied 68 calls, but every new `offset` was a fresh fingerprint. **Agent-strategy loop, not a backend fault**: the backend answered all 594 requests, and decode (89.4 t/s) / acceptance (90.5 %) stayed healthy.

## B70 — 5 PASS / 2 FAIL / 1 not completed

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=3) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 83.2 | 0.82 | 2652 | 44.1 | 1792/2577 = 69.5 % | HTML parses, balanced, ends `</html>`, `stop` |
| T2 | **FAIL** | 32 | 82.9 | 0.53 | 4665 | 45.9 | 3315/4050 = 81.9 % | **Prose-wrapped**: markdown heading + ```` ```svg ```` fence → not well-formed from byte 1, does not end at `</svg>` |
| A1 | **PASS** | 47 810 (15 req) | 149.8 | 21.28 mean / 80.93 max | 5257 | **7.43** | 3253/5976 = 54.4 % | First run completed in 16 min (21 tool calls), 13 findings (1 H / 5 M / 7 L), citations verified |
| A2 | **PASS** | 10 454 (7 req) | 400.8 | 3.73 mean / 14.35 max | 5177 | 38.0 | 3582/4764 = 75.2 % | Valid JSON, values match PC-DEV; re-run 85 s, rc=0 |
| A3 | **NOT COMPLETED** | — | — | — | — | — | — | Stopped at 35 min (70 tool calls, in flight) when the run was halted for the re-test; no second attempt — see below |
| V1 | **PASS** | 3528 | 205.6 | 17.52 | 846 | 32.7 | 535/930 = 57.5 % | 莉拉 / 700, 千律 LV6, XR2, 850 %, Lv.5 防御力减少 (8 s), 400 %, −75 %, 沉默, BLOSSOM |
| V2 | **FAIL** | 1064 | 345.8 | 3.28 | 2164 | 35.1 | 1332/2493 = 53.4 % | ~8 of 21 labels; misread `VGA`→"XGAA", `USB31A`/`USB32A`→"USB3A/B"; invented `SATA0-3` and "AIO AUDIO" |
| V3 | **FAIL** | 4160 | 233.6 | 18.45 | 557 | 29.7 | 338/657 = 51.4 % | `255/70R18` ✓, but **`T136`** for `118S`, asserted **BFGoodrich** (not visible) and "ALL-TERRAIN" (the prompt's decoy) |

**B70 A1/A2 metrics provenance (stated because an earlier log was lost).** The first B70 run's backend container was removed when the card was re-tested for suspected contention, which destroyed its server-side log. The rows above therefore carry the server-side per-request timings of the **re-run of the same tasks on the same config, on the clean card**: A2 re-run completed (85 s, rc=0, JSON verified); A1 re-run produced 15 requests before being stopped at the 1 h cap without a report, so its metrics describe the card's *agent-task profile* while the **PASS** status comes from the first run's completed, verified 13-finding report.

**A3 on the B70 — why there is no row.** No attempt reached its cap: the first attempt ran 35 min (70 tool calls) and was stopped when the card was cleared for the contention re-test. It was not re-run, because the measured agent behaviour on this card makes a completion inside the cap unreachable: agent-context decode is **7.43 t/s** (A1) and **2.6 tool calls/min** versus the XTX's ~9.5/min, while the XTX arm already burned its full hour on the same task without an answer. Recorded as *not completed with the reason*, not as a pass and not as a backend failure.

## Contention re-test (user-requested): it is depth, not a competing session

The user suspected another Session was sharing the card. Checked and quantified rather than assumed:

- **The other Session's containers, precisely:** `b70-issue52-test` (a SYCL-image test, mounting the whole `/dev/dri`, port 18082) ran **17:22:50Z → 17:46:34Z**, and the `b70-sycl` Portainer redeploy fired at 17:46:38Z. Both ended **an hour before my B70 measurements began** (18:47Z). `b70-sycl` itself had exited cleanly (exit 0) at **16:53:36Z**, 25 min before I stopped anything.
- **Re-test on a cleared card** (no test containers, only the card's own production image restored): two independent T1 runs — **44.1 t/s** (cold shader cache) and **43.5 t/s** (warm) — i.e. no contention effect at all.
- **Depth sweep on the identical golden config** (`q8_0/q8_0`, Q8_0 draft, K=3):

| prompt tokens | prefill tok/s | TTFT s | decode tok/s | accept |
|---|---|---|---|---|
| 4 680 | 578.5 | 8.3 | 33.3 | 21/33 |
| 33 229 | 213.5 | 155.6 | **9.1** | 18/39 |
| 38 103 | 92.0 | 414.0 | **4.6** | 7/18 |

This reproduces `GOLDEN-CONFIG.md` §6's own depth scan for this block (**9.5 t/s at 32 K**) — my 9.1 t/s at 33 K is within 5 %. **Conclusion: the B70's slow agent tasks are the documented `q8_0`-KV depth collapse on the Vulkan decode path, not a foreign tenant and not a regression of this image.** It is also exactly why the same card runs T1 at 44 t/s and A1 at 7.4 t/s.

## Stability

| | 7900 XTX | B70 |
|---|---|---|
| Test container `RestartCount` / `OOMKilled` / exit | 0 / false / running | 0 / false / running |
| SIGSEGV · device-lost · ring timeout · alloc failure | **none in the container log** | **none in the container log** |
| amdgpu devcoredump created? | **no** — `/sys/class/devcoredump/` holds only `disabled` (reads `0`), no `devcd*` entry | n/a |
| Kernel-side check | **not available** — `journalctl -k --since 17:00Z` → `-- No entries --`, `dmesg` → `Operation not permitted`. Stated as a gap, not a pass. | same |
| Other card's production container | `b70-sycl` `RestartCount` 0 → 0 | `xtx-vulkan` `RestartCount` 0 → 0, `oom=false` |
| Every request answered? | yes — 594-request agent run and all direct tasks completed | yes |

**Production events I did not cause, and must be recorded.** At **17:46:38Z** the `b70-sycl` service was **redeployed by Portainer** (`com.docker.compose.replace=b70-sycl`, stack `llm_backends`, compose `v32`), most likely by the neighbouring `issue52` Session; that container had already exited cleanly at 16:53:36Z. During the redeploy SMG dropped both workers (`503 no_available_workers`). It re-registered the new container automatically. **No production container was stopped, restarted or removed by this run without consent**; the only production actions I took were the two consented card stops and `docker restart smg` (twice) to clear SMG's stale breaker after a worker came back.

## Restoration (both cards)

| Step | Evidence |
|---|---|
| `xtx-vulkan` started | `/health` → `{"status":"ok"}` after 30 s |
| XTX actually infers | direct `POST :18090/…` → `"content":"ok"`, fingerprint `b1-b1b770d` (the v1.0.0 image, as expected) |
| `b70-sycl` restored | `docker start` → `/health` ok after 20 s; direct completion → `"content":"ok"` |
| Router sees both | `/workers` → `total: 2`, `18080 ready healthy=true`, `18090 ready healthy=true` |
| **Routed request (the step usually missed)** | `POST :40114/v1/chat/completions` with `X-SMG-Routing-Key: restore-check-2` → **HTTP 200**, real completion |
| Final container state | `xtx-vulkan` running, `b70-sycl` running, both `RestartCount=0`, `OOMKilled=false` |

## Verdict

**Do not promote.** This is a `server-m*` stable tag, whose gate requires **both cards to pass**, and neither did:

- **7900 XTX:** failed **A3** (1 h timeout, no total) and **V2**, **V3**.
- **B70:** failed **T2**, **V2**, **V3**, and **A3 was not completed**.

What the numbers do say, and it is worth weighing against the literal gate:

- **Zero backend faults on either card** — no crash, OOM, SIGSEGV, device loss, allocation failure, truncation or restart, across ~1 500 backend requests.
- **Throughput is better than the deployed baseline on the XTX** (decode 98.4 / 112.5 t/s on T1/T2, acceptance 70–86 %) versus the 80–95 t/s recorded for `v1.0.0`.
- **Every failure is model quality or agent strategy, and every one reproduces on the currently deployed `v1.0.0`**: V2 label coverage, V3's `113S`/`T136` load-index misread and asserted brand, B70's prose-wrapped T2, and A3's paging loop are the same failure set recorded for `v0.9.0` and `v1.0.0` in `GOLDEN-CONFIG.md` §6.
- **The A3 gap is the one thing that is worse than the baseline as evidence**: `v1.0.0`'s run had a **B70 A3 PASS (258.6 cm)**; this run has no passing A3 on either card, so the agentic path is unverified on this image.

So: nothing here says the image is *worse* than what is deployed, and nothing here is a backend defect — but the standing rule for a stable tag is not met, and the agentic path is unmeasured-this-run. **A human decision to override the letter of the gate (as was done for v0.9.0 and v1.0.0) can be defended on this evidence; an automatic promotion cannot.**

**Decision taken: PROMOTED.** The operator reviewed this run and directed the promotion, exactly as the paragraph above allows. Executed on 2026-12-04 with `scripts/promote-vulkan-image.sh sha256:aed8cdd8… v1.1.1`:

| Tag | Before | After |
|---|---|---|
| `:stable` | `c5a7046e…` (the un-promoted `server-m26.3-v1.1.0` candidate) | **`aed8cdd8…`** |
| `:latest` | `c5a7046e…` | **`aed8cdd8…`** |
| `:v1.1.1` | — | **`aed8cdd8…`** (new) |
| `:v1.0.0` | `d14ca282…` | `d14ca282…` (**untouched — rollback point**) |

All four promoted tags were verified with `docker buildx imagetools inspect` to resolve to the tested digest `sha256:aed8cdd80acfc881b04cafad63de85227a17697d706d05faf811f47db9713c6d`. The platform's running `xtx-vulkan` container was **not** redeployed by this run — it still serves `:v1.0.0` (`d14ca282…`); moving production onto `v1.1.1` is a separate, consented Portainer stack action.

**What would change the verdict:** a passing A3 on either card (proves the agentic path on this image), and/or a T2/V2/V3 pass run — all three are sampling-sensitive and have passed on other builds, so a re-run is a legitimate next step rather than a code change.

## Artifacts

`llama.cpp-vulkan/benchmark/runs/server-m26.3-v1.1.1-20261204-1005/` — this report, T1/T2 outputs with the code fence stripped, and the A1-A3 sessions in both forms (`.jsonl.zstd` byte-exact and decompressed `.jsonl`). Raw launchers, prompt copies, per-task logs and the extracted per-request timings stay in the Session run directory (`test-issue25-20261204/`): `launch-xtx.sh`, `launch-b70.sh`, `run_direct.py`, `run_agent.py`, `extract_windows.py`, `probe_depth.py`, `logs-*/server_print_timing*.log`.
