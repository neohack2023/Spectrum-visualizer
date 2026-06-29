# Daily Research Note - 2026-06-29

Status: candidate / working note. Review before promotion.

## Repo context read
- Earlier repo context showed a thin React visualizer brief, so previous research recommended first defining vision and audio-feature contracts before implementation growth.
- Recent passes emphasized avoiding duplication with the larger visualizer/GEF lanes unless this repo's narrower purpose is documented.

## Why this matters
Spectrum visualizers benefit from a tight first contract: what audio features exist, how they map to bars/curves/colors, and how demo audio proves the mapping.

## Useful findings
- MDN documents `AnalyserNode` FFT/time-domain data, which is directly relevant to spectrum feature extraction: https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode
- Vite supports lightweight React app setup and local dev/build workflows: https://vite.dev/guide/
- GitHub Actions secure-use guidance supports least-privilege CI and safe artifact handling: https://docs.github.com/en/actions/reference/security/secure-use

## Candidate implementation ideas
1. Add `docs/VISION.md` with the repo's narrow lane: simple spectrum visualizer, not full GEF.
2. Add `docs/AUDIO_FEATURES.md`: FFT size, smoothing, bass/mid/high bins, RMS, and update cadence.
3. Add a demo-audio/test mode before adding live microphone complexity.
4. Add one screenshot/manual QA receipt for baseline visual output.

## Risks / drift warnings
- Do not overbuild into a full visual engine before the simple spectrum lane is named.
- Do not tune only against live mic input.
- Avoid adding WebGPU/shader complexity until Canvas/DOM baseline is stable.

## Next suggested dev / LLM actions
- Write the first vision doc.
- Add feature snapshot definitions.
- Build one baseline visual mode and one demo fixture.