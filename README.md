# AI-Powered Alumni Networking | Clay Workflow

A no-code AI and data enrichment project helping Penn student-athletes discover relevant alumni and prepare for meaningful professional conversations.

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

## Key features
- Professional profile enrichment from roster information.
- AI-assisted identity verification and evidence-based review.
- Conditional execution to reduce unnecessary enrichment credits.
- Career classification: investment banking, private equity, consulting and quantitative finance.
- Professional contact discovery and personalized conversation preparation.
- Filtered alumni dashboard and outreach tracking.

## Technical documentation
- [Architecture and setup](documentation/workflow-architecture.md)
- [Conditional logic](documentation/conditional-logic.md)
- [Identity verification prompt example](prompts/identity-verification.md)
- [Career classification prompt example](prompts/career-classification.md)
- [Networking research prompt example](prompts/networking-research.md)
- [Synthetic sample input](data/sample-roster.csv)

## Demo
Public Clay template and Loom demonstration links can be added here when available.

## Limitations and privacy
This is a documented workflow running in Clay, not a standalone application. Prompt examples and recommended gates are reconstructed from the described workflow, not verbatim exports. AI classifications can be wrong: legal restructuring, for example, is not necessarily investment banking. Missing participation evidence requires review. Graduation years inferred from rosters are estimates. No real contact details or private networking notes are included. Outreach remains manual and personal.

## Future development
Expand to other athletic teams and student organizations, validate classifications with human review, and measure enrichment cost and match quality before scaling.
