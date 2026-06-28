# Daily Research Note - 2026-06-28

Status: candidate / working note for developer + LLM review. Do not treat as canon until reviewed.

## Repo context read
- README currently says this is a React visualizer project.
- Recent open PR history focused on audio feature contracts and first meter prototypes.

## Why this matters
The repo has enough direction for a first visualizer contract, but not enough for broad architecture. The best next note is a small contract that names the first audio features and the first visual meter.

## Useful findings
- MDN documents `AnalyserNode` for FFT/time-domain audio data used in browser visualizations. Source: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- MDN’s Web Audio visualization guide describes connecting an audio source to an analyzer and reading typed arrays. Source: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Visualizations_with_Web_Audio_API
- Vite supports a simple React app shell if the project needs a clean modern dev server. Source: https://vite.dev/guide/

## Implementation ideas
1. Add a `docs/VISION.md` with target user, first input source, and first visual mode.
2. Add `AudioMeterSnapshot`: RMS, low, mid, high, smoothing, and timestamp.
3. Add one simple meter prototype before adding shader or particle systems.
4. Add demo audio as a no-upload test path.

## Risks / drift warnings
- Do not duplicate the broader GEF/Synesthesia Forge scope without naming this repo’s narrower lane.
- Avoid claiming genre-reactive visuals before stable audio features exist.
- Do not overbuild before README expands.

## Next dev / LLM actions
- Draft `docs/VISION.md`.
- Draft `docs/AUDIO_FEATURES.md`.
- Add one React meter fixture with demo audio.
