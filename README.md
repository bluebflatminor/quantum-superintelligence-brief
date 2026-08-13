# quantum-superintelligence-brief

A research-level assessment of whether quantum computing is a computational substrate for superintelligence — the way our companion brief argues photonic computing has become. It traces quantum machine learning from its theoretical origins through the field's defining corrective episode (dequantization), reviews the one rigorously proven quantum learning speedup, and locates where quantum-AI convergence is genuinely happening today versus where it's overclaimed. Written for researchers in quantum computing, quantum information science, and AI — post-PhD level, citation-dense.

**[Read the brief →](./index.html)**

## Why this exists

Most public "quantum will supercharge AI" coverage skips the field's own most important internal check: in 2018, Ewin Tang proved a widely-cited quantum recommendation algorithm's exponential speedup didn't actually require a quantum computer, and the same technique ("dequantization") subsequently collapsed several other claimed quantum machine learning speedups built on the same data-access assumptions. A research audience deserves that history, not just the headline. This brief gives it full weight, alongside the one class of speedup (Liu, Arunachalam & Temme, 2021) that *is* rigorously proven — and is honest about why even that doesn't apply to any dataset a researcher actually has.

## What's inside

| Section | Covers |
|---|---|
| Abstract | One-paragraph summary of the full brief |
| 1. Framing the Question | Whether quantum computing meets the bar the photonics program (companion brief) meets for a speed-superintelligence substrate |
| 2. The Dominant, Demonstrated Direction: AI-for-Quantum | The Alexeev/Aspuru-Guzik 2025 Nature Communications review — AI now accelerates quantum error correction, circuit design, and calibration; the causal arrow runs backward from the popular narrative |
| 3. Quantum Machine Learning's Theoretical Origins | HHL (2009), Lloyd/Mohseni/Rebentrost (2013), and Schuld & Petruccione's field-defining text |
| 4. The Field's Corrective Episode: Dequantization | Ewin Tang's 2018 result and why it's the field's most important check on overclaiming |
| 5. The One Rigorously Proven Speedup — and Its Limits | Liu, Arunachalam & Temme (Nature Physics, 2021) — real, but scoped to a constructed problem on hardware that doesn't exist yet |
| 6. Where Quantum-AI Convergence Is Real Today | Table 1 — six approaches from HHL through D-Wave's 2025 quantum-annealing RBM training offload, each with proposed mechanism, demonstrated scale, and verified status |
| 7. Post-Quantum Cryptography and AI Security | The genuine near-term intersection — defensive, not capability-enhancing, and worth not conflating with QML |
| 8. Synthesis | Closing technical verdict |

## Viewing it

- **Locally:** clone the repo and open `index.html` in any browser — self-contained, no build step, no dependencies.
- **Hosted:** enable GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root) and it serves directly at `https://<your-username>.github.io/quantum-superintelligence-brief/`.

## Related work

Part of the same series as [`superintelligence-field-guide`](https://github.com/), [`superintelligence-research-brief`](https://github.com/), and [`superintelligence-capital-stack`](https://github.com/) — this brief is the direct technical counterpart to the research brief's photonics section (Section 4 there), examining a second candidate compute substrate and reaching a more cautious conclusion.

## Status

Last updated August 2026. Quantum machine learning is a fast-moving field — new results could strengthen or further qualify the claims here, particularly around D-Wave's commercial pilots and any future dequantization or hardware-scaling results. Verify any figure against its cited primary source before relying on or republishing it.

## License

[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa] — the same license used across the rest of this series. You're free to share and adapt this content, even commercially, as long as you (1) give appropriate credit, and (2) license any adaptation you distribute under this same CC BY-SA 4.0 license.

Content is provided for reference only and is not professional or investment advice. Verify any figure against its cited primary source before relying on or republishing it.

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
