# Daily Research Note - 2026-06-24

Status: candidate/working note for developer + LLM review. Do not treat as canon until reviewed.

## Repo context read
- README context is thin, but prior research established this as a React visualizer project needing vision and audio-feature docs before implementation expansion.

## Why this matters
A small feature contract will stop the visualizer from turning into a random effects drawer.

## Useful findings
- MDN documents `AnalyserNode` for Web Audio FFT/time-domain data: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- Vite current guide supports a lightweight browser app setup: https://vite.dev/guide/

## Candidate implementation ideas
1. Add `docs/AUDIO_FEATURES.md` with RMS, low/mid/high bands, beat pulse, and normalization notes.
2. Add a simple feature-meter view before complex visuals.
3. Add demo-audio mode for repeatable manual testing.
4. Keep README expansion focused on one visual lane.

## Risks / drift warnings
- Do not overbuild without a vision doc.
- Avoid genre-reactive claims before feature tests exist.
- Keep raw FFT access behind normalized fields.

## Next suggested dev / LLM actions
- Draft audio feature contract.
- Add first visual lane statement.
- Add demo-audio/manual-test checklist.
