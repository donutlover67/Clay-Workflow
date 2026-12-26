# Conditional execution

Suggested logical gates (pseudocode, not literal Clay formulas):

| Stage | Run when |
|---|---|
| Person enrichment | Name exists |
| Identity verification | Profile evidence exists |
| Company enrichment | Identity status is confirmed and employer exists |
| Career classification | Identity confirmed and role evidence exists |
| Email discovery | Identity confirmed and career match is yes |
| Networking research | Identity confirmed and career match is yes |

Keep uncertain identities and career classifications in a manual review queue. Missing evidence is not proof of a match. Email availability should not be required for research. For new batches, use a batch identifier and confirm the run scope before executing enrichments. These are recommended gates based on the described design, not an audited export of the live settings.
