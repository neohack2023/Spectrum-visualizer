# Daily Research Note - 2026-06-22

Status: candidate/working note for developer + LLM review. Do not treat as canon until reviewed.

## Repo context read
- Prior issue notes identify Spectrum Visualizer as a thin README repo described as a React visualizer project.
- Because project context is limited, prior guidance stayed narrow: define vision and audio feature contract before implementation.
- No product architecture should be invented until the repo documents it.

## Why this matters
This repo needs a first contract: what audio data exists, what visual controls it moves, and how to test it. Otherwise it becomes a lava lamp with a package.json.

## Useful findings with citations
- MDN Web Audio visualization docs show how to connect an analyzer and extract frequency/waveform data into typed arrays. Source: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Visualizations_with_Web_Audio_API
- MDN `AnalyserNode` documents FFT size, frequencyBinCount, smoothing, and byte/float data methods. Source: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- Vite documents React/TypeScript scaffold options and current Node requirements. Source: https://vite.dev/guide/

## Candidate implementation ideas
1. Add `docs/VISION.md`: target user, input source, first visual mode, privacy stance, test mode.
2. Add `docs/AUDIO_FEATURES.md`: rms, low, mid, high, beatPulse, smoothing, confidence.
3. Add demo-audio or synthetic fixture mode before file-upload complexity.
4. Add a mapping table: feature, normalization, visual parameter, expected range.

## Risks / drift warnings
- Do not overbuild before README/vision exists.
- Do not claim genre-reactive visuals before feature meters exist.
- Do not duplicate other visualizer repos unless this repo’s narrower role is documented.

## Next dev / LLM actions
- Draft VISION and AUDIO_FEATURES docs.
- Add one fixture-driven feature meter test.
- Decide whether this repo is a narrow visualizer or should merge/borrow from another visualizer lane.
