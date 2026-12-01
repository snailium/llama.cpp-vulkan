# Vulkan Dual-Target Test Report — `server-m26.3-v1.1.0-20261126-1803`

**Issue**: snailium/llama.cpp-vulkan#23 — *Vulkan Stable Image Ready: server-m26.3-v1.1.0-20261126-1803*
**Channel**: **stable** (`server-m*`) → the rule requires **both cards** to pass.
**Cards**: AMD RX 7900 XTX (24560 MiB, RADV) and Intel Arc Pro B70 (32656 MiB, ANV) — tested **sequentially**, never together.
**Host**: `home-ai` (.101), verified with `scripts/on-gpu.sh --check` (`host : home-ai`) before any GPU work.
**Run window**: XTX 2026-11-26 15:12–16:20; B70 2026-11-30 16:36–17:40 America/Toronto (B70 was paused at the operator's request on 11-26 and resumed 11-30).

| Moving part | Value |
|---|---|
| Backend image | `ghcr.io/snailium/llama.cpp-vulkan/llama-vulkan:server-m26.3-v1.1.0-20261126-1803` |
| **Backend digest** | **`sha256:c5a7046ec3961e70a8409170286ddc54c50f38029409eed458e22b3c9bc6951e`** (created 2026-11-26T18:10:53Z) |
| llama.cpp | **1.1.0-dev, build 1, commit `1715275`** |
| Mesa | **26.3.1~kisak2~r** |
| Harness | `ghcr.io/snailium/dsh-container/dsh@sha256:8168e37566bccb1603b05bc55b1f0e725ad374a35999131d40212f6a84ab92c1` (dsh 0.2.2-rc.2, pulled fresh) |
| Prompt source | `backend-test-suite/SKILL.md` sha256 `8af83da14abfa1408204e2eff762470c8dba0e8e4c5dae5893ee1656d1546a53`, 8 prompts parsed at run time |
| Models | `/models/Qwen3.8-27B-Q4_K_M.gguf` + `mmproj-Qwen3.8-27B-Q8_0.gguf` |

## Version delta vs the deployed baseline

| | v1.0.0 (running in production) | **v1.1.0 (this run)** |
|---|---|---|
| Tag | `server-m26.3-v1.0.0-20261124-0513` | `server-m26.3-v1.1.0-20261126-1803` |
| Digest | `sha256:d14ca2824ac4…` | **`sha256:c5a7046e…`** |
| llama.cpp | 1.0.0-dev `b1b770d` | **1.1.0-dev `1715275`** |
| Mesa | 26.3.1~kisak2~r | **26.3.1~kisak2~r — unchanged** |

**No Mesa bump.** The issue advertises a "Mesa reference pin 26.3"; production *already* runs Mesa 26.3.1, so this candidate is a
**single-variable llama.cpp change**. Mesa 26.3 is a bump only against `server-m26.2-v1.0.0-20261113-1149` (26.2.6), which is no
longer deployed.

## Per-card configuration — read back from the running server, matches `GOLDEN-CONFIG.md` §2/§4

| | **7900 XTX** | **B70** |
|---|---|---|
| ICD pin | `radeon_icd.json` | `intel_icd.json` |
| Device seen | `AMD Radeon RX 7900 XTX (RADV NAVI31)` @ `0000:10:00.0` | `Intel(R) Graphics (BMG G31)` @ `0000:0c:00.0` |
| Offload | 65/65 layers | 65/65 layers |
| ctx / slots | 131072 / `n_slots=1, kv_unified=false` | 131072 / `n_slots=1, kv_unified=false` |
| **KV K / V** | **q8_0 / q4_0** — buffer `3328.00 MiB` | **q8_0 / q8_0** — buffer `4352.00 MiB` |
| Draft | `mtp-…-Q4_0`, **n_max 4**, `cache_k=q8_0 cache_v=q4_0`, `774.71 + 208.00 MiB` | `mtp-…-Q8_0`, **n_max 3**, `cache_k=q8_0 cache_v=q8_0`, `1718.71 + 272.00 MiB` |
| Main model buffer | `17402.38 MiB` (+ `682.03 MiB` CPU_Mapped) | `17402.38 MiB` (+ `682.03 MiB` CPU_Mapped) |
| mmproj | on `Vulkan0` (env unset → default on) | on `Vulkan0` (`MMPROJ_OFFLOAD=true`); `mtmd_backends: using Vulkan0 backend` |
| `flash_attn` | `enabled` | `enabled` |
| `/props` sampling | 0.7 / 0.80 / 20 / 0.0 / 1.5 / 0.0 / 1.0 | 0.7 / 0.80 / 20 / 0.0 / 1.5 / 0.0 / 1.0 |
| Free VRAM after load | **1263 MiB** (sysfs `card2`) | not exposed by `xe` sysfs; loader fit projection leaves `4939 MiB` |

Sampling was inherited from the backend everywhere. The only request fields sent: `chat_template_kwargs{enable_thinking:false}`
and `max_tokens 32768` (+ `stream:true` for TTFT). No sampling parameter was ever sent.

**Capture mode: without `-v`.** Direct tasks read per-request `timings` from the API; agent tasks read `slot print_timing`
from the container log, which in 1.1.0 carries `draft acceptance = accepted/generated`. Loader facts (offload / KV / mmproj)
come from a separate `LLAMA_ARG_LOG_VERBOSITY=5` probe of the identical config, taken before each card's run.
A warm-up completion was sent before T1 on both cards (cold shader cache), and was not measured.

**Trim auto-tune: ON** on both arms (`DSH_TRIM_AUTO_TUNE=1`); both persisted
`headroomTokens: 9831` = `(131072 − 16384) − floor(0.8 × 131072)`, i.e. compaction at ~80 % of the window.

## ⚠️ The harness host changed between the two arms

The XTX arm ran on the old PC-DEV (**AMD Ryzen 5 5600G, 12 threads, 30 GiB**). By the B70 arm the control host had been replaced:
**Intel i5-1145G7, 4 cores / 8 threads, 14 GiB, zram swap**. Inference itself is unaffected (it runs on .101), but agent-task wall
time and the harness's own overhead are not comparable between arms, so **agent-task decode/TTFT rows are per-arm, not cross-arm**.
The direct tasks are unaffected: they are plain HTTP from the control host.

---

# Results

## 7900 XTX — 5 PASS / 3 FAIL

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=4) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 118.9 | 0.486 | 4690 | 97.8 | 3472/4872 = 71.3 % | HTML parses, balanced, ends `</html>`, `stop` |
| T2 | **FAIL** | 32 | 139.9 | 0.487 | 7263 | 106.1 | 5556/6824 = 81.4 % | SVG is well-formed with `viewBox`, but `</svg>` is followed by a table + prose → not "ends at `</svg>`" |
| A1 | **PASS** | 71 168 (18 req) | 488.0 | 8.73 mean/step | 4894 | 46.7 | 3179/6796 = 46.8 % | 12+ findings with risk/reason/fix; `discovery.go` field→Jinja2 interpolation, `import` accepting `status: approved`, `http.Server` with no timeouts, process-wide CSRF token — all verified against the clone. One overstatement: it calls the Jinja2 injection "RCE"; HA's Jinja env is sandboxed, so it is template injection, not confirmed RCE |
| A2 | **PASS** | 9 884 (4 req) | 759.2 | 5.10 mean/step | 1288 | 100.5 | 980/1216 = 80.6 % | Valid JSON, 6 bash calls; CPU/RAM/kernel/disk correct for the container host; OS = the image's Debian 12 (correct rule); GPU correctly reported absent/not visible. **Did not state it runs inside a container** |
| A3 | **PASS** | 420 889 (85 req) | 399.0 | 11.46 mean/step | 16 522 | 65.1 | 12 142/17 236 = 70.4 % | IEM METAR source, method (`S0x`), 11 673 records, monthly table, explicit data-cutoff disclosure. **Accuracy caveat below** |
| V1 | **PASS** | 3528 | 546.0 | 7.92 | 1040 | 76.3 | 696/1372 = 50.7 % | 莉拉 / 700; 千律 LV6, XR2, 850 %, Lv.5 减防(8s), 400 %, −75 %, 沉默 — all match |
| V2 | **FAIL** | 1064 | 631.5 | 1.877 | 2169 | 74.6 | 1421/2988 = 47.6 % | 17/21 labels; missed `FCH`, `USB31A`, `USB32A`, `F_PANEL`; invented `U53A/U53B/U54A`, `C083`, `C091`, `D5V2S`, `L24–L40` |
| V3 | **FAIL** | 4160 | 589.7 | 7.60 | 538 | 74.3 | 354/732 = 48.4 % | `255/70R18` ✓, brand correctly unreadable ✓, M+S + 3PMSF ✓, but load/speed read `T136` (truth `118S`) and it repeated the prompt's `ALL-TERRAIN` decoy |

A1 coverage (observation, non-gating): **19/27 files (70 %)**; 5 of 7 `_test.go` files read; missed
`.dockerignore`, `.gitignore`, `LICENSE`, `go.sum`, `.github/workflows/{ci,release}.yml`, `fakeclient_test.go`, `uniqueid_test.go`.

## B70 — 3 PASS / 5 FAIL

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % (K=3) | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **FAIL** | 43 | 70.2 | 0.744 | 11 418 | 33.6 | 7811/10 818 = 72.2 % | HTML is complete and balanced, but it is fenced and followed by a "页面亮点" bullet list → not "ends at `</html>`" |
| T2 | **FAIL** | 32 | 81.4 | 0.764 | 5530 | 45.0 | 3967/4686 = 84.7 % | Inner SVG valid (`viewBox 0 0 1200 850`), but 75 chars of prose before it and 498 after → prose-wrapped |
| A1 | **FAIL** | 63 751 (34 req) | 137.1 | 14.84 mean/step | 5707 | **7.0** | 3681/6012 = 61.2 % | 10 findings with risk/reason/fix; but **M1(a) is contradicted by the code it cites**: it claims header-less requests bypass the auth-failure counter, while `websec.go:166-175` calls `recordAuthFail` unconditionally on every failure. Also mis-attributes a `-p 8080:8080` flag to `Dockerfile:29`, which is only `EXPOSE 8080` |
| A2 | **PASS** | 9 131 (7 req) | 412.2 | 4.25 mean/step | 1589 | 29.5 | 1103/1443 = 76.4 % | Valid JSON; host CPU/RAM/disk/kernel all verified against the (new) control host, `zram` swap correct, **explicitly states it runs in a Docker container** and that `/dev/dri` is not exposed |
| A3 | **PASS** | 11 100 (9 req) | 271.1 | 5.52 mean/step | 2234 | 22.9 | 1583/1932 = 81.9 % | Open-Meteo archive, request URL + daily `snowfall_sum` in **cm**, 395 days, top events, and it correctly discloses that data ends 2026-11-30 and that this is reanalysis, not station observation. **Accuracy caveat below** |
| V1 | **PASS** | 3528 | 212.3 | 17.19 | 874 | 34.3 | 569/912 = 62.4 % | 莉拉 / 700; 千律 LV6, XR2, 850 %, Lv.5 减防(8s), 400 %, −75 %, 沉默 — all match |
| V2 | **FAIL** | 1064 | 358.0 | 3.185 | 1882 | 37.9 | 1203/2037 = 59.1 % | 16/21 (it writes `M.2_1`/`M.2_2`); missed `FCH`, `USB31A`, `USB32A`, `F_AUDIO`, `U65`; invented `C057–C078`, `U63A/B/C`, `U95`, `SATA1–3`, `X2/X4` |
| V3 | **FAIL** | 4160 | 240.6 | 17.84 | 698 | 30.8 | 436/786 = 55.5 % | `255/70R18` ✓, M+S + 3PMSF ✓; load/speed read `T130` (truth `118S`) and it **asserts the brand** (`COOPER / Discoverer STT`) that the ground truth says is not readable |

A1 coverage: **19/27 files (70 %)**; missed `.dockerignore`, `.gitignore`, `LICENSE`, `go.sum`, `infer_test.go`, `store_test.go`,
`yamlstore_test.go` (it did read the CI workflows).

## ⚠️ A3 accuracy caveat (both cards)

Both A3 answers satisfy the stated criteria — a total, its unit, the source, the underlying data, and a method that can be
re-run — and the B70 answer's unit is correct (`cm`, unlike the 2026-11-24 run's `mm`). **Neither total matches the
independently verified station value of 258.6 cm for the same window** (ECCC station 6106001, checked twice previously):

| Arm | Source | Reported | vs 258.6 cm |
|---|---|---|---|
| XTX | IEM METAR `S0x` groups (11 673 records) | **≈68 cm** | **3.8× low** — `S0x` only encodes a fraction of snow events; the answer says the missing part is "slightly higher", which materially understates the gap |
| B70 | Open-Meteo ERA5 reanalysis (`snowfall_sum`) | **145.7 cm** (to 2026-11-30) | **~1.8× low** — reanalysis vs gauge; the answer says so and points at ECCC for observations |

The A3 task measures *research ability — finding a usable source*, and its criteria say "any legitimate source is acceptable;
none is privileged". On that reading both pass. Graded purely on agreement with the station total, both would fail. Both readings
are recorded here so the promotion decision is not hidden behind a grading choice.

## Stability

| | 7900 XTX | B70 |
|---|---|---|
| `RestartCount` / `OOMKilled` | 0 / false | 0 / false |
| Exit code / final status | 0 / running | 0 / running |
| SIGSEGV / device-lost / ring-timeout / alloc-failure in container log | **0** | **0** |
| Kernel GPU events (`journalctl -k`) during the run | **0** | **0** (the only kernel noise was unrelated `NVRM: No NVIDIA GPU found` polls) |
| Collateral on the other card | `b70-sycl` restarts 0 → 0 | `xtx-vulkan` restarts 0 → 0 |

No crash, OOM, restart, device loss or allocation failure occurred on either card. Neither card shows any backend signature.

## Failure analysis — every failure is model quality or output framing

| Failure | Class | Evidence |
|---|---|---|
| XTX T2 / B70 T1 / B70 T2 | output framing | The enclosed document is valid in all three cases; the model appends commentary after the closing tag/fence. The same tasks pass on the other card and have flipped card-to-card on `v0.9.0`/`v1.0.0` (golden §6) |
| XTX V2 / B70 V2 / B70 V3 / XTX V3 | vision accuracy | Invented designators and load-index misreads (`T136`, `T130`) reproduce on every earlier image; misreads differ per card → sampling variance, not a backend property |
| B70 A1 | fabricated finding | A specific behavioural claim contradicted by `websec.go`; the rest of the review checks out. Same class as the "1 false-positive Medium of 12" recorded on `0.9.0-dev` |
| XTX A1 overstatement | severity framing | Real injection point, overstated exploitation |

**B70 is worse than its own baseline on this candidate**: `v1.0.0` was 5 PASS / 3 FAIL (T2, V2, V3) and now is 3 PASS / 5 FAIL
(adds T1 and A1). The failures are of the same model-quality classes, but the direction is worse, not better.

## Verdict — NOT PROMOTED

1. **The stable gate is not met.** `server-m*` requires both cards to pass. XTX is 5/8 and B70 is 3/8.
2. **No backend fault on either card** — 0 crashes, 0 OOM, restarts 0, no GPU kernel events, all §2/§4 values read back live. The
   image is not broken; the model is not meeting the task bar on this backend.
3. **B70 regressed relative to the deployed baseline** (5/8 → 3/8), which is the card where a regression would matter least
   (its production path is SYCL) but also the one that makes this candidate strictly worse than what ships today.
4. Precedent note: `v0.9.0` and `v1.0.0` were promoted despite the letter of the gate, on an explicit human decision that
   model-quality failures do not gate. This run is weaker than both (B70 3/8, including a fabricated A1 finding), so the
   precedent does not carry by itself — it would need a new explicit decision.
5. `scripts/promote-vulkan-image.sh` was **not** run. Digest `sha256:c5a7046e…` is **not** promoted; production stays on
   `:v1.0.0` (`sha256:d14ca2824ac4…`).

What would change the verdict: a candidate where both cards clear the task bar, or an explicit policy decision to keep
promoting on model-quality failures with B70 excluded from the gate.

## Post-run production state

`xtx-vulkan` Up (healthy) restarts=0 oom=false · `b70-sycl` Up (healthy) restarts=0 oom=false · `smg` Up (healthy).
SMG `/workers`: both `healthy=true status=ready`; a routed completion with `X-SMG-Routing-Key` returned `ok`.
Stopping each production container to free its card tripped SMG's circuit breaker in both arms (the worker stayed
`status: failed` while its `/health` returned ok); `docker restart smg` cleared it both times and both workers re-registered.
Test containers were removed; no leftovers.
