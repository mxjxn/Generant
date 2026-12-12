# Flagship wavetable synth device — design plan

Status: PLAN ONLY (no implementation in this document).  
Audience: Max (SuperCollider fluency assumed).  
Goal: Add a dedicated rack instrument in the spirit of NI Massive / Arturia Pigments — wavetable oscillators with position morphing, multiple engines, strong filters, deep modulation (LFOs, envelopes, macros, mod matrix), and built-in FX — without overloading the existing `keys` / `fmMode` multiplex.

---

## Executive summary

Generant already proves the hardest audio pieces in production: **VOsc-based band-limited wavetables** (`sc/wavetable.scd` → `rackWavetable`), **project-owned wavetable assets** (`studio.wavetables` + `shared/wavetable.mjs`), and a **per-voice internal mod matrix** pattern (`rackFM` with eight assignable slots reading rack CV buses). Rack CV, however, is **device-global** (control buses), not per-voice.

The flagship device should be a **new instrument type** (working name: **`wt`** / display name **Wavetable Synth**), not `fmMode=5` on `keys`, to keep presets, tracker FX maps, rear-panel sockets, and UI from growing another dimension on Four FM.

Audio runs in **SuperSonic 0.88.0** with generous engine options already set in `public/audio.mjs` (`numBuffers: 8192`, `numAudioBusChannels: 512`, `realTimeMemorySize: 131072`). UGens used elsewhere in the repo (`VOsc`, `MoogFF`, `GVerb`, `GrainBuf`, `FreeVerb2`, etc.) load today; unsupported classes are mainly UI, disk, network, and analysis UGens per [SuperSonic SCSYNTH_DIFFERENCES.md](https://github.com/samaaron/supersonic/blob/main/docs/SCSYNTH_DIFFERENCES.md).

---

## 1. How devices work today (end-to-end)

### 1.1 Layer map

| Layer | Role | Key files |
|-------|------|-----------|
| SynthDef source | Voice audio graph, compiled to `.scsyndef` | `sc/*.scd`, `npm run compile` → `sc/compile.scd` |
| Shipped defs | Loaded at boot via `loadSynthDef` | `public/synthdefs/*.scsyndef` |
| Parameter schema | `[min, max, default]`, labels, validation | `shared/model.mjs` (`specs`), `shared/fm.mjs`, `shared/devices.mjs` |
| Device instances | Per-rack identity, params, presets, `wavetableId`, etc. | `project.studio.devices[]` via `shared/studio.mjs` |
| Routing | Audio inserts on channels; CV 0..1 + cable depth | `shared/model.mjs` `connect()`, `shared/devices.mjs` `cvBus` / `cvRoute` |
| Engine graph | Groups, mixer, FX nodes, control synths, buffer sync | `public/audio.mjs` `syncGraph`, `update` |
| Sequencing / voices | One `s_new` per note, gate off at note end | `public/scheduler.mjs` `voice()` |
| UI | Rack unit shadow DOM → `workshop()` per device | `public/rack-stack.mjs`, `public/workshop.mjs`, mode panels (`fm-panel`, `wave-panel`, …) |
| Presets | Device-local bank, program slots 0–127 | `shared/presets.mjs`, `public/fm-patches.mjs` (keys only today) |
| Project file | `.rack.json` versions 1–3, `upgrade()` migrations | `shared/model.mjs` |

### 1.2 Polyphony and voice allocation

- **Model:** Standard SuperCollider — **one synth node per note** (no shared voice pool in JS).
- **Spawn path:** `scheduler.mjs` → `/s_new` with `synthName(params)` into the device’s mixer group (`engineLayout`: keys-like devices use group `101` or `300+i`).
- **Release:** Scheduler sends `gate=0` at note-off; amp env uses `doneAction: 2` on wavetable/FM/cloud/VCO defs.
- **Ties / carried notes:** Scheduler extends `gateAt` for tied columns; separate gate bus `cvBus(id,'gate')+1000` tracks “seq gate” for companion visuals.
- **Practical poly limit:** Not codified in Generant; bounded by SuperSonic RT memory and CPU. Engine boots with `realTimeMemorySize: 131072` (128 MB pool in KB units per SuperSonic docs). Complex defs (FM feedback, many matrix reads) scale worse than a lean wavetable voice.

### 1.3 The `keys` instrument multiplex (`fmMode`)

`shared/fm.mjs` maps `fmMode` → synthdef:

| fmMode | SynthDef | UI |
|--------|----------|-----|
| 0 | `rackGlass` | Glass-style macros |
| 1 | `rackFM` | Full FM panel + 8-slot CV matrix |
| 2 | `rackWavetable` | Envelope wavetable (`wave-panel`) |
| 3 | `rackCloud` | Granular (`device-panel`) |
| 4 | `rackVCO` | Classic osc (`device-panel`) |

Envelope Wavetable is **not** a separate type: it is `type: 'keys'`, `fmMode: 2`, plus `device.wavetableId` pointing at `studio.wavetables[]`.

### 1.4 Presets and programs

- Stored on **keys** devices: `device.presets[]`, `device.programs{ slot → presetId }`.
- Validation ties preset params to `specs.keys.params` and `validateFM`.
- Tracker **PR** FX recalls presets but requires **same `fmMode`** (`shared/presets.mjs`, `shared/tracker.mjs`).
- Factory FM patches live in `studio.fmPatches` (`factoryPatches()`).

### 1.5 Project model and migrations

- `version` 1 → legacy flat `params.keys`; `upgrade()` calls `initializeStudio`, bumps to 2, then song init to 3.
- `studio.wavetables` validated by `validateWavetables` (max **16** assets, **2 frames** each, breakpoint editor format).
- Device addition rules: `validateStudio` allows extra instances of `keys`, `kit`, `clip`, `shaper`, `osc`, and `extraSpecs` tools — **not** arbitrary new type strings without updating the allowlist.

### 1.6 `LAYOUT_PROPOSAL.md` (UI context)

- Sequencer remains home; rack is synthesis/patching.
- **Option A** (recommended there): bottom **device dock** with bank strip, preset recall, optional real panel — aligns with putting **performance macros** on a dock without moving sequencing onto the device.
- For this synth: plan UI as **rack unit front panel** first (like FM panel density); dock Phase A1 can mirror **macro knobs + bank strip** later without blocking audio work.

---

## 2. Existing wavetable system

### 2.1 Asset format (`shared/wavetable.mjs`)

- **`WAVE_SIZE`:** 1024 samples per rendered frame.
- **Authoring:** Two frames (`frames[0]`, `frames[1]`) of 3–16 breakpoints with curve parameter; `sampleFrame()` interpolates.
- **Anti-aliasing:** FFT `bandlimit()` per mip level; **10 levels** (`WAVE_LEVELS`), harmonics `min(511, 512 >> level)`.
- **VOsc encoding:** `asWavetable()` packs adjacent samples for `VOsc.ar`.
- **Bank layout:** For each mip, buffers `[A, B, B]` → **30 buffers per asset** (`WAVE_STRIDE = WAVE_LEVELS * 3`).
- **Buffer IDs:** `WAVE_BASE (4096) + assetIndex * WAVE_STRIDE + n`; uploaded in `audio.mjs` `syncWavetables()`.

### 2.2 Synthdef morphing (`sc/wavetable.scd`)

- **Position:** `wavePosition` + shape env (`mod*waveEnv`) + optional rack CV (`waveCV`, `waveDepth`, `waveConnected`).
- **Mip selection:** `mip = (hz * 512 / (SR * 0.45)).max(1).log2.ceil.clip(0, 9)` → `VOsc.ar(buf + mip*3 + pos, hz)` with **stereo detune** via `Balance2`.
- **Limits vs Pigments/Massive:**
  - Only **two shapes** per asset, not 256-frame wavetables.
  - **Single** oscillator path (dual detune), no multi-osc mixer.
  - **No** internal mod matrix beyond shape env + one CV input.
  - Filter is a single `RLPF`, no drive/mode ladder inside the voice.

### 2.3 Tests

- `tests/wavetable.test.mjs` — DSP bank shape, validation, undo.
- `tests/wavetable-ui.mjs` / `tests/wavetable-desktop.mjs` — editor + rack instrument flow.

---

## 3. CV routing and modulation scope

### 3.1 Rack CV (rear panel)

- **Contract:** CV stored as **0..1** on **control buses**; bipolar via depth on destination (`docs/instruments.md`).
- **Bus assignment:** `cvBus(p, deviceId, port)` → `128 + deviceIndex*2` (+1 for gate port); **motion** uses bus `0`.
- **Processors:** Global control-rate synths on group `190` (`rackLFO`, `rackEnvelope`, `rackCVMath`, …) write buses; instruments **read** via `In.kr(bus)` inside each voice.
- **Cycles:** `controlOrder()` DFS rejects feedback without delay.

### 3.2 Per-voice vs per-device

| Mechanism | Scope | Evidence |
|-----------|--------|----------|
| Rack CV cable → `In.kr` | **Per-device** (all voices see same bus value) | `rackFM` slots, `rackCloud`/`rackVCO` `cv.("filter")`, wavetable `waveCV` |
| `Rand(0,1)` mod source in FM matrix | **Per-voice** | `rackFM` `cvN Source` index 7 |
| Operator / mod / pitch envelopes | **Per-voice** | `EnvGen.kr(..., gate)` inside voice |
| Velocity | **Per-voice** | `velocity.kr` |
| Seq gate bus `+1000` | **Per-device** “any voice sounding” | `scheduler.mjs` periodic `/c_set` |
| Tracker/automation | **Per-device** param trajectories | `effectiveParams()` at note spawn (values fixed for note life unless we add `/n_set` automation — not done today) |

**Implication:** Pigments-style LFO-per-voice or MPE-style per-note filter CV **cannot** be done with rack CV alone; the **internal mod matrix must live in the SynthDef** (like `rackFM`), optionally fed by a **small set of rack CV buses** as macro offsets.

---

## 4. SuperSonic constraints and evidence

### 4.1 Generant configuration (`public/audio.mjs`)

```javascript
scsynthOptions: {
  numBuffers: 8192,
  numAudioBusChannels: 512,
  maxWireBufs: 128,
  realTimeMemorySize: 131072,
}
```

SuperSonic defaults (package docs): `numBuffers` 1024, `realTimeMemorySize` 8192 KB — Generant already raises these.

### 4.2 UGens — what we know works here

Compiled defs in repo already use:

- **Wavetable:** `VOsc` (`sc/wavetable.scd`) — shipped as `public/synthdefs/rackWavetable.scsyndef`.
- **Filters:** `RLPF`, `RHPF`, `BPF`, `BRF`, `MoogFF` (`sc/library.scd` `rackFilter`).
- **FX-ish:** `FreeVerb2`, `GVerb`, `DelayC`, `BAllPass` (phaser).
- **Granular:** `GrainBuf` (`rackCloud`).
- **Oscillators:** `SinOsc`, `Saw`, `Pulse`, `VarSaw`, `PinkNoise`, `PlayBuf`, etc.

SuperSonic docs state **standard oscillators and filters** work; explicit unsupported list is UI/disk/network/analysis UGens — **not** `VOsc`. No separate “sc3-plugins missing” list: if a UGen fails at `loadSynthDef`, SuperSonic returns `/fail` (documented behavior).

**Not used in Generant today:** `VOsc3`, `Shaper`, `Osc` (table) — need compile-time verification in milestone 0.

### 4.3 Buffers and memory

| Resource | Budget note |
|----------|-------------|
| Wavetable buffers | 16 assets × 30 buffers × 2048 frames mono ≈ **480 buffer slots** (well under 8192) |
| `loadSample` / drum buffers | Compete for same pool; `maxBufferMemory` default 256 MB client-side |
| RT memory | Each voice allocates UGen graph; heavy matrix + multiple `VOsc` + FX inside voice → fewer max voices |
| `bufLength` | Fixed **128** samples (Web Audio) — affects control-rate lag, not table size |

### 4.4 Workarounds

- **No disk in WASM:** All tables via `/b_alloc` + `/b_setn` (current path) or `loadSample`.
- **No Mouse/Key UGens:** Macros from UI → `/n_set` or control buses.
- **Zombie synth prevention:** SuperSonic frees all-dead synths on RT OOM — watch for `/fail` during development (`audio.mjs` logs `in:html` errors).

---

## 5. Proposed architecture — `wt` device

### 5.1 Identity

- **`type`:** `wt` (add to `validateStudio` allowlist alongside `kit`, `clip`).
- **Factory:** `addWt(p)` mirroring `addKit` / `addClip` (track + clip + channel).
- **SynthDef:** `rackWt` (name TBD) — single polyphonic voice; **do not** reuse `rackWavetable` so envelope-table presets stay stable.

### 5.2 Voice signal flow (target)

```
┌─────────────────────────────────────────────────────────────────┐
│  Per voice (rackWt)                                              │
│  Mod matrix (kr/ar) → osc A/B/C position, pitch, level, cutoff…   │
│       ↑ LFO1/2, Env1–4, Macro1–8, Vel, Key, Random, RackCV…    │
│  Osc ×3: VOsc (wavetable A/B/C) → mixer → optional wavefolder    │
│  Pre-filter drive → Multimode filter (LP/HP/BP/Notch/Ladder)     │
│  Amp ADSR → built-in FX chain (chorus / delay / reverb slot)    │
│  → Out.ar(device bus)                                            │
└─────────────────────────────────────────────────────────────────┘
```

MVP collapses to **one VOsc**, one filter, amp env, **one LFO**, **4 matrix slots**.

### 5.3 Modulation implementation (decision)

**Recommended: hybrid (match Four FM).**

1. **Internal mod matrix (primary)** — Implemented in scsynth like `rackFM`:
   - Slots: `targetIndex`, `sourceIndex`, `depth`, `bipolar`, `smooth`.
   - Sources: built-in LFOs/envs/macros, velocity, key tracking, `Rand` per voice, optional **“rack CV”** source reading `In.kr(macroBus)`.
   - `modulate(key)` helper with caching for CPU.

2. **Rack CV rear sockets (secondary)** — 2–4 **macro inputs** (`macro1`..`macro4`) that only add to macro values or specific matrix sources, **not** one socket per destination (socket count explosion).

3. **Avoid:** Pure JS matrix updating `/n_set` per block — too slow and loses per-voice `Rand`/envelopes.

| Approach | Pros | Cons |
|----------|------|------|
| Internal matrix only | Richest per-voice; MPE-ready later | Large SynthDef; harder to debug |
| Rack CV only | Visible patching | Global LFO sweeps all voices |
| Hybrid | Performance macros + studio LFOs on macros | Two mental models |

**Per-note automation:** Keep current Generant behavior (params sampled at note on). Optional later: `/n_set` from scheduler for long slides.

### 5.4 Built-in FX

Two tiers:

- **MVP:** Use existing insert FX on the mixer channel (user adds `filter`/`delay`/`reverb`) — zero voice CPU.
- **Flagship:** Light **serial FX inside `rackWt`** (e.g. one `rackChorus`-style + one `FreeVerb2` wet/dry) controlled by params — matches Pigments “FX page” but duplicates insert path; pick based on Max’s preference (see open questions).

---

## 6. Parameter list and UI layout

### 6.1 Conventions (match existing devices)

- Device boundary: normalized params as in `specs.*.params` `[lo, hi, default]`.
- Discrete modes: integer switches (`fmDiscrete` pattern in `shared/fm.mjs`).
- Rack panel sections: use `fm-layout` / `fm-matrix` CSS patterns from `public/fm-panel.mjs`.
- **Bank strip:** `bankStrip()` on rack unit header (`public/bank-strip.mjs`) when device has bank lanes.

### 6.2 Proposed panel layout (rack front)

```
┌──────────────────────────────────────────────────────────────┐
│ [Preset strip: program 00–7F, save, init]  [Bank strip]        │
├──────────────────────────────────────────────────────────────┤
│ OSC 1 │ Wt select │ Position │ Pitch │ Level │ Pan │ Detune  │
│ OSC 2 │ (same, collapsed in MVP)                             │
│ OSC 3 │ (flagship)                                             │
├──────────────────────────────────────────────────────────────┤
│ FILTER │ Mode │ Cutoff │ Res │ Drive │ Key track │ Env amt    │
├──────────────────────────────────────────────────────────────┤
│ AMP │ A D S R │ Gain │ Vel sens                             │
├──────────────────────────────────────────────────────────────┤
│ MOD │ LFO1 │ LFO2 │ Env3/4 (tabs) │ 8 Macros (compact)       │
├──────────────────────────────────────────────────────────────┤
│ MATRIX │ source ↓ / destination → (grid like fm-panel)       │
│         + "Add assignment" up to N slots                     │
├──────────────────────────────────────────────────────────────┤
│ FX │ Chorus │ Delay │ Reverb │ Mix (if internal FX enabled)   │
└──────────────────────────────────────────────────────────────┘
```

**Rear panel sockets (MVP):** `audio out`, `gate` out (optional), CV in: `macro1`..`macro4`, `filter`, `amp` (reuse `devices.mjs` pattern from cloud/VCO depth).

### 6.3 Parameter schema home

- New module: **`shared/wt.mjs`** — `wtParams`, `wtLabels`, `wtTargets`, `validateWt`, `synthParams(p, id, params)`, `factoryWtPatches()`.
- Register in **`shared/model.mjs`:** `specs.wt`.
- **Do not** extend `fmParams` / `fmMode` further.

---

## 7. Wavetable sourcing

### 7.1 Short term — reuse + extend assets

| Source | Plan |
|--------|------|
| **Existing envelope tables** | `wt` device references `studio.wavetables[].id` like fmMode 2 |
| **Built-in factory tables** | Ship `studio.wtTables` or embed defaults in `shared/wt-tables.mjs` (sine→saw, PWM, metallic, vocal formants) |
| **Editor** | Phase 1: reuse Samples workspace; Phase 2: multi-frame timeline |

### 7.2 Multi-frame wavetables (flagship)

Extend asset format (version 2):

- `frames: Float32Array[]` or compact `frameCount` + shared breakpoints.
- Bank builder: for each mip, emit **one** `asWavetable` buffer per frame OR pack contiguously and use `BufRd` + interpolation (evaluate CPU).
- **Position:** `pos * (frameCount - 1)` into `VOsc` buffer set — may require **`VOsc3`** or multi-buffer crossfade; **compile test required** in milestone 0.

### 7.3 Import

- **WAV single-cycle:** Detect period or fixed 2048/1024 length → `bandlimit` mip chain → project asset.
- **Serum / Vital / .wav tables:** Defer until format research; document as open question.
- **Anti-aliasing:** Keep FFT mip chain (`bandlimit`); optional **minimum mip from note frequency** as now.

### 7.4 Buffer budget

- Flagship 256-frame × 10 mip × asset count must fit `numBuffers`; if exceeded, **stream** only active table + LRU free (engine enhancement).

---

## 8. Presets and project model

### 8.1 Device fields

```json
{
  "id": "wt-…",
  "type": "wt",
  "name": "Wavetable Synth",
  "wavetableId": "wave-…",
  "params": { … },
  "presets": [ { "id", "name", "params" } ],
  "programs": { "0": "preset-uuid" }
}
```

Optional: `osc2WavetableId`, `osc3WavetableId` for multi-table (flagship).

### 8.2 Preset rules

- Generalize `shared/presets.mjs` to accept `d.type === 'wt'` with `validateWt`.
- Tracker **PR** FX: extend `deviceFx` / `mapping` for `wt` type.
- **`studio.wtPatches`:** Optional factory library like `fmPatches`.

### 8.3 Migrations

- No `version` bump required if new type is additive.
- `upgrade()`: none for old projects.
- If wavetable asset `version: 2` (multi-frame): `upgradeWavetableAsset()` in `shared/wavetable.mjs` duplicating frame 1 from frame 0.

---

## 9. Phased milestones

### Milestone 0 — SuperCollider / SuperSonic spike (Max-friendly)

**Goal:** De-risk UGen set and voice CPU.

| Action | Files |
|--------|-------|
| Compile test defs | `sc/wt-spike.scd` (VOsc, VOsc3, Shaper, MoogFF, 8-slot matrix) |
| Load in browser test harness | `tests/wt-synthdef.test.mjs` (boot SuperSonic, `loadSynthDef`, `/s_new`, measure `/fail`) |

**Tests:** Assert zero `/fail` for `rackWt` spike; document max simultaneous voices @ 48 kHz.

---

### Milestone 1 — MVP device

**Scope:** 1 osc (VOsc), `RLPF`, amp ADSR, 1 LFO, **4 mod matrix slots**, one wavetable asset, presets, rack + track.

| Add/change | Files |
|------------|-------|
| SynthDef | `sc/wt.scd` → `rackWt.scsyndef` |
| Schema | `shared/wt.mjs`, `specs.wt` in `shared/model.mjs` |
| Studio | `addWt()` in `shared/studio.mjs`, allowlist `wt` in `validateStudio` |
| Engine | `synthName` / `syncGraph` / `keyboardNoteOn` paths in `public/audio.mjs`, `public/scheduler.mjs` |
| UI | `public/wt-panel.mjs`; wire `public/workshop.mjs` + `public/rack-stack.mjs` |
| Menu | `public/studio-shell.mjs` “Wavetable Synth” |
| Presets | Extend `shared/presets.mjs`, `public/fm-patches.mjs` or `wt-patches.mjs` |
| Docs | `docs/instruments.md` one paragraph |

**Tests:**

- `tests/wt.test.mjs` — param validation, preset roundtrip, `upgrade()` on project with `wt`
- `tests/wt-ui.mjs` — add device, tweak matrix, play note (if CI allows)
- Extend `tests/model.test.mjs` if new global validation

---

### Milestone 2 — Filter + second LFO + 8 matrix slots

**Scope:** Multimode filter (reuse `rackFilter` modes), keytrack, second LFO, eight slots (parity with FM), rear macro CV.

| Files | `sc/wt.scd`, `shared/wt.mjs`, `public/wt-panel.mjs`, `shared/devices.mjs` inputs |

**Tests:** Matrix routing unit tests in `tests/wt.test.mjs` (depth specs); desktop audio test for filter CV.

---

### Milestone 3 — Multi-oscillator + wavetable format v2

**Scope:** 3 VOsc mix; extended `studio.wavetables` or per-osc table IDs; improved Samples UI for frame strips.

| Files | `shared/wavetable.mjs`, `public/samples.mjs`, `sc/wt.scd`, `audio.mjs` sync |

**Tests:** `tests/wavetable.test.mjs` extensions for multi-frame banks; buffer count assertions.

---

### Milestone 4 — Built-in FX + macro performance

**Scope:** Internal chorus/delay/reverb params OR dedicated FX page; map macros to tracker FX; bank strip integration per `LAYOUT_PROPOSAL.md` Option A1.

| Files | `sc/wt.scd`, `shared/tracker.mjs` `fxMaps.wt`, optional dock in `public/app.mjs` |

**Tests:** `tests/tracker.test.mjs` for FX hex map; performance script listing voice count.

---

### Milestone 5 — Pigments / Massive depth (stretch)

- Combiner / noise osc / ring mod
- MPE per-note pitch bend → matrix source
- Wavetable import pack + factory sound bank
- Optional split **Oscillator** vs **Routing** tabs

---

## 10. Open questions for Max

1. **Device identity:** OK with new type `wt` vs extending `keys` with `fmMode=5`?
2. **Built-in FX:** Inside `rackWt` voice, or encourage mixer inserts only for MVP?
3. **Wavetable format:** Is two-frame morph + editor sufficient for MVP, or is **256-frame scan** required before ship?
4. **VOsc3 / BufRd:** Preference for table playback if `VOsc` position semantics are too limiting?
5. **Multi-table:** One asset with many frames vs three independent `wavetableId` per osc?
6. **Presets:** Migrate/copy Envelope Wavetable (`fmMode 2`) presets into `wt`, or keep legacy path forever?
7. **Mod matrix size:** 8 slots (FM parity) or 16+ (Massive-like) given RT memory?
8. **Rack CV:** Four macro sockets enough, or full destination-per-socket like FM’s `cv1`..`cv8`?
9. **Voice stealing / max poly:** Should Generant enforce a poly cap per device in the scheduler?
10. **Licensing / factory content:** Ship factory wavetables in-repo (like demo samples) or user-only?
11. **SuperCollider authoring:** Will Max own the `sc/wt.scd` graph with minimal JS glue, or split ownership?
12. **Tracker scope:** Full param FX hex map on day one, or macros + PR only initially?

---

## 11. References (in-repo)

- Voice allocation: `public/scheduler.mjs` (`voice`, `voices[]`)
- Wavetable DSP: `shared/wavetable.mjs`, `sc/wavetable.scd`
- FM mod matrix pattern: `sc/fm.scd` lines 128–135
- CV buses: `shared/devices.mjs` (`cvBus`, `cvRoute`, `routingParams`)
- Engine limits: `public/audio.mjs` `SuperSonic` constructor options
- SuperSonic unsupported UGens: [SCSYNTH_DIFFERENCES.md](https://github.com/samaaron/supersonic/blob/main/docs/SCSYNTH_DIFFERENCES.md)
- UI layout direction: `LAYOUT_PROPOSAL.md` Option A (dock)