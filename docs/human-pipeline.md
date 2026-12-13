# Human benchmarking pipeline

The six-layer pipeline behind the human side of a Legible scan, and the 48 rule-based problems it can flag. Playbook: [workflows/human-benchmarking.md](workflows/human-benchmarking.md).

Everything on this page is a **prediction for an average viewer**, not a measurement of real visitors. Foveacast predicts where the eye is likely to go; it does not predict clicks. TRIBE v2 predicts the cortical response of an average viewer; it is not eye-tracking, covers the cortex only, and was not validated on sales.

## Pipeline

Six layers, three run in parallel.

```
URL
 │
 ▼
[Layer 1: Capture] ─────────────────────────── ~10-30s
 │
 ├──────────────────┬───────────────────┐
 ▼                  ▼                   ▼
[Layer 2: Gaze]  [Layer 3: Brain]  [Layer 4: Scroll] ── parallel
 ~2s (CPU)        ~30-60s (GPU)      ~instant
 │                  │                   │
 └──────────────────┴───────────────────┘
                    │
                    ▼
           [Layer 5: Compile] ─── ~5s (+ LLM diagnosis)
                    │
                    ▼
           [Layer 6: Store & Handoff]
```

### Layer 1 — Capture (`human/capture/`)

Produces 6 raw artifacts from a URL. No models, no GPU — just a browser + DOM queries + Whop API + Liquid D1 classification.

| File | What it does |
|---|---|
| `pipeline.py` | Orchestrator — `capture_page(url)` runs all steps, returns `CaptureResult` |
| `browser.py` | Playwright → String stealth browser (CDP), falls back to local Chromium |
| `sections.py` | Semantic DOM section extraction — `<section>`, headings, common class names → `Section[]` with bounding boxes |
| `elements.py` | Interactive element extraction — buttons, links, CTAs with bounding boxes |
| `whop_enrich.py` | Enriches elements from Whop API — matches hrefs to known funnel URLs (plans, checkout). Matched = `importance_prob=1.0` |
| `competitor.py` | Competitor intelligence — fetches rival Whop stores, compares pricing/trials/reviews/members/plans, emits findings |
| `d1_classify.py` | Liquid D1 vision classification — scores untagged elements for purchase importance without heuristics |
| `scroll.py` | Smooth scroll recording — WebM video + `{timestamp_ms, scroll_y}` log at 100ms |
| `crops.py` | Full-page screenshot + per-section 240×320 crops for Foveacast input |
| `models.py` | Dataclasses: `Section`, `BoundingBox`, `InteractiveElement`, `SectionCrop`, `ScrollEntry`, `CaptureResult` |

**Element importance:** No heuristics. Whop funnel data tags known conversion elements (`source="whop_funnel"`, `importance_prob=1.0`). Liquid D1 3B with vision classifies everything else — returns a calibrated probability (0–1) per element, zero output tokens, ~200ms per decision.

### Layer 2 — Gaze Prediction (`human/inference/`, `human/analysis/`)

Foveacast (MSI-Net fine-tuned on UEyes eye-tracking data, MIT license) predicts where the eye is likely to go at 1s, 3s, and 7s viewing windows. ~50ms per crop on CPU.

| File | What it does |
|---|---|
| `inference/foveacast_runner.py` | ONNX inference — downloads INT8 models on first use, caches under `~/.cache/foveacast/` |
| `analysis/saliency.py` | Per-section scoring: CTA gaze detection, appeal score, extended spatial metrics (entropy, focus ratio, hotspot count, spatial balance, attention retention, clarity score) |
| `analysis/recommendations.py` | `diagnose_page_v2` — integrates the detection modules (48 rules) and weak moments into scored recommendations |
| `analysis/detections/` | Detection modules: `foveacast_rules.py` (12), `d1_rules.py` (10), `cross_model.py` (3), `tribe_rules.py` (16), `tribe_cross_model.py` (4), `scroll_rules.py` (3), `weak_moment_rules.py` |
| `visualization/heatmap.py` | Warm-palette overlay (black → red → yellow → white) blended onto screenshots |
| `output/scan_result.py` | Unified JSON scan result — all layer measurements in one file, no interpretation |

**Extended metrics:** Each window result now includes entropy (attention scatter), focus ratio (% of area holding 80% of attention), hotspot count, top/bottom and left/right balance, edge/center attention. Cross-window: attention retention (7s/1s), engagement trend, visual complexity, clarity score.

### Layer 3 — Brain Composites (`human/analysis/`)

TRIBE v2 predicts an average viewer's cortical response to the scroll video, on a Modal GPU (`human/modal_scan.py`). Without a GPU the pipeline uses synthetic placeholder data so the rest of it can run; such scans carry `meta.tribe_real = false` and are not predictions. Parcellated into 4 composites via HCP-MMP1 or Schaefer 2018.

| File | What it does |
|---|---|
| `analysis/atlas.py` | HCP-MMP1 atlas loading with Schaefer fallback, builds boolean masks for 4 composites |
| `analysis/composites.py` | Extract, z-score, smooth composite timeseries from raw (T, 20484) vertex predictions |
| `analysis/section_mapper.py` | Maps TRIBE timesteps → scroll positions → page sections via scroll log |
| `analysis/weak_moments.py` | Detects drops >1σ for ≥2s, classifies into 6 diagnostic patterns with canned diagnoses |
| `analysis/consumer_behavior.py` | Maps predicted composites to page elements and plain-language hypotheses to test |

**Weak moment patterns:** "Focus drifted" (attention low), "Not processing detail" (engagement low), "Deliberating but not valuing" (reward low + decision high), "Skimming past" (reward + attention low), "Cognitive overload" (decision high, all else low), "Dead zone" (all low).

### Layer 4 — Scroll & Dwell [computed from Layer 1 logs]

Pure computation from the scripted scroll log + section bounding boxes (the scroll is recorded by our browser, not by visitors). Signals: fast scroll-through, slow reading, pauses, back-scrolling. Rules in `analysis/detections/scroll_rules.py`; feeds into Layer 5 compilation.

### Layer 5 — Behavior Compilation [working]

Merges gaze + brain + scroll into unified per-section behavior profiles. Scores: `gaze_score` (0.5×CTA visibility + 0.3×focus + 0.2×time-to-notice), `brain_score` (weighted composites), `scroll_score` (base 50 + modifiers), `overall = 0.35×gaze + 0.40×brain + 0.25×scroll`.

### Layer 6 — Outputs [working]

Produces a single `scan_result.json` with all layer measurements (capture, gaze, brain, scroll, scores) — pure data, no interpretation. Plus full-page heatmap overlays and per-section crops. Full spec: [docs/workflows/data-compilation.md](workflows/data-compilation.md).

---

## Detectable Problems (48 rules)

Six rule modules, all implemented and runnable. A detection is a hypothesis to test (with shoppers or real visitors), not a verdict. Full TRIBE detection specs: [docs/tribe-features.md](tribe-features.md).

### Foveacast — Gaze Prediction (12 detections)

| # | Problem | Signal |
|---|---------|--------|
| 1 | **F/Z-Pattern Violation** | Scattered 1s attention, no clear scan path |
| 2 | **Banner Blindness** | Banner-shaped region at zero saliency despite content |
| 3 | **Delayed CTA Discovery** | CTA only seen at 7s, missed at 1s and 3s |
| 4 | **Hero Image Dominance** | Hero captures all attention, CTA gets none |
| 5 | **Price-to-CTA Path Fragmentation** | High entropy between price and CTA elements |
| 6 | **Trust Signal Invisibility** | Trust badges at zero saliency |
| 7 | **Mobile Fold Misallocation** | Above-fold saliency on non-interactive regions |
| 8 | **Competing Focal Points** | 3+ hotspots at first glance |
| 9 | **Social Proof Burial** | Reviews only visible at 7s |
| 10 | **Severe Scroll Decay** | Last section saliency < 10% of first |
| 11 | **Microcopy Blindness** | Small text near CTA at zero saliency |
| 12 | **Navigation Trap** | Nav captures > 30% of first-glance attention |

### D1 Rule-Based — Structural Analysis (10 detections)

| # | Problem | Signal |
|---|---------|--------|
| 1 | **Choice Overload** | 7+ interactive elements in one section |
| 2 | **Checkout Friction** | Excessive form inputs or account creation |
| 3 | **Small Touch Targets** | Interactive elements below 44px |
| 4 | **Excessive Line Length** | Section width > 900px (> 75 chars per line) |
| 5 | **Product Variant Confusion** | Variant links navigating away from page |
| 6 | **Cross-Sell Overload** | 3+ recommendation sections |
| 7 | **Pricing Confusion** | 6+ pricing elements in one section |
| 8 | **Missing Trust Near CTA** | No trust elements within 200px of high-score CTAs |
| 9 | **Orphaned Product Context** | Image sections with no adjacent text |
| 10 | **Layout Shift Risk** | Images without explicit dimensions |

### Cross-Model — Foveacast + D1 (3 detections)

| # | Diagnosis | How |
|---|-----------|-----|
| 1 | **Information Present but Invisible** | D1 says content exists, Foveacast shows zero gaze |
| 2 | **Content Past Attention Cliff** | Saliency decay + D1 semantic content below the cliff |
| 3 | **Dark Pattern Attracting Attention** | D1 detects dark patterns in high-attention areas |

### TRIBE v2 — Predicted Brain Composites (16 detections)

| # | Problem | Signal |
|---|---------|--------|
| 1 | **Decision Conflict** | High predicted DLPFC+ACC, low predicted Reward — possible choice conflict |
| 2 | **Possible Trust Gap** | High predicted Decision, low predicted Reward |
| 3 | **Reward Anticipation Failure** | Flat Reward during product viewing |
| 4 | **Cognitive Overload Spike** | DLPFC spike + Engagement drop |
| 5 | **Attention Network Exhaustion** | Attention decays faster than expected over page |
| 6 | **Emotional Flatline** | Engagement at baseline throughout |
| 7 | **Price Pain Response** | Decision spike at price without Reward |
| 8 | **Anchoring Failure** | No Reward response to crossed-out prices |
| 9 | **Urgency Without Reward** | Predicted Decision active, no predicted Reward, at urgency copy |
| 10 | **Auto-Scroll** | Visual cortex active, attention networks dropped |
| 11 | **Reward Decay** | Reward habituates across product sections |
| 12 | **Visual Expectation Violation** | Unexpected engagement spike mid-page |
| 13 | **Post-CTA Hesitation** | High Decision at CTA without Reward resolution |
| 14 | **DMN Intrusion** | All predicted task-positive composites low — likely low task focus |
| 15 | **Audio-Visual Conflict** | Engagement oscillation from competing modalities |
| 16 | **Section-Transition Disorientation** | Attention spikes at section boundaries |

### Scroll (3 detections)

| # | Problem | Signal |
|---|---------|--------|
| 1 | **Fast Skip** | Section dwell < 1s and speed > 2x the page average in the scripted scroll |
| 2 | **Back-Scroll** | Section revisited 2+ times |
| 3 | **Prolonged Pause** | Pause > 3s at a section with a below-average predicted Reward composite |

### TRIBE Cross-Model — TRIBE + Foveacast + D1 (4 detections)

| # | Diagnosis | How |
|---|-----------|-----|
| 1 | **Looks Good, Decision Doesn't Resolve** | Strong predicted gaze + Reward, but predicted Decision never resolves. D1 points at what may be missing. |
| 2 | **Info Invisible (with brain signal)** | D1 content exists + zero predicted gaze + a predicted trust-gap pattern |
| 3 | **Dark Pattern Brain Signal** | D1 detects a dark pattern; the predicted response at that element is reported beside it |
| 4 | **Optimal Page Length (Enhanced)** | Predicted gaze decay + predicted attention decline + D1 content past the cliff |
