# Daily Research Note - 2026-06-25

Status: candidate/working note for developer + LLM review. Do not treat as canon until reviewed.

## Repo context read
- Repo metadata describes Spectrum-visualizer as a React visualizer project.
- Prior notes warned that context is thin and suggested defining a vision doc and first audio-feature contract before overbuilding.
- The related Flux-Core and sandbox visualizer repos make scope separation important.

## Why this matters
A thin visualizer repo can fork into glitter fog fast. A small vision + feature contract will define whether Spectrum is the simple spectrum meter lane, a React UI playground, or a sibling to the heavier shader projects.

## Useful findings with citations
- MDN’s AnalyserNode documents FFT/time-domain data extraction for browser audio visualization. Source: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- MDN’s Web Audio visualization guide shows the source-to-analyzer pattern and typed-array data access. Source: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Visualizations_with_Web_Audio_API
- Vite’s guide supports lightweight React/browser project setup. Source: https://vite.dev/guide/

## Candidate implementation ideas
1. Add `docs/VISION.md` defining target user, first visual mode, and what this repo is not.
2. Add `docs/AUDIO_FEATURES.md`: RMS, low, mid, high, smoothing, and normalization.
3. Add one demo-audio fixture and one visual snapshot fixture.
4. Add a simple meter-first UI before shader-heavy modes.

## Risks / drift warnings
- Do not duplicate Flux-Core’s glitch-core lane unless intentionally merged.
- Do not claim beat detection without confidence/cooldown fields.
- Avoid feature creep before the README/vision is expanded.

## Next suggested dev / LLM actions
- Draft `docs/VISION.md`.
- Add the first audio feature contract.
- Add a smoke test for demo-audio visualization.
