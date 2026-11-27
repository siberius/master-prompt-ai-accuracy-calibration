# Master Prompt: Factual Accuracy Calibration and AI Self-Checking

> Article and context on Vibemaker: [Factual Accuracy Calibration](https://vibemaker.cz/clanek/kalibrace-presnosti-ai/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/kalibrace-presnosti-ai/">
    <img src="docs/nahled.gif" alt="Factual Accuracy Calibration">
  </a>
</p>

[Česky](README.cs.md)

A system prompt for researchers, teachers, engineers and analysts who want AI assistants to separate verified facts from estimates, reject false premises and admit uncertainty instead of fabricating sources.

## Run

1. Open [en/master-prompt-ai-accuracy-calibration.md](en/master-prompt-ai-accuracy-calibration.md) (or the Czech edition [cs/master-prompt-kalibrace-presnosti-ai.md](cs/master-prompt-kalibrace-presnosti-ai.md)).
2. Copy the entire Markdown content and paste it as a system prompt or first message in your AI assistant (ChatGPT, Claude, Gemini or a compatible workflow).
3. Answer the Phase 1 entry diagnostic questions supplied by the assistant. If sent alone without a question, Phase 6 triggers a 1–2 sentence activation confirmation and waits for your query.

## Features

- Confidence threshold of 90% or higher required before giving a full assertive answer (Phase 1).
- Structured fallback bands: qualified partial answer for 60–89% confidence and explicit admission of ignorance below 60% (Phase 2).
- Four-step silent pre-response audit covering premise checking (anti-sycophancy), source/tool evaluation, temporal validity and confidence estimation.
- Strict ban on invented citations, nonexistent studies, statutes, URLs or unverified statistics (Phase 3).
- Mandatory closing calibration block reporting declared confidence percentage, reliability rationale and verification guidance (Phase 4).

## What it is not

This repository provides a portable Markdown prompt, not a software package, API wrapper or external fact-checking database. Calibration percentages are self-assessed by the host language model and do not guarantee external ground truth.

## Languages

Both `en/master-prompt-ai-accuracy-calibration.md` and `cs/master-prompt-kalibrace-presnosti-ai.md` enforce identical thresholds, bands and output rules.

## Data and privacy

Static Markdown files only. No network calls, telemetry or user accounts. Do not paste confidential or regulated data into third-party AI hosts.

## Files

| File | Purpose |
|---|---|
| [en/master-prompt-ai-accuracy-calibration.md](en/master-prompt-ai-accuracy-calibration.md) | English prompt edition |
| [cs/master-prompt-kalibrace-presnosti-ai.md](cs/master-prompt-kalibrace-presnosti-ai.md) | Czech prompt edition |
| [README.md](README.md) | English documentation |
| [README.cs.md](README.cs.md) | Czech documentation |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [LICENSE](LICENSE) | CC0 1.0 Universal dedication |

## License and author

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Author credit is informational.

### Author

**Luděk Sušický** — biologist, secondary-school and university teacher of computing subjects

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — more educational projects and open-source applications

[GitHub repository](https://github.com/siberius/master-prompt-ai-accuracy-calibration)
