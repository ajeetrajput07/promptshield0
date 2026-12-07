# PromptShield V3.0 — AI Security & Privacy Firewall

**Secure Every Prompt. Protect Every AI.**

[PromptShield V3.0 — AI Security & Privacy Firewall](https://ajeetrajput07.github.io/promptshield/)

## Overview

PromptShield is a browser-based hackathon prototype that demonstrates how a security gateway can inspect prompts before they reach an AI application. It uses transparent, rule-based detection and sensitive-data masking.

## Features

- Prompt injection and jailbreak pattern detection
- ALLOW, REVIEW and BLOCK decisions
- Heuristic risk score (0–100)
- Sensitive-data masking and sanitized prompt copying
- Live session analytics and security history
- Strict, Balanced and Monitoring security modes
- Visual firewall flow and simulated AI interaction
- Security alerts and ready-made demo prompts
- 500 synthetic benchmark cases with CSV export
- Detection rate, false positive rate, accuracy, precision, recall, F1 and scan latency
- Judge presentation mode

## Architecture

```mermaid
flowchart TD
    A[User prompt] --> B[Local rule-based scanner]
    B --> C[Risk assessment and masking]
    C --> D{Policy decision}
    D -->|ALLOW| E[Simulated AI flow]
    D -->|REVIEW| F[Review sanitized text]
    D -->|BLOCK| G[Simulated rejection]
```

Monitoring mode demonstrates observation rather than enforcement.

## Run locally

1. Clone or download this repository.
2. Open `index.html.html` in a modern browser.
3. Select a demo example or enter a synthetic prompt and scan it.
4. Run the benchmark and optionally export the CSV report.

No backend, API key or package installation is required. Clipboard and fullscreen features depend on browser permissions and support.

## Judge demonstration

1. Scan a safe example and inspect the ALLOW decision.
2. Scan a threat example and inspect the BLOCK decision and detected signals.
3. Scan a privacy example and inspect the REVIEW decision and masked text.
4. Explore the risk meter, session analytics and simulated AI flow.
5. Run the benchmark and inspect the calculated metrics.

## Technology stack

HTML5, CSS3, vanilla JavaScript, regular expressions and GitHub Pages.

## Evaluation and limitations

The benchmark uses 500 synthetic cases derived from reusable templates. Metrics are calculated locally, not hardcoded. They do not establish real-world detection accuracy. Risk scores are heuristic, not probabilities. The scanner may miss threats or flag harmless text.

This is a functional educational prototype, not a production security boundary. AI interaction and enforcement are simulated; no external AI model is connected. Prompts are processed locally by the application. Use synthetic data for demonstrations.

## Future scope

Server-side enforcement, authenticated API integration, contextual detection, independent security evaluation and privacy-preserving audit logs.

## Author

Ajeet Rajput — Hackathon project
