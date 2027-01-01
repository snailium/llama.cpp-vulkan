# Golden Configuration — llama.cpp Vulkan

The canonical, tested production configuration for this repository's image.
Everything here was verified against a live container, not copied from an example
script. **When this document and `examples/*.sh` disagree, this document wins** —
the example scripts are illustrative starting points, this is the record of what
actually runs.

Last verified: **2026-09-20**.

---

## 1. Image

| Field | Value |
|---|---|
| Registry | `ghcr.io/snailium/llama.cpp-vulkan/llama-vulkan` |
| Production tag | **`:stable` = `:v1.3.0`** — digest `sha256:5aebc10d…`, 2026-12-31 |
| `:latest` / `:server-dev` | **`b13719`** dev build — digest `sha256:a7f4234b…`, promoted 2026-12-27 (unchanged by the v1.3.0 promote) |
| Rollback point | `:v1.2.0` = `sha256:5d1f3bf3…` |
| Previous release | `:v1.2.0` (2026-12-16, `5d1f3bf3…`) — llama.cpp 1.2.0-dev (build 1, `7b923e6`), Mesa 26.3.1~kisak3~r. The v1.3.0 promote repointed `:stable` from it; `:v1.2.0` itself is untouched. The older `:v1.1.1` (`aed8cdd8…`, 2026-12-04) and `:v1.0.0` (`d14ca282…`, rebuilt 2026-11-24 with Mesa 26.3.1~kisak2) remain earlier rollback anchors. |
| Entrypoint | image default — **never override it** |

This image ships **both** ANV (Intel) and RADV (AMD) ICDs; the `--device` index
plus an optional `VK_DRIVER_FILES` selects the card. That is why one image serves
two targets.

---

## 2. Targets

This image has **two supported targets**, and they do **not** share a config.
The 7900 XTX's 24 GB is the binding constraint on its KV *V*; the B70 runs the SYCL
production config verbatim (§2.1), which is `q8_0` on both K and V.

| | **B70** (Intel Arc Pro B70) | **7900 XTX** (AMD RX 7900 XTX) |
|---|---|---|
| VRAM | 32 GB | **24 GB (24560 MiB)** |
| `--ctx-size` | **131072** | 131072 |
| KV `K` (`--cache-type-k`) | **q8_0** | **q8_0** |
| KV `V` (`--cache-type-v`) | **q8_0** | **q4_0** |
| draft KV `K`/`V` | **q8_0 / q8_0** | **q8_0 / q4_0** |
| MTP draft model | `mtp-...-Q8_0.gguf` | `mtp-...-Q4_0.gguf` |
| `--spec-draft-n-max` | 3 | 4 |
| `--parallel` | **1** | **1** |
| mmproj placement | **GPU** (`MMPROJ_OFFLOAD=true`) | **GPU** (env unset) |
| ICD pin | `intel_icd.json` (ANV) | `radeon_icd.json` (RADV) |
| Measured free VRAM after load | see §6 | **~430 MiB** (re-baselined 2026-11-04, see §6) |
| Verification | see §6 | **re-verified 2026-10-06** (see §6) |

> ¹ **The B70 block mirrors the SYCL production golden value-for-value** (see §2.1). The B70's
> production path is the SYCL image, so the Vulkan target is validated against *the config the
> card actually runs in production* — anything else produces numbers that cannot be compared to
> the card's production baseline and does not describe a configuration anyone deploys.

### 2.1 The B70 block is pinned to the SYCL golden — keep it that way

The B70 has **two** Vulkan/SYCL routes but only **one** production config. The SYCL repo's
`docs/GOLDEN-CONFIG.md` §3 is the authority for what the card serves; this file's B70 block must
match it **value for value**, differing only in the backend plumbing:

| Differs by design | Vulkan (this file) | SYCL (production) |
|---|---|---|
| device pin | `VK_DRIVER_FILES=…/intel_icd.json` + `LLAMA_ARG_DEVICE=Vulkan0` | `ONEAPI_DEVICE_SELECTOR=level_zero:0` |
| runtime env | — | `SYCL_CACHE_PERSISTENT=0`, `ZES_ENABLE_SYSMAN=1` |

Everything else — ctx, KV K/V, draft model, draft KV, `spec-draft-n-max`, `flash-attn`,
`mmproj` placement, `parallel`, and the six sampling values — must be **identical**.

> ⚠️ **Changed 2026-11-04 — the B70 block had drifted from the SYCL golden on five values**,
> found when a run of this image was compared against the SYCL production config:
>
> | Variable | Was (Vulkan) | Now (= SYCL) |
> |---|---|---|
> | `CACHE_TYPE_K` / `_V` | `f16` / `f16` | **`q8_0` / `q8_0`** |
> | `FLASH_ATTN` | `auto` | **`on`** |
> | `SPEC_DRAFT_MODEL` | `mtp-…-Q4_0.gguf` | **`mtp-…-Q8_0.gguf`** |
> | `SPEC_DRAFT_CACHE_TYPE_K` / `_V` | *omitted* → f16 default | **`q8_0` / `q8_0`** |
> | `MMPROJ_OFFLOAD` | *omitted* → true | **`true`** (explicit) |
>
> Cause: the block was transcribed from `benchmark/configs/b70-*.md` on 2026-09-20 and never
> re-synced when the SYCL golden moved to q8_0 KV + the Q8_0 MTP module. The old `f16` choice
> was justified in this file as "the 32 GB card allows a wider KV" — but *wider* is not the
> production setting, so it was never a config anyone shipped.
>
> ⚠️ **The q8_0 values have not yet been verified on Vulkan** as of this edit; the run that
> measured them is the one this note was written for. Treat §6 as the verification record.
>
> Note this also **frees VRAM**: q8_0 KV at 131072 is roughly half of f16 (≈4.4 GB vs 8.2 GB),
> and the Q8_0 MTP module is larger than the Q4_0 one (≈3.16 GB vs 1.37 GB), so the net change
> is a large KV saving and a ~1.8 GB draft cost. Measure it, do not assume it.


> ⚠️ **Never run the XTX config on the B70 or vice versa.** They differ in KV
> precision and mmproj placement; using one on the other card either fails to fit or
> silently changes the numbers.

> **XTX change 2026-10-06 — two edits, both measured.** **(a)** KV `K` raised
> `q4_0 → q8_0` (V unchanged at q4_0), with the draft KV matched to `q8_0/q4_0`.
> **(b)** `--no-mmproj-offload` **removed**, putting the vision projector on the GPU,
> exactly as the B70 already does. Combined cost: **+720 MiB** over the old XTX config
> (1568 → 720 MiB free), because the q8_0 `K` costs +1024 MiB while the draft KV drop
> from f16 to `q8_0/q4_0` *reclaims* 304 MiB (single-layer MTP: 512 → 208 MiB).
> **Measured benefit of (b): image prefill 8.9x (V1: 53.8 → 478.1 t/s) and TTFT 8.9x
> (65.6 → 7.38 s); V2 5.5x (101.8 → 559.9 t/s, 10.4 → 1.90 s).** This is a **clean
> single-variable comparison** — same sampling, same KV, only the projector moved —
> unlike the confounded 2026-10-04 attempt noted in §6.
>
> ⚠️ **720 MiB free is safe but tighter than the last verified mmproj-on-GPU point.**
> The 2026-10-04 corrected run had **1828 MiB** free with the projector on the GPU and
> `q4_0` KV. Raising `K` to `q8_0` costs 1108 MiB of that margin. It stays above the
> ~0.3 GB workable floor with ~2.3x headroom, and it is far from the ~0.2 GB collapse
> zone — but the margin is now the thinnest of any config in this document, so **do not
> add further VRAM consumers on top of it without re-measuring.** Note also that this
> figure is depth-independent: the KV cache is preallocated, so free VRAM does not
> shrink as context fills.


---

## 3. Container spec

```bash
docker run -d --name <name> \
  --device /dev/dri \
  -v <models-dir>:/models:ro \
  -p <host-port>:8080 \
  -e LLAMA_ARG_HOST=0.0.0.0 \
  -e VK_DRIVER_FILES=/usr/share/vulkan/icd.d/<icd>.json \
  --restart no \
  <image> \
  <server args — see §4>
```

| Setting | Value | Why |
|---|---|---|
| Device | `/dev/dri` (whole directory) | survives card index changes; a scoped single render node is safer but less portable |
| Models | host dir mounted **read-only** at `/models` | weights never need to be writable |
| `VK_DRIVER_FILES` | one ICD json | **required on a mixed Intel+AMD box** — otherwise the loader enumerates both vendors and `--device 0` is ambiguous |
| `LLAMA_ARG_HOST` | `0.0.0.0` | listen inside the container namespace |
| `--restart` | `no` | deliberate: GPU containers come up consciously after host/PCIe events |

---

## 4. Server arguments (exact)

The canonical form is **`LLAMA_ARG_*` environment variables**, because llama.cpp
maps every server argument to one. `docker-compose.yml` and `examples/*.sh` use
this form and pass **no flags at all**.

### 7900 XTX — verified production config

```bash
LLAMA_ARG_MODEL=/models/Qwen3.8-27B-Q4_K_M.gguf
LLAMA_ARG_MMPROJ=/models/mmproj-Qwen3.8-27B-Q8_0.gguf
# LLAMA_ARG_MMPROJ_OFFLOAD is deliberately ABSENT: the flag defaults to enabled, so
# omitting it puts the projector on the GPU. (The old config set it to false; see §2.)
LLAMA_ARG_IMAGE_MIN_TOKENS=1024
LLAMA_ARG_DEVICE=Vulkan0
LLAMA_ARG_N_GPU_LAYERS=999
LLAMA_ARG_CTX_SIZE=131072
LLAMA_ARG_CACHE_TYPE_K=q8_0
LLAMA_ARG_CACHE_TYPE_V=q4_0
LLAMA_ARG_FLASH_ATTN=on
LLAMA_ARG_SPEC_DRAFT_MODEL=/models/mtp-Qwen3.8-27B-Q4_0.gguf
LLAMA_ARG_SPEC_TYPE=draft-mtp
LLAMA_ARG_SPEC_DRAFT_N_MAX=4
LLAMA_ARG_SPEC_DRAFT_P_MIN=0.1
LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K=q8_0
LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_V=q4_0
LLAMA_ARG_REASONING=off
LLAMA_ARG_CHAT_TEMPLATE_KWARGS={"enable_thinking":false,"preserve_thinking":false}
LLAMA_ARG_N_PARALLEL=1
LLAMA_ARG_TEMPERATURE=0.7
LLAMA_ARG_TOP_P=0.80
LLAMA_ARG_TOP_K=20
LLAMA_ARG_MIN_P=0.0
LLAMA_ARG_PRESENCE_PENALTY=1.5
LLAMA_ARG_FREQUENCY_PENALTY=0.0
LLAMA_ARG_REPEAT_PENALTY=1.0
LLAMA_ARG_HOST=0.0.0.0
LLAMA_ARG_PORT=8080
```

With `VK_DRIVER_FILES=/usr/share/vulkan/icd.d/radeon_icd.json`.

Measured buffer breakdown at this config (`-lv 5`): main `model = 17402.38 MiB`,
main `KV = 3328.00 MiB` (q8_0 K / q4_0 V @ 131072), `RS = 748.12 MiB`,
`compute = 280.29 MiB`; draft `model = 774.71 MiB`, draft `KV = 208.00 MiB`
(q8_0/q4_0, **one** active MTP layer of 64); mmproj on GPU ≈ 848 MiB.
`flash_attn = enabled`, `kv_unified = false`, `n_slots = 1`, `n_ctx_slot = 131072`.
**Kernel-reported free VRAM after load: 720 MiB** (used 23839 / total 24560 MiB).

### ⚠️ The draft-KV variable is `…_CACHE_TYPE_K`, NOT `…_TYPE_K`

The flag and its environment variable deliberately differ in shape upstream:

```cpp
// common/arg.cpp
{"--spec-draft-type-k", "-ctkd", "--cache-type-k-draft"}, "TYPE", ...
).set_env("LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K"));
//        ^^^^ flag reads "type"      ^^^^ env reads "cache_type"
```

So `LLAMA_ARG_SPEC_DRAFT_TYPE_K` **does not exist**. `LLAMA_ARG_*` names that don't exist are
**silently ignored** — no warning, no error, no non-zero exit — and the server falls back to
the draft KV default, which is **f16**. A launch using the wrong spelling therefore runs a
*different configuration than the one documented*, and nothing in the log says so. On the
7900 XTX that is exactly the 24 GB budget this file is tuned against, so it would also make a
decode figure un-attributable to the q4_0 config the golden specifies.

Verify what the server actually took rather than trusting the config:

```bash
docker logs <container> 2>&1 | grep 'spec common_specu: - gpu_layers'
# want: cache_k=q4_0, cache_v=q4_0
# wrong name => cache_k=f16, cache_v=f16
```

This was wrong in this file from the earliest commits and had also propagated into the
running `xtx-vulkan` container (fixed 2026-10-06). It is **not** a v0.6.0 regression: the
wrong name has never existed in any build — checked `v0.5.0` (`a7106ff2…`), `b11117`, `b11368`,
`v0.6.0` and `llama-vulkan:latest`, all of which expose only `…_CACHE_TYPE_K/_V`.

### ⚠️ Minimum llama.cpp version for the env-var form

**The six sampling variables are NOT supported before b11078.**

| Variable group | Minimum version |
|---|---|
| model / device / n-gpu-layers / ctx / KV / flash-attn / mmproj / spec-decode / parallel / host / port | older than v0.4.1 |
| **`LLAMA_ARG_TEMPERATURE`, `TOP_P`, `MIN_P`, `PRESENCE_PENALTY`, `FREQUENCY_PENALTY`, `REPEAT_PENALTY`** | **>= b11078** |

The six were added in commit `e0dff5847` ("args: add env vars for temperature,
top-p, min-p and penalties", #27380), first shipped in **b11078**.

Consequences — note that **this repository's own published images are affected**:

- **v0.4.1 (b10964) and older does not support them.** They are **silently
  ignored** — no warning, no error — and the server falls back to its defaults
  (`temp 0.8`, `top_p 0.95`, ...), changing output quality with no signal.
- **`:v0.4.1` and `:stable` are in this group**: both are built from llama.cpp
  `b29c606`, which is exactly v0.4.1. Verified by reading the tag.
- **Any dev build before b11078 has the same gap.** `:server-dev` built from
  b11078+ is fine, as is **v0.5.0 (>= b11146)**.

For an older image, pass the six as flags — they take precedence over the env
vars, so both forms coexist safely:

```bash
--temp 0.7 --top-p 0.80 --top-k 20 --min-p 0.0
--presence-penalty 1.5 --frequency-penalty 0.0 --repeat-penalty 1.0
```

`examples/*.sh` does this automatically via `USE_SAMPLING_FLAGS=1`.

Verify what the server actually accepted rather than trusting the config:

```bash
curl -s http://127.0.0.1:8080/props | python3 -c "
import json,sys; d=json.load(sys.stdin)['default_generation_settings']
print('n_ctx =', d['n_ctx'])
for k in ('top_p','top_k','min_p','presence_penalty','frequency_penalty','repeat_penalty'):
    print(f'  {k:20} = {d[\"params\"].get(k)}')
"
```

### B70 — mirror of the SYCL production golden (§2.1)

```bash
LLAMA_ARG_MODEL=/models/Qwen3.8-27B-Q4_K_M.gguf
LLAMA_ARG_MMPROJ=/models/mmproj-Qwen3.8-27B-Q8_0.gguf
LLAMA_ARG_MMPROJ_OFFLOAD=true
LLAMA_ARG_IMAGE_MIN_TOKENS=1024
LLAMA_ARG_DEVICE=Vulkan0
LLAMA_ARG_N_GPU_LAYERS=999
LLAMA_ARG_CTX_SIZE=131072
LLAMA_ARG_CACHE_TYPE_K=q8_0
LLAMA_ARG_CACHE_TYPE_V=q8_0
LLAMA_ARG_FLASH_ATTN=on
LLAMA_ARG_SPEC_DRAFT_MODEL=/models/mtp-Qwen3.8-27B-Q8_0.gguf
LLAMA_ARG_SPEC_TYPE=draft-mtp
LLAMA_ARG_SPEC_DRAFT_N_MAX=3
LLAMA_ARG_SPEC_DRAFT_P_MIN=0.1
LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K=q8_0
LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_V=q8_0
LLAMA_ARG_REASONING=off
LLAMA_ARG_CHAT_TEMPLATE_KWARGS={"enable_thinking":false,"preserve_thinking":false}
LLAMA_ARG_N_PARALLEL=1
LLAMA_ARG_TEMPERATURE=0.7
LLAMA_ARG_TOP_P=0.80
LLAMA_ARG_TOP_K=20
LLAMA_ARG_MIN_P=0.0
LLAMA_ARG_PRESENCE_PENALTY=1.5
LLAMA_ARG_FREQUENCY_PENALTY=0.0
LLAMA_ARG_REPEAT_PENALTY=1.0
LLAMA_ARG_HOST=0.0.0.0
LLAMA_ARG_PORT=8080
```

With `VK_DRIVER_FILES=/usr/share/vulkan/icd.d/intel_icd.json`.

This block is **value-for-value identical** to the SYCL repo's golden §3 except for the two
backend-plumbing rows in §2.1. `LLAMA_ARG_MMPROJ_OFFLOAD=true` is written out explicitly here
rather than left absent: the default already means enabled, but an explicit `true` is what the
SYCL golden says, and leaving it implicit is how this block drifted in the first place.

> ⚠️ **The six sampling variables need llama.cpp >= b11078** — same floor as the
> XTX block above. `USE_SAMPLING_FLAGS=1` covers older images.

> **Changed 2026-11-04 — see §2.1.** The block previously ran `f16`/`f16` KV, the `Q4_0` MTP
> module, `flash-attn auto` and no draft-KV variables at all. All five now match the SYCL
> production golden. The old block was a transcription of `benchmark/configs/b70-*.md`, not a
> decision, and it described a configuration the card never serves.

> **Changed 2026-09-22 (B70 block):** three edits, all measured.
> **(a)** `--ctx-size` 98304 → **131072**, so the B70's ceiling matches the XTX and
> the SYCL production config instead of sitting arbitrarily below both.
> **(b)** `--no-mmproj-offload` **removed**, putting the vision projector on the GPU.
> This was the single biggest win in the run: **V3 prefill 48.6 → 3882.7 t/s and
> TTFT 85.9 → 1.1 s**, V1 53.4 → 232.3 t/s, V2 95.7 → 290.9 t/s. Cost: 248 MiB VRAM.
> **(c)** `--parallel 1` added; the block previously omitted it, so llama-server
> auto-selected `n_parallel=4, kv_unified=true` while the XTX pinned 1 — an
> unintended asymmetry in a "dual-target" image.
>
> ⚠️ **The startup log will print a fit warning that is a FALSE ALARM:**
> `cannot meet free memory target of 1872 MiB, need to reduce device memory by 1483 MiB`
> → `W failed to fit params to free device memory`. This is llama.cpp's
> conservation pre-check using mmproj's **848 MiB worst-case estimate** while its
> real tensors need only 248 MiB, and demanding 1872 MiB headroom.
> **Measured headroom via nvtop is 3.24 GB** (llama-server 28824 MiB + Xvfb 518 MiB
> of a 32656 MiB card), so the config fits comfortably. Do not read this warning as
> an OOM or as a reason to lower ctx/KV without measuring first.
>
> Measured VRAM accounting at ctx 131072 f16 (server-side buffers): model 17402 +
> KV 8192 + RS 599 + compute 260 + draft 775 + draft KV 512 + draft compute 200 +
> mmproj 248 = **28188 MiB**; nvtop reports 28824 MiB, the ~636 MiB gap being
> mmproj's worst-case-vs-real difference.

> **Fixed 2026-09-20:** the vision flags (`--mmproj`, `--no-mmproj-offload`,
> `--image-min-tokens 1024`) were **absent from this block since the file's first
> commit** — an omission, not a deliberate exclusion. Without them the server
> rejects images with `image input is not supported - hint: ... provide the mmproj`,
> which silently makes V1-V3 unrunnable on the B70. The B70's vision support was
> already proven in `benchmark/results/2026-09-10-vulkan-dev-b10883.md`
> (`mmproj 65/65` on the B70). The block had been transcribed from
> `benchmark/configs/b70-*.md`, which never carried these flags — unlike the XTX
> block, which was dumped from the live production container.

---

## 5. Why the XTX config deviates from the SYCL golden

Both deviations are forced by 24 GB, and both were measured rather than assumed:

| Config tested | ctx | KV | MTP draft | Free VRAM | Decode |
|---|---|---|---|---|---|
| original | 32768 | q8_0 | none | 5245 MiB | 35.5 t/s |
| full SYCL-golden attempt | 131072 | q4_0 | Q8_0 (3.16 GB) | **218 MiB** | **10.5 t/s** ❌ |
| ctx only | 131072 | q4_0 | none | 3946 MiB | 35.5 t/s |
| ctx halved | 65536 | q4_0 | Q8_0 | 717 MiB | 44-53 t/s |
| **adopted** | **131072** | **q4_0** | **Q4_0 (1.37 GB)** | **298-389 MiB** | **48-58 t/s** |

**There is a sharp VRAM cliff.** The complete SYCL-golden set *loads* with 218 MiB
free and decode **collapses 3.4x to 10.5 t/s** while the GPU still reports 99% busy
— spill/thrash, not a kernel limit. **~0.3 GB free is workable; ~0.2 GB is not.**

**The Q4_0 draft is what makes 131072 + MTP fit at all** (1.37 GB vs the Q8_0
module's 3.16 GB). Dropping the draft KV to q4_0 is the consistent companion change.

> ⚠️ **Comparability caveat.** q4_0 KV is a *lower precision* than the SYCL golden's
> q8_0, and lower precision also means less KV read bandwidth. **Vulkan-vs-SYCL
> decode numbers are therefore not a pure backend comparison.** State the KV
> precision next to every cross-backend number.

---

## 6. Verification status

| Target | Status |
|---|---|
| **7900 XTX** | ✅ Full suite verified 2026-09-16, 2026-09-20 (b11064), 2026-09-22 (b11117, Mesa 26.2.3) and again **2026-10-06 (`v0.6.0`) and 2026-10-16 (`0.7.0-dev`, commit `620d222`)** — 0 crashes throughout. Promoted to `:stable` as **`:v0.7.0`** (digest `e4c6b1d0…`) on 2026-10-16. Decode 70-98 t/s; the 2026-10-16 run measured 80–95 t/s with free VRAM re-confirmed at **720 MiB**. Re-verified **2026-12-04 (`v1.1.1`, Mesa 26.3.1)**: decode 98.4 (T1) / 112.5 (T2) t/s, acceptance 70.0 / 86.4 %, **1267 MiB free** after load, 0 backend faults. Re-verified **2026-12-17 (`v1.2.0`)**: decode 103.1 (T1) / 110.6 (T2) t/s, acceptance 76.1 / 86.6 %, **1457 MiB free** after load, 0 backend faults; 5 PASS / 3 FAIL (A3 unit error, V2, V3). |
| **B70 (Vulkan)** | ⚠️ **Verified 2026-09-20, twice on 2026-09-22 (b11117), again 2026-10-16 (`0.7.0-dev`), and again 2026-11-04 (`0.9.0-dev`) on the new SYCL-parity block — still NOT recommended for production *pending re-evaluation*.** Full suite run on 2026-10-16 with **0 crashes, 0 truncation, 0 backend faults**; the B70's Vulkan route is nonetheless not the card's production path (SYCL is). **The ~8x deep-context decode collapse is largely FIXED in b11117**: measured with the `depth_scan.py` A/B — 64 K decode **4.5 → 24.0 t/s (5.3x)**, decay 1k→64k **8.62x → 1.80x**, while prefill/TTFT/acceptance are unchanged (a decode-path fix). `:v0.4.1` (b11064) reproduced the old collapse exactly, so this is not a measurement artifact. See `benchmark/results/2026-09-23-b70-deep-context-collapse-fixed.md`. Again on 2026-12-04 (`v1.1.1`): 0 backend faults, T1 44.1 t/s short-context vs **7.4 t/s at agent depth** — the `q8_0`-KV depth collapse this file already records, re-measured end to end. Again on 2026-12-17 (`v1.2.0`): 0 backend faults, T1 52.3 t/s short-context; A1/A2/A3 agent decode 50.0 / 51.0 / 42.0 t/s (A3 prompt reached 40 k), 5 PASS / 3 FAIL (A3 unit error, V2, V3). |

> **2026-12-17 — `v1.2.0` verified on both targets and PROMOTED to `:stable`, `:v1.2.0` and `:latest`.**
> Tested digest **`sha256:5d1f3bf344f5746bff2136a61b71c5355b1e0c5b4d7adec20f54ea5b0e71e496`**, image created
> 2026-12-16T21:33Z, llama.cpp **1.2.0-dev (build 1, `7b923e6`)**, Mesa **26.3.1~kisak3~r**, loader 1.4.341.0-1.
> Baseline `:v1.1.1` (`aed8cdd8…`) was llama.cpp 1.1.1-dev (`1579b02`), Mesa 26.3.1~kisak3~r — so this is a
> **llama.cpp-only change** with no Mesa version or revision change. Both cards ran the full battery sequentially
> against their §2/§4 goldens, read back live (`/props` + loader): ctx 131072, `n_slots=1`, `flash_attn enabled`,
> 65/65 layers, `cache_k`/`cache_v` as specified, mmproj on `Vulkan0`; XTX free VRAM 1457 MiB, B70 loader leaves
> 4924 MiB. **Zero backend faults on either card** (`RestartCount=0`, `OOMKilled=false`, no SIGSEGV / device-lost /
> ring-timeout / alloc-failure / truncation). Task results: **7900 XTX 5 PASS / 3 FAIL** and **B70 5 PASS / 3 FAIL**
> (both: A3 unit error, V2 labels, V3 load index/brand). A3 was a **unit error** on both cards: the ECCC `TOTAL_SNOW`
> values are **cm**, reported as **mm** (correct 259.0 cm XTX / 258.6 cm B70). **Gate note:** the letter of the stable
> rule ("both cards pass") was **not** met; promotion was taken on an **explicit human decision** following the
> `v0.9.0`/`v1.0.0`/`v1.1.1` precedent that model-quality and agent-strategy failures do not gate when the backend
> is clean. Report: [`benchmark/runs/server-m26.3-v1.2.0-20261216-2119/REPORT.md`](../benchmark/runs/server-m26.3-v1.2.0-20261216-2119/REPORT.md).

> **2027-01-01 — `v1.3.0` verified on both targets and PROMOTED to `:stable` and `:v1.3.0`.**
> Tested digest **`sha256:5aebc10d92ea55e29f5f87a072e966e658ef3818ba14b0e5dd1c7f98d9e5dd55`**
> (`server-m26.3-v1.3.0-20261231-1926`, image created 2026-12-31T19:38Z), llama.cpp **1.3.0-dev**
> (build 1, `f1abd29`), Mesa **26.3.1~kisak3~r** (unchanged from `:v1.2.0` — a **llama.cpp-only
> change**), loader 1.4.341.0-1. Both cards ran the full battery sequentially against their §2/§4
> goldens, read back live (`/props` + loader): ctx 131072, `n_slots=1`, `flash_attn enabled`,
> 65/65 layers, `cache_k`/`cache_v` as specified, mmproj on `Vulkan0`; XTX free VRAM 1441 MiB, B70
> loader leaves 5158 MiB (runtime free 6721 MiB). **Zero backend faults on either card**
> (`RestartCount=0`, `OOMKilled=false`, 0 crash signatures, 0 E lines, kernel log clean). Task
> results: **7900 XTX 5 PASS / 3 FAIL** (T2 prose-wrapped SVG, V2 labels, V3 load index/brand) and
> **B70 5 PASS / 3 FAIL** (A3 unit error — Open-Meteo `snowfall_sum` is cm, 163.7 cm reported as
> 16.4 cm; V2 labels, V3 load index/brand). The XTX A3 passed with **280.7 cm** from ECCC station
> 6106001 (monthly Sum rows re-checked); XTX max prompt reached **97,001 tokens** without a wedge.
> **Gate note:** the letter of the stable rule ("both cards pass") was **not** met; promotion was
> taken on an **explicit human decision** following the `v0.9.0`/`v1.0.0`/`v1.1.1`/`v1.2.0`
> precedent that model-quality and agent-strategy failures do not gate when the backend is clean.
> `:v1.2.0` (`5d1f3bf3…`) is untouched as the rollback point; `:latest`/`:server-dev` remain on the
> `b13719` dev build. Report:
> [`benchmark/runs/server-m26.3-v1.3.0-20261231-1926/REPORT.md`](../benchmark/runs/server-m26.3-v1.3.0-20261231-1926/REPORT.md).

> **2026-12-04 — `v1.1.1` verified on both targets and PROMOTED to `:stable`, `:v1.1.1` and `:latest`.**
> Tested digest **`sha256:aed8cdd80acfc881b04cafad63de85227a17697d706d05faf811f47db9713c6d`**, image created
> 2026-12-04T10:15Z, llama.cpp **1.1.1-dev (build 1, `1579b02`)**, Mesa **26.3.1~kisak3~r**, loader 1.4.341.0-1.
> Baseline was the image production actually ran: `:v1.0.0` = `d14ca282…` (2026-11-24), llama.cpp 1.0.0-dev
> `b1b770d`, Mesa **26.3.1~kisak2** — so **no Mesa version change**, only the kisak build revision (k2→k3).
> Both cards ran the full battery sequentially against their §2/§4 goldens, read back live (`/props` + loader):
> ctx 131072, `n_slots=1`, `flash_attn enabled`, 65/65 layers, `cache_k`/`cache_v` as specified, mmproj on
> `Vulkan0`; XTX free VRAM 1267 MiB, B70 loader leaves 4941 MiB. **Zero backend faults on either card**
> (`RestartCount=0`, `OOMKilled=false`, no SIGSEGV / device-lost / ring-timeout / alloc-failure, no truncation)
> across ~1 500 requests. Task results: **7900 XTX 5 PASS / 3 FAIL** (A3, V2, V3), **B70 5 PASS / 2 FAIL / 1 not
> completed** (T2, V2, V3 failed; A3 not completed). **Every failure is model quality or agent strategy and
> reproduces on `v1.0.0`**: V2 label coverage, V3's load-index misread (`113S`/`T136` for `118S`) plus an asserted
> brand, B70's prose-wrapped T2, and A3's paged-GeoMet-API loop. Throughput improved on the XTX (T1 98.4,
> T2 112.5 t/s decode vs the 80–95 recorded for `v1.0.0`). **Gate note:** the letter of the stable rule ("both
> cards pass") was **not** met and this run did **not** produce a passing A3 on either card (v1.0.0 had a B70 A3
> pass at 258.6 cm); promotion was taken on an explicit human decision, on the recorded basis that model-quality
> and agent-strategy failures do not gate and that no backend fault exists in this image. Report:
> [`benchmark/runs/server-m26.3-v1.1.1-20261204-1005/REPORT.md`](../benchmark/runs/server-m26.3-v1.1.1-20261204-1005/REPORT.md).
> Also recorded there: a user-suspected GPU-contention check that **disproved contention** — two independent T1
> runs gave 44.1 / 43.5 t/s on a cleared card, while a depth sweep gave 33.3 t/s @4.7 k, **9.1 t/s @33 k**,
> 4.6 t/s @38 k, reproducing this file's own 9.5 t/s @32 k for the SYCL-parity block.

> **2026-11-13 — `v1.0.0` verified on both targets on the current image.** 7900 XTX: full battery on the §4 block
> (KV 3328.00 MiB, draft 774.71 + 208.00 MiB, 676 MiB free after load), 0 backend faults, 5 PASS / 3 FAIL
> (A3, V2, V3). B70: full battery on the SYCL-parity block (KV 4352.00 MiB, draft 1718.71 + 272.00 MiB, `n_max=3`),
> 0 backend faults, 5 PASS / 3 FAIL (T2, V2, V3). **Neither §2 nor §4 changed as a result** — both goldens were read
> back value-for-value from the running servers.

> **2026-11-04 — B70 verified on the SYCL-parity block (`0.9.0-dev`, commit `cd959ba`, Mesa 26.2.6).**
> Full battery on the corrected §4 block: **0 crashes, 0 OOM, 0 kernel GPU faults, `RestartCount=0`**,
> self-allocation 28 208 MiB of 32 656 (golden's recorded 28 188 — within 19 MiB), all §2 values read
> back live (`KV 4352.00 MiB` = q8_0/q8_0, draft `1718.71 MiB` + `272.00 MiB` KV, `flash_attn enabled`,
> `cache_k=q8_0 cache_v=q8_0`, `n_max=3`, projector on `Vulkan0`). Task results: T1/A2/A3/V1 PASS,
> **T2** (prose-wrapped SVG), **A1** (1 false-positive Medium of 12), **V2** (invented labels),
> **V3** (`T113` vs `118S`) FAIL — all model-quality, all reproducing on earlier builds.
>
> ⚠️ **The SYCL-parity block costs depth decode on Vulkan — measured, not assumed.** Three-arm
> `depth_scan.py` A/B on this image, 96 generated tokens per point:
>
> | arm | KV | draft | 1 K | 16 K | 32 K | prefill 1K/16K/32K |
> |---|---|---|---|---|---|---|
> | **§4 as written** | `q8_0` | Q8_0 | 37.0 | **18.1** | **9.5** | 595 / 355 / 183 |
> | only KV differs | `f16` | Q8_0 | 41.7 | **33.9** | **21.5** | 606 / 351 / 179 |
> | previous Vulkan block | `f16` | Q4_0 | 43.8 | 36.2 | 26.5 | 601 / 352 / 179 |
>
> **`q8_0` KV costs ~47 % decode at 16 K and ~56 % at 32 K versus `f16`, with no prefill difference**;
> the Q8_0 draft module costs a further 6–19 % at depth. This is the Vulkan decode attention path
> paying a per-token dequant cost that scales with context — the same class of effect §5 records for
> low-precision KV on the XTX.
>
> **This is a deliberate trade, and it should stay deliberate:** `q8_0` is kept because the B70's
> production path is SYCL and dual-target validation is only useful if the Vulkan card runs the
> config production runs (§2.1). **If the B70 Vulkan route were ever promoted to serving, `f16` KV is
> the right choice for it** — take the ~2–2.5× depth decode back. Do not switch without recording
> which of the two the numbers in a report describe.

> **2026-10-16 dual-target promotion (`:v0.7.0`, digest `e4c6b1d0…`).** Both cards completed the
> battery on `0.7.0-dev` with **zero backend faults**. Failures were all **model-quality** and all
> reproduce on `v0.6.0`: V2 invented labels on both cards; V3 read `113S` for `118S` and asserted a
> brand the ground truth says is unreadable; A2 claimed no GPU on the B70; A3 mis-delivered an
> otherwise-correct figure. **T1 failed once in six XTX attempts** on an identical config —
> re-tested deliberately, confirming sampling variance rather than a card defect.
> **No golden value in §2/§4 changed**: both cards' configs were verified live via `/props` and the
> loader's device/offload state.
>
> **`:latest` was also moved to this digest on 2026-10-16.** It had drifted two versions behind —
> still a **2026-09-24** build running llama.cpp **`0.5.0-dev`**, i.e. *older than `:v0.6.0`* — because
> no CI workflow writes `:latest` (the `build-*`/`promote-*` workflows manage `server-*`, `:server-dev`
> and `:stable` only). It is a real reference: `deploy/stack6-llm_backends-v26-pregolden.yml` pins the
> `xtx-vulkan` service to `:latest`, though the current `v27-golden` file pins `:v0.6.0` instead.
> `:latest`, `:stable` and `:v0.7.0` now all resolve to `e4c6b1d0…`.
>
> Full report:
> [`benchmark/runs/server-m26.2-v0.7.0-20261015-2252/REPORT.md`](../benchmark/runs/server-m26.2-v0.7.0-20261015-2252/REPORT.md).

> **B70 recommendation is now under revision (2026-09-23).** The "~8x collapse" that
> justified *"use SYCL, not Vulkan, on this card"* no longer reproduces on b11117.
> Decode at 64 K is 24 t/s, versus **4.5 t/s** on both b11064 and b10883. This does
> **not** automatically reverse the recommendation — the XTX still holds 74.8 t/s at
> ~75 K on the same image, and no-draft MTP behaviour at depth was not retested — but
> the B70-on-Vulkan pairing should be **re-evaluated rather than assumed dead**.

> **Fixed 2026-09-22:** vision (V1-V3) now runs on the B70. The `--mmproj` omission
> in the B70 block in §4 was corrected on 2026-09-20 and confirmed working by the
> b11117 run — the b11064 run had recorded V1-V3 as N/A (`image input is not
> supported`) on this card.
>
> **Open config asymmetry:** the XTX block pins `--parallel 1`, while the B70 block
> has no `--parallel`, so the B70 starts with
> `n_parallel = 4, kv_unified = true` → `n_slots = 4`. This is unintended and means
> the two cards are not run under the same slot policy. Throughput is not directly
> distorted (the harness is sequential), but a strict cross-card comparison inherits
> the caveat. State the B70's intent explicitly in §4.

### ⚠️ B70 recommendation: still SYCL, but RE-OPEN for review (2026-09-23)

The original reason for this recommendation was the **deep-context decode collapse**
("unusable as an agent backend at long context"). **On b11117 that collapse no longer
reproduces**: 64 K decode is **24.0 t/s** vs **4.5 t/s** on both b11064 and b10883,
measured with an identical `depth_scan.py` A/B. The paragraph above is therefore
**stale as a factual claim** — the Xe2 FA/GEMM path it said to wait for appears to
have landed for this card.

**The recommendation is retained only as the safe default, not as a measured
conclusion.** What still argues for SYCL:

- the XTX holds **74.8 t/s at ~75 K** on the same image versus the B70's 24 t/s;
- the B70's SYCL route is the established production path with more runtime history;
- MTP behaviour at depth (which inverted on Vulkan in the 2026-09-10 no-draft
  control) was **not** retested in b11117.

**Action:** re-evaluate B70-on-Vulkan with a matched-depth SYCL-vs-Vulkan A/B on the
current image before either retiring or reinstating this recommendation.

Do not promote a Vulkan image on B70 evidence alone.

---

## 7. Verification steps

1. **Record the digest**, not just the tag: `docker inspect <name>` / the repo digest.
   Tags move; a digest is the durable record of what was tested.
2. **Free the card.** Both production containers mount `/dev/dri` as a whole, so the
   other card is exposed even when untouched. Baseline the other container's
   `RestartCount` **before** the run and re-check after.
3. **Read the offload line** in the loader log (`n_gpu_layers`) before trusting any
   number — a silently CPU-offloaded run produces plausible but meaningless timings.
4. **Read free VRAM** from the loader log. A config that merely *loads* is not a
   config that *performs* (§5).
5. Run the full suite (t1-t5 + V1-V3) per the `backend-test-suite` skill, with the
   card-specific half from `xtx-backend-test` or `b70-backend-test`.
6. Restore the production container and verify it actually serves.

---

## 8. Change log

| Date | Change |
|---|---|
| 2026-09-20 | Initial golden record. XTX config taken from the live production container (`xtx-vulkan`); B70 config from `benchmark/configs/b70-mtp3-q4-96k.md` + `b70-f16-96k.md`, marked unverified. |
| 2026-09-20 | **B70 block: added the missing vision flags** (`--mmproj`, `--no-mmproj-offload`, `--image-min-tokens 1024`). They had been absent since the first commit — a transcription omission, not a design choice (see §4 note). |
| 2026-09-20 | **§1/§6 updated after the b11064 dual-target run.** XTX re-verified and promoted to `:server-dev`. B70 marked verified-but-not-recommended: measured ~8x deep-context decode collapse → **use SYCL on the B70**. Version identity expressed as the llama.cpp `b` tag, not `vX.Y`. |
| 2026-09-23 | **§4 rewritten to the `LLAMA_ARG_*` environment-variable form**; `docker-compose.yml` and both `examples/*.sh` now pass **no flags at all**. Added the **version floor**: the six sampling variables need **>= b11078** (commit `e0dff5847`, #27380) and are *silently ignored* on v0.4.1 and older — which includes this repo's own `:v0.4.1` and `:stable` images, both built from llama.cpp `b29c606` (verified by reading the tag). `USE_SAMPLING_FLAGS=1` covers those. |
| 2026-10-06 | **Fixed the draft-KV variable name: `LLAMA_ARG_SPEC_DRAFT_TYPE_K/_V` → `LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K/_V`** (§4), and added a note explaining the flag/env naming mismatch so it is not silently "corrected" back. The old name does not exist upstream and is silently ignored, so a launch built from this file ran the draft KV at its **f16 default** while the doc claimed q4_0 — and on the XTX that is the 24 GB budget this file is tuned against. Confirmed against the image: `grep -aoE 'LLAMA_ARG_SPEC[A-Z_]*' /app/libllama-common.so.0` exposes `…_CACHE_TYPE_K/_V` and **no** `…_TYPE_K/_V`. The same wrong spelling had propagated into the running `xtx-vulkan` container (via the deployed Portainer stack), which was re-applied the same day. **Not a v0.6.0 regression** — checked `v0.5.0`, `b11117`, `b11368`, `v0.6.0` and `llama-vulkan:latest`: all expose only the correct name. Found while validating the sibling SYCL image; see [llama.cpp-sycl-intel-b70#26](https://github.com/snailium/llama.cpp-sycl-intel-b70/issues/26). |
| **2026-10-06** | **XTX golden re-tuned and re-verified (§2, §4, §6).** Two measured edits: **(a)** `LLAMA_ARG_CACHE_TYPE_K` `q4_0 → q8_0` (V left at q4_0), with the draft KV matched to `q8_0/q4_0`; **(b)** the vision projector moved onto the GPU by **removing** `LLAMA_ARG_MMPROJ_OFFLOAD=false` (the flag defaults to enabled). Net VRAM cost **+720 MiB** — q8_0 K costs +1024 MiB, while the draft KV drop from its accidental f16 default to `q8_0/q4_0` reclaims 304 MiB (single MTP layer: 512 → 208 MiB). **Free VRAM after load: 720 MiB** (was 1264 MiB with mmproj on CPU and the old KV). Measured gain from (b), as a clean single-variable A/B: V1 prefill **53.8 → 478.1 t/s (8.9x)**, TTFT **65.6 → 7.38 s (8.9x)**; V2 **101.8 → 559.9 t/s (5.5x)**, TTFT **10.4 → 1.90 s (5.5x)**. Moving the projector to the GPU also makes vision prefill *reportable* at all — under `--no-mmproj-offload` `prompt_n` is 4 and the ratio is meaningless. Verified stable: `exit=0`, `RestartCount=0`, `OOMKilled=false`, 0 crash signatures, `truncated = 0`. ⚠️ **720 MiB is the thinnest margin in this file** — the 2026-10-04 mmproj-on-GPU point had 1828 MiB with q4_0 KV. It clears the ~0.3 GB workable floor with ~2.3x headroom, but re-measure before layering on another VRAM consumer. |
| **2026-10-16** | **`v0.7.0` validated dual-target and PROMOTED to `:stable`, `:v0.7.0` and `:latest`.** Digest `sha256:e4c6b1d0d867c215faf86e4319cc7d7fccd284868cec00c96fb6493e10d56e03` (llama.cpp `0.7.0-dev`, commit `620d222`; Mesa **26.2.3 unchanged** — a llama.cpp-only change from `v0.6.0`). Both cards ran the full battery sequentially; **zero backend faults on either card** (`RestartCount=0`, `OOMKilled=false`, no SIGSEGV / device-lost / ring timeout / truncation, no silently dropped config, no throughput collapse). Both goldens in §2/§4 were confirmed live via `/props` and the loader's device/offload state. **The two `server-m*` goldens are unchanged by this run** — nothing in §2/§4 was edited, because both cards' configs were already correct. XTX free VRAM re-confirmed at **720 MiB**; XTX decode 80–95 t/s, B70 40–54 t/s. Failures were all **model-quality, not backend**: V2 invented labels (both cards), V3 read `113S` for `118S` and asserted an unreadable brand (both cards), A2 claimed no GPU on the B70, and A3 mis-delivered a correct figure. **T1 on the XTX failed 1 time in 6** on an identical config — re-tested explicitly, so it is sampling variance rather than a deterministic defect. All of these reproduce on the outgoing `v0.6.0` image. **`:latest` was repointed at the same digest**, having drifted two versions back to `0.5.0-dev` (2026-09-24, older than `:v0.6.0`) because no workflow writes it. Report: [`benchmark/runs/server-m26.2-v0.7.0-20261015-2252/REPORT.md`](../benchmark/runs/server-m26.2-v0.7.0-20261015-2252/REPORT.md). |
| **2026-11-04** | **B70 block re-synced to the SYCL production golden (§2, §2.1, §4).** Five values had drifted: `CACHE_TYPE_K/_V` `f16 → q8_0`, `FLASH_ATTN` `auto → on`, `SPEC_DRAFT_MODEL` `mtp-…-Q4_0 → mtp-…-Q8_0`, `SPEC_DRAFT_CACHE_TYPE_K/_V` *omitted (→f16)* → `q8_0/q8_0`, and `MMPROJ_OFFLOAD` *omitted* → `true` written explicitly. Root cause: the block was transcribed on 2026-09-20 from `benchmark/configs/b70-*.md` and never re-synced when the SYCL golden moved to q8_0 KV + the Q8_0 MTP module; the `f16` choice was even justified in this file as "the 32 GB card allows a wider KV", but *wider* was never the production setting, so it described a configuration the card does not serve. Found while validating the `server-m26.2-v0.9.0` candidate, where the B70 numbers could not be compared to the card's production baseline because the KV and draft precision differed. **No recorded past result is invalidated** — each was correct *for the config it ran*; they are simply not comparable to SYCL production, and §2.1 now makes that structural. **The q8_0 values were verified on Vulkan in the same run** (see §6). |
| **2026-11-12** | **`v0.9.0` PROMOTED to `:stable`, `:v0.9.0` and `:latest`.** Tested digest `sha256:001928af44af44c0b9b865205864a6bc5690f484039ce21038d23fcf767a2fc9` (llama.cpp `0.9.0-dev`, commit `cd959ba`; **Mesa 26.2.5 → 26.2.6** — a patch bump inside the 26.2 pin, moving together with the llama.cpp bump so the two are confounded in every number below). Both cards ran the full battery sequentially against their golden configs, read back live. **Zero backend faults on either card** (`RestartCount=0`, `OOMKilled=false`, no SIGSEGV / device-lost / ring-timeout / alloc-failure, no kernel GPU events); both production containers restored and verified through the router. Task results: 7900 XTX 5 PASS / 3 FAIL (T2 prose-wrapped, V2 invented labels, V3 `T180` vs `118S`), B70 4 PASS / 4 FAIL (adds A1, one false-positive Medium of 12). **Every T2/V2/V3 failure is model-quality and reproduces on v0.8.0**; A3 improved on both cards (258.6 cm, correct unit, sourced). **Gate note:** the letter of the stable rule ("both cards pass") was **not** met — the promotion was taken on the explicit decision that the **B70 does not gate**, because its production path is SYCL and its Vulkan route is measurably slower there. That is a human policy call, recorded here rather than presented as a technical pass. |
| **2026-11-13** | **`v1.0.0` PROMOTED to `:stable`, `:v1.0.0` and `:latest`.** Tested digest `sha256:1819de69ce5645efce362e64a64e2fabd3340684e5eeb4e45fa7f03f8025e1d0` (llama.cpp `1.0.0-dev`, build 1, commit `b1b770d`; **Mesa 26.2.6 unchanged** — a single-variable llama.cpp change, cleaner than the v0.9.0 run where a Mesa 26.2.5→26.2.6 bump rode along). Both cards ran the full battery sequentially against their §2/§4 goldens, read back live (`/props` + loader): ctx 131072, `n_slots=1`, `flash_attn enabled`, 65/65 layers, mmproj on `Vulkan0`, XTX free VRAM 676 MiB. **Zero backend faults on either card** (`RestartCount=0`, `OOMKilled=false`, no SIGSEGV / device-lost / ring-timeout / alloc-failure / kernel GPU event, no truncation). Task results: **7900 XTX 5 PASS / 3 FAIL** (A3, V2, V3), **B70 5 PASS / 3 FAIL** (T2, V2, V3). **Every failure is model quality, not backend**: V2/V3 reproduce across earlier images (invented labels; load index `T136`/`T183` vs `118S`; brand asserted that the photo does not show); T2 is prose-wrapped on the B70 and clean on the XTX this run (sampling variance — the XTX failed T2 on v0.9.0); the XTX A3 queried station **6106003 (Kanata)**, whose window records carry null `TOTAL_SNOW`, and wrongly concluded the source was empty, while the B70 queried **6106001 (OTTAWA INTL A)** and returned **258.6 cm**, reproducing the independently verified #30 value. **Gate note:** the letter of the stable rule ("both cards pass") was **not** met; promotion was taken on the explicit v0.9.0 precedent — model-quality failures do not gate, and the B70's Vulkan route is non-gating because the card's production path is SYCL. Production `xtx-vulkan` was repointed from `:latest` to **`:v1.0.0`** in the `llm_backends` stack (file version 33) and verified end-to-end through SMG (both workers `ready`, routed completion OK). Also recorded for the procedure: a `b70-sycl` **exit-0 restart does not increment `RestartCount`**, so that check misses a clean stop/start. |
| **2026-12-17** | **`v1.2.0` PROMOTED to `:stable`, `:v1.2.0` and `:latest`.** Tested digest `sha256:5d1f3bf344f5746bff2136a61b71c5355b1e0c5b4d7adec20f54ea5b0e71e496` (llama.cpp `1.2.0-dev`, build 1, `7b923e6`; **Mesa 26.3.1~kisak3~r unchanged** from `:v1.1.1` — llama.cpp-only change). Both cards ran the full battery sequentially against their §2/§4 goldens, read back live (`/props` + loader): **zero backend faults** (`RestartCount=0`, `OOMKilled=false`, no SIGSEGV / device-lost / ring-timeout / alloc-failure / truncation, kernel log clean). 7900 XTX **5 PASS / 3 FAIL**, B70 **5 PASS / 3 FAIL** (both: A3, V2, V3). Failures are model-quality/agent-strategy: A3 reported the ECCC `TOTAL_SNOW` sum in **mm** though the field is **cm** (259.0 cm XTX, 258.6 cm B70), V2 missed labels and invented some, V3 missed `118S` and asserted an unreadable brand. **Gate note:** the letter of the stable rule ("both cards pass") was not met; the promote was an **explicit human decision** recorded as such, following the `v0.9.0`/`v1.0.0`/`v1.1.1` precedent. `:v1.1.1` (`aed8cdd8…`) is untouched as the rollback point. Report: [`benchmark/runs/server-m26.3-v1.2.0-20261216-2119/REPORT.md`](../benchmark/runs/server-m26.3-v1.2.0-20261216-2119/REPORT.md). |

| **2026-12-27** | **Dev build `b13719` PROMOTED to `:server-dev` and `:latest`.** Tested digest `sha256:a7f4234bbfab9ba071e062dd747f127e71bb698a15f6b9cec6540f5db466029f` (`server-dev-m26.3-b13719-20261226-0510`, llama.cpp `b13719` = v1.2.0+351, Mesa 26.3). 7900 XTX only: **6/8 PASS** (T1/T2/A1/A2/V1/V2 pass; A3 FAIL — honest "no total" answer after choosing STN_ID 4337 whose ECCC fields are null (correct key 49568); V3 FAIL — `118S` not read, brand asserted BRIDGESTONE DUELER H/P where truth is unreadable). Zero backend faults (274 requests, 0 crash sigs, max prompt 83,984). `:server-dev`, `:latest` and the candidate tag all verified to resolve to the tested digest; `:stable` / `:v1.2.0` deliberately left at v1.2.0. Archive: [`benchmark/server-dev-m26.3-b13719-20261226-0510/REPORT.md`](../benchmark/server-dev-m26.3-b13719-20261226-0510/REPORT.md). |
| **2027-01-01** | **`v1.3.0` PROMOTED to `:stable` and `:v1.3.0`.** Tested digest `sha256:5aebc10d92ea55e29f5f87a072e966e658ef3818ba14b0e5dd1c7f98d9e5dd55` (`server-m26.3-v1.3.0-20261231-1926`, image created 2026-12-31T19:38Z; llama.cpp `1.3.0-dev` build 1 `f1abd29`; **Mesa 26.3.1~kisak3~r unchanged** — llama.cpp-only change). Both cards ran the full battery sequentially against their §2/§4 goldens, read back live: **zero backend faults** (`RestartCount=0`, `OOMKilled=false`, no SIGSEGV / device-lost / ring-timeout / alloc-failure / kernel GPU event, 0 E lines). 7900 XTX **5 PASS / 3 FAIL** (T2 prose-wrapped SVG, V2 five labels + invented labels, V3 missed `118S` and asserted unreadable brand), B70 **5 PASS / 3 FAIL** (A3 unit error — Open-Meteo `snowfall_sum` is **cm**, 163.7 cm reported as 16.4 cm; V2 labels, V3 missed `118S` and asserted unreadable brand). XTX A3 passed: **280.7 cm** from ECCC station 6106001 with monthly Sum rows re-checked; XTX max prompt 97,001 tokens completed without a wedge; XTX free VRAM 1441 MiB, B70 loader leaves 5158 MiB. B70 production `strata-b70-sycl` was stopped for the test and restored/verified afterwards. **Gate note:** the letter of the stable rule ("both cards pass") was not met; the promote was an **explicit human decision** following the `v0.9.0`/`v1.0.0`/`v1.1.1`/`v1.2.0` precedent. `:v1.2.0` (`5d1f3bf3…`) is untouched as the rollback point; `:latest`/`:server-dev` remain on `b13719`. Report: [`benchmark/runs/server-m26.3-v1.3.0-20261231-1926/REPORT.md`](../benchmark/runs/server-m26.3-v1.3.0-20261231-1926/REPORT.md). |
