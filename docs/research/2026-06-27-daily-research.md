# Daily Research Note - 2026-06-27

Status: candidate/working note for developer + LLM review. Do not treat as canon until reviewed.

## Repo context read
- Prior passes found a thin React/visualizer brief and recommended a vision doc plus audio feature contract before implementation expands.
- Recent notes focused on defining input features before shader/effect work.

## Why this matters
A spectrum visualizer should first define what signals it trusts: RMS, bands, smoothing, beat pulse, and visual parameter mapping.

## Useful findings with citations
- MDN documents `AnalyserNode` FFT/time-domain data access and smoothing behavior: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- Vite supports modern browser app scaffolding: https://vite.dev/guide/

## Candidate implementation ideas
1. Add `docs/AUDIO_FEATURES.md` with RMS, low/mid/high bands, smoothing, and normalization rules.
2. Add a demo signal mode for repeatable testing.
3. Add one React meter page before advanced visuals.
4. Add a preset metadata file mapping visual controls to audio features.

## Risks / drift warnings
- Do not overbuild before the repo vision is specific.
- Do not claim beat-reactive behavior without confidence/cooldown fields.
- Avoid duplicating broader GEF/Flux-Core responsibilities unless the lane is named.

## Next suggested dev / LLM actions
- Draft `docs/VISION.md` and `docs/AUDIO_FEATURES.md`.
- Add one testable meter prototype.
- Add a simple feature snapshot fixture.
