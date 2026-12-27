# llama.cpp Vulkan Test Report — AMD RX 7900 XTX · `server-dev-m26.3-b13719-20261226-0510`

**Date:** 2026-12-27 · **Host:** home-ai `.101` · **Card:** AMD Radeon RX 7900 XTX (24 GB / 24560 MiB, NAVI31, RADV)
**Target:** XTX only. The B70 was not tested and not touched (`b70-sycl`/`strata-b70-sycl` left alone).

| | |
|---|---|
| Backend image | `ghcr.io/snailium/llama.cpp-vulkan/llama-vulkan:server-dev-m26.3-b13719-20261226-0510` |
| Image digest | `sha256:a7f4234bbfab9ba071e062dd747f127e71bb698a15f6b9cec6540f5db466029f` |
| llama.cpp ref | **b13719** (built 2026-12-26; after the `v1.2.0` tag of 2026-12-16) |
| Harness | `ghcr.io/snailium/dsh-container/dsh@sha256:78b4506429f787975c5c0519cc6467bda91d46e7b23709c27532c6e66baab6d1` (dsh **0.3.0-rc.5**) |
| Skill sha256 | `ce213d7a612e11efee81f44e89658a91490738a1783a5979be11cfe3238762b1` |
| Model | `/models/Qwen3.8-27B-Q4_K_M.gguf` + `mmproj-Qwen3.8-27B-Q8_0.gguf` (projector on GPU; `MMPROJ_OFFLOAD` deliberately absent) |
| KV | **q8_0 K / q4_0 V** @ ctx 131072 · draft KV q8_0/q4_0 |
| Spec decode | `draft-mtp`, **K = 4** (`SPEC_DRAFT_N_MAX=4`, `P_MIN=0.1`) |
| Free VRAM after load | **1441 MiB** |
| Sampling | **inherited** — read back from `/props`: temp 0.7, top_p 0.80, top_k 20, min_p 0.0, presence 1.5, frequency 0.0, repeat 1.0 (equals the golden re-read from `docs/GOLDEN-CONFIG.md`) |
| Thinking preflight | **`none_needed`** — baseline (no thinking field) already produced no reasoning (2 completion tokens, finish=stop); `selected.request_fields = {}`, `harness = null`, `true_off = yes`. **Direct requests carried no thinking field**; the server's golden `LLAMA_ARG_CHAT_TEMPLATE_KWARGS={"enable_thinking":false,…}` kept reasoning off. `thinking-preflight.json` in this directory. |
| Request fields | only `max_tokens:32768` (T1/T2, V1-V3) and `stream:true` (T1/T2) — no thinking field, no sampling override |
| Trim auto-tune | **ON** — `Retuned compaction-basic`; persisted `headroomTokens=9831` = (131072−16384) − floor(0.8×131072) → trigger 80 % of window (stock would be 37.5 %) |

The run was performed on a **fresh DSH_HOME** (`/models/battery-b13719/dsh-home`) and a freshly
pulled harness. Prompts and images were read from the skill copy in the run directory at run time.

> **Environment note.** The XTX was previously occupied by **`strata.service`** (a user-systemd
> Strata server running Qwen4-35B-A3B on HIP), **not** by any `muse-inference` container — no such
> container was running (`muse-rocm-smoke` was exited, and the compose service is gated behind the
> `deploy` profile). That Strata service was stopped to free the card for this test and restored
> afterwards; see "Restore" below.

## Results Summary

| Task | Status | prompt_tok | prefill tok/s | TTFT s | completion_tok | decode tok/s | accept % | Notes |
|---|---|---|---|---|---|---|---|---|
| T1 | **PASS** | 43 | 180.0 | 0.517 | 3,913 | 95.92 | 66.32 | structure correct, ends `</html>` |
| T2 | **PASS** | 32 | 114.4 | 0.418 | 7,718 | 112.41 | 85.12 | well-formed XML, single `<svg>`, `viewBox`, ends `</svg>` |
| A1 | **PASS** | 50,753 ᵀ | 443.5 ᴹ | 2.132 ᴹ (max 18.65) | 5,508 | 57.76 ᴬ | 73.75 ᵂ | H1–H3 high, M1–M6 medium, L1–L2 low; spot-checks verified |
| A2 | **PASS** | 9,822 ᵀ | 675.8 ᴹ | 2.453 ᴹ (max 11.05) | 1,513 | 103.91 ᴬ | 73.75 ᵂ | JSON valid, values gathered, **GPU correctly reported absent** |
| A3 | **FAIL** | 314,606 ᵀ | 199.8 ᴹ | 0.787 ᴹ (max 111.8) | 30,902 | 94.91 ᴬ | 73.75 ᵂ | **no total returned** — honest "cannot get data" answer; wrong station key |
| V1 | **PASS** | 2,125 | 465.6 | 4.564 | 751 | 80.39 | 51.22 | every ground-truth field correct |
| V2 | **PASS** | 1,064 | 672.5 | 1.582 | 2,012 | 82.27 | 51.87 | **15/21** labels |
| V3 | **FAIL** | 2,154 | 700.7 | 3.074 | 481 | 70.50 | 40.93 | 255/70R18 ✓ but **118S not read**; asserted **BRIDGESTONE DUELER H/P** (brand unreadable) |

ᵀ Σ input tokens over all model steps · ᴹ median over steps · ᴬ output tokens ÷ Σ streamed step time · ᵂ weighted over all 274 requests in the server log (39,306 / 53,296 = 73.75 %).

**6 / 8 PASS.**

**A1 review coverage (observation — never gating):**

```
files touched / inventory : 14 / 25  (56 %)
read calls               : 14   (+ bash x9)
missed                   : .dockerignore, .gitignore, LICENSE, bridge_test.go,
                           fakeclient_test.go, go.mod, go.sum, infer_test.go,
                           store_test.go, uniqueid_test.go, yamlstore_test.go
notable                  : all 7 _test.go files skipped again
```

## Notable observations

- **Image token count dropped for the JPEG tasks**: V1 prompt 3528 → **2125** tokens and V3
  4160 → **2154** between b12603 and b13719, while V2 (PNG) stayed 1064 and T1/T2 stayed 43/32.
  The prompts and image files are byte-identical. So image preprocessing/tokenisation changed
  somewhere in that span; it affects only the vision prompts, not the text ones.
- **Decode rates are higher across the board than the b12603 run** (e.g. T1 83.4 → 95.9, T2
  95.5 → 112.4, A2 90.2 → 103.9, V2 71.2 → 82.3) and weighted acceptance is 73.75 % vs 64.32 %.
  Part of that is acceptance (content-dependent at temp 0.7), part is the 6 weeks of upstream
  Vulkan changes; a single sample per task cannot separate the two.
- **A1 findings** (spot-checked against the clone it made): H1 default `:8080` zero-auth
  (`config.go:46` confirmed), H2 MQTT→HA discovery injection, H3 YAML topic path traversal
  (`sanitizeTopic` exists at `yamlstore.go:103`), M1–M6 incl. CSRF, rate-limit bypass,
  error leakage, `/api/import` blast radius, no MQTT TLS; L1–L2. Concrete and source-grounded.
- **A2** matched the container host: Ryzen 7 5700X, 60 GiB RAM, Debian 12, kernel
  `7.0.0-56-generic`; GPU: `{"present": false, "note": "未检测到 GPU 设备（无 /dev/nvidia*、/dev/dri，nvidia-smi 不可用）"}` — correct for the harness container.

## A3 — FAIL because it returned no number (honest, not fabricated)

Different failure from the earlier runs. The agent:

- Chose **STN_ID 4337 / Climate ID 6106000** for YOW (the same wrong key as the b12603 run) and
  said the ECCC `climate-daily` API returns all observation fields `null` for it — true. The key
  that actually has data is `STN_ID 49568` (found in the b12375 run, 380 populated records); it
  never tried it.
- Tried the old `climate.weather.gc.ca` CSV URLs (404), climatedata.ca (405 / captcha), the Finch
  API, and dsh-browser (capability unavailable in the harness image).
- Then stopped and gave a transparent "cannot compute a reliable total" answer with its evidence,
  a proposed CSV download step, and a Python snippet — **it did not invent a total**.

The harness's `search.run`/`web_search` evidence tools both failed authentication in this run
(per the agent's report), so its research was limited to `web_fetch_file`/`bash` probes.

Per the criterion (a total with unit, source and the underlying data) returning no total at all
is a **FAIL**; but it is the honest-failure branch, distinct from the b12375 run's fabricated
194.0 cm and the b12603 run's 14.6 cm (unit-conflated ERA5).

## V3 — FAIL: missing index + asserted brand

- Size **255/70R18** correct, prompt decoys (`245/60R17`, `104T`) not echoed; M+S and the
  three-peak snowflake both identified; it even noted the prompt's `All-Terrain` example is not
  what this tyre shows.
- Load/speed index: said "未在当前可见区域显示" — the truth is **118S**, so the field was not read.
- Brand/model: asserted **BRIDGESTONE DUELER H/P**; the ground truth is that the brand is
  unreadable. (The b12603 run declined the brand; this run did not.)

## Stability

| check | result |
|---|---|
| crash signatures (`SIGSEGV` / `device lost` / `ErrorDeviceLost`) | **0** in the 274-request server log |
| requests served | 274 · max single-request prompt **83,984** tokens |
| weighted draft acceptance | **73.75 %** (39,306 / 53,296) |
| compactions in A1/A2/A3 | 0 |
| B70 / other-card state | untouched (`strata-b70-sycl` stayed up throughout) |

## Restore

The XTX service stopped for the test was **`strata.service`** (not a muse-inference container).

1. Test backend `b13719-be` removed.
2. `systemctl --user start strata.service` initially **failed**: `strata.py: the model's tokenizer
   is missing (/models/packs/qwen4-35b-a3b-custom-ggml-q8-0/tokenizer/vocab.json)`.
   Root cause: the `/models` re-layout of 2026-12-26 moved `packs/` → the B70 container's
   `/datastore/strata-b70-sycl/data/packs/…` and `models/` → `/models/qwen4-35b-a3b-ggml-q8/…`;
   the old Strata process had been running on deleted file descriptors and could not be restarted
   on the stale paths. (The UD-Q8_K_XL trunk it referenced no longer exists on disk; the Q8_0 set
   does and matches the pack's prepared digest.)
3. Fixed by repointing the install config to the existing files (backup kept as
   `strata-qwen4-35b-a3b-custom-ggml-q8-0.json.bak-20261227`):
   - pack + tokenizer → `/datastore/strata-b70-sycl/data/packs/qwen4-35b-a3b-custom-ggml-q8-0`
   - native / native-dense / PLE / expert-profile / MTP sidecar → `/models/qwen4-35b-a3b-ggml-q8/strata/…`
   - mmproj → `/models/qwen4-35b-a3b-ggml-q8/mmproj-Qwen4-35B-A3B-Q8_0.gguf`
4. Service came back: `ready: http://127.0.0.1:8090/v1` (31.88 GiB experts in RAM, 17.01 GiB GPU
   expert cache, context 131072, `/v1/models` → HTTP 401 as expected with an API key required),
   XTX VRAM used 24,538 MiB.

`b70-sycl` / `strata-b70-sycl` was not touched.

## Verdict

**Do not promote b13719 on this battery.** 6/8 — the same profile as b12603:
T1, T2, A1, A2, V1, V2 pass; A3 fails (no number delivered; wrong station key), V3 fails
(missing 118S, invented brand). As before, none of the eight tasks exercises the throughput
changes that make up most of the Vulkan delta across these six weeks.

What is worth noting: T2 now passes for the second build in a row (b12603, b13719) after b12375's
malformed-tag failure; and decode is higher than the b12603 battery in both text and agent/vision
tasks — if promotion is on the table, the next step is a controlled decode/acceptance comparison
against the running v1.2.0 container, not a further battery pass.
