# Fokker 50 — Component Removal / CC Cross-Check Analyzer

A single-file, browser-based reliability tool for Amapola Flyg that cross-checks multiple
Component Change (CC) removal records within an ATA to flag unnecessary / No-Fault-Found
removals, shotgun troubleshooting, root-cause attribution, recurrence trends, FH/CY and
reliability recommendations.

Everything runs locally in the browser. No server, no install — just open
`removal_analyzer.html`.

## Features

- **Bulk CC import** — upload Amapola removal-report PDFs; they are auto-parsed
  (A/C, date, ATA, component, P/N, S/N, position, removal reason, defect description, CC #).
- **Deterministic cross-check** — events grouped by defect (DE) number / sub-ATA; conservative
  verdicts (never "unnecessary" without an NFF or a confirmed root cause elsewhere).
- **Removal classes** — serviceable (SE/SV) removals excluded; "for troubleshooting" removals
  flagged as the highest unnecessary-risk group.
- **Fault-resolution chains** — detects when the same symptom recurred and was finally fixed by
  changing a *different* component (e.g. "the EFIS was fine — the weather radar was the real fault").
- **Explicit Finding field** + shop-findings CSV import.
- **Recurrence / repeat detection**, per-ATA reliability table, trend chart, FH/CY evaluation.
- **Visual analysis map** (per-ATA outcomes + fault-resolution chain diagrams).
- **Confirmed unnecessary-removal register** — standing, persistent tracker (auto-flagged + manually confirmed), CSV export.
- **Reusable AMM / IPC / FIM reference library** — paste once from MyFokkerFleet, persists across sessions.
- **Analysis assistant (chat)** — answers questions from the analysed data; optional live AI
  (bring-your-own Azure OpenAI / OpenAI / Anthropic key) for free-form reasoning.

## Usage

1. Open `removal_analyzer.html` in a browser.
2. **Load removal records** — upload your CC PDFs (or add rows / import CSV).
3. *(Optional)* paste AMM/IPC/FIM extracts into the reference library.
4. Set analysis parameters and click **Run analysis**.
5. Review the summary, map, chains, recommendations, and the register; export/print as needed.

## Optional: live AI (Azure OpenAI)

Open the **AI key** panel under the chat and enter your Azure OpenAI endpoint, deployment,
key and API version. The key is stored only in your browser and sent directly to the provider.
Browser access may require CORS enabled on the resource (or an API-Management proxy).

## Notes

- All data is stored in the browser (localStorage). The removal records reset each session;
  the reference library and the confirmed register persist.
- The tool does **not** and cannot log into MyFokkerFleet — that is a licensed portal; copy/paste
  or save-as-PDF the relevant AMM/IPC extracts.

---
Internal tool — Amapola Flyg AB. Engineering decisions remain with the responsible reliability engineer;
the tool assists, it does not replace airworthiness judgement.
