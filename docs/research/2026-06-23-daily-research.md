# Daily Research Note - 2026-06-23

Status: candidate/working note for developer + LLM review. Do not treat as canon until reviewed.

## Repo context read
- Spectrum-visualizer has thin context around a React visualizer project.
- Prior notes recommend defining the visual/audio lane before implementation expands.

## Why this matters
Even a small React visualizer needs a feature contract so audio input maps predictably to UI behavior.

## Useful findings with citations
- MDN documents browser analyzer nodes for frequency and waveform extraction. Source: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- Vite documents modern lightweight React scaffolding for browser app setup. Source: https://vite.dev/guide/

## Implementation ideas
1. Add `docs/VISION.md` with target input, first visual mode, and non-goals.
2. Add `docs/AUDIO_FEATURES.md` with RMS, low, mid, high, beatPulse, and normalization.
3. Add a demo-audio mode before upload mode.
4. Add smoke tests for render/no-audio behavior.

## Risks / drift warnings
- Do not overbuild presets before the README becomes specific.
- Avoid duplicating the larger shader playground lane unless this repo’s narrower purpose is defined.
- Do not claim genre reactivity without source audio fixtures.

## Next suggested dev / LLM actions
- Expand README into a small mission and first-loop doc.
- Add the audio feature contract.
- Add one no-audio UI fixture.
