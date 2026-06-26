# Daily Research Note - 2026-06-26

Status: candidate / working note for developer and LLM review.

## Repo context read
- Repo has thin context as a React visualizer project, with prior notes suggesting a vision doc and first audio feature contract before implementation expands.

## Why this matters
The repo needs a clear first lane before visual effects multiply. A small audio-feature contract will prevent the app from becoming a sparkly guessing machine with a bassline problem.

## Useful findings
- MDN Web Audio visualization guidance documents analyzer-node patterns for waveform/frequency visualizations: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Visualizations_with_Web_Audio_API
- `AnalyserNode` exposes FFT and time-domain data useful for repeatable spectrum features: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- Vite is a suitable lightweight React/browser app baseline: https://vite.dev/guide/

## Candidate implementation ideas
1. Add `docs/VISION.md` with target user, input source, and first visual mode.
2. Add `docs/AUDIO_FEATURES.md` with RMS, low, mid, high, smoothing, and beat-pulse definitions.
3. Add a demo-audio path before upload mode.
4. Add fixture snapshots for expected feature ranges.

## Risks / drift warnings
- Do not overbuild visual modes before defining the first loop.
- Avoid claims of genre-reactive visuals without test tracks and meters.
- Keep this repo’s lane distinct from broader GEF/Synesthesia experiments.

## Next suggested dev / LLM actions
- Draft the vision doc.
- Create the audio feature contract.
- Add one minimal React visualizer fixture after docs are reviewed.
