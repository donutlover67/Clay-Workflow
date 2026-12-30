# Clay Alumni Networking Workflow

A no-code [Clay](https://www.clay.com/) workflow that turns historical Penn Sprint Football rosters into a researched list of alumni for student-athletes to contact.

This repository holds the design, example prompts and synthetic sample data. The workflow itself runs in Clay, so there is no application code here.

## Problem

Historical athletic rosters are a useful starting point, but matching alumni to professional profiles, identifying relevant careers and researching each person manually takes time.

## Workflow

```mermaid
flowchart TD
 A[Historical Penn Sprint Football rosters] --> B[Person enrichment]
 B --> C[AI identity verification]
 C -->|Confirmed| D[Company enrichment]
 C -->|Uncertain| R[Manual review]
 C -->|Rejected| X[Stop]
 D --> E[AI career classification]
 E -->|Match| F[Work email waterfall]
 E -->|Not a match| X
 F --> G[Personalized networking research]
 G --> H[Qualified alumni view]
 H --> I[Google Sheets networking tracker]
```

## How it works

- **Identity check:** an AI step compares each profile with the roster and returns confirmed, review or rejected.
- **Career match:** confirmed alumni are classified as investment banking, private equity, consulting, quantitative finance, other or uncertain.
- **Conditional steps:** paid enrichments run only on rows that passed the earlier checks, which saves credits.
- **Research:** each match gets a career summary, a networking angle and three conversation questions.
- **Tracking:** qualified alumni go to a Google Sheets tracker. Outreach is written and sent by hand.

## Repository structure

| Path | Contents |
|---|---|
| [`documentation/workflow-architecture.md`](documentation/workflow-architecture.md) | The steps from roster to tracker |
| [`documentation/conditional-logic.md`](documentation/conditional-logic.md) | When each step should run |
| [`prompts/identity-verification.md`](prompts/identity-verification.md) | Example prompt: is this the right person? |
| [`prompts/career-classification.md`](prompts/career-classification.md) | Example prompt: is the role relevant? |
| [`prompts/networking-research.md`](prompts/networking-research.md) | Example prompt: prepare for a conversation |
| [`data/sample-roster.csv`](data/sample-roster.csv) | Synthetic sample input |

## Rebuild it in Clay

1. Import `data/sample-roster.csv` into a new Clay table.
2. Add the enrichment and AI columns in the order shown above, starting from the example prompts.
3. Add the run conditions from the conditional logic guide.
4. Test on a small batch first. Providers, field mappings and credit costs depend on your Clay account.

## Limitations and privacy

Prompt examples and recommended gates are reconstructed from the described workflow, not verbatim exports. AI classifications can be wrong: legal restructuring, for example, is not necessarily investment banking. Missing participation evidence requires review. Graduation years inferred from rosters are estimates. No real contact details or private networking notes are included. Outreach remains manual and personal.

## Future development

Expand to other athletic teams and student organizations, validate classifications with human review, and measure enrichment cost and match quality before scaling.
