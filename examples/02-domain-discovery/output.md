# Discovery output (synthetic)

| Observed/documented rule | Source | Confidence |
|---|---|---|
| Reference identifier is required | S1 | Documented in sample |
| Line identifiers are unique within a submission | S1 | Documented in sample |
| Valid submission receives a tracking identifier and can be checked later | S2 | Documented in sample |
| Operator can see tracking identifier and status | S3 | Observed in sample |

As-Is flow: submit reference and lines → validate → accept for processing → receive tracking identifier → retrieve result later. Exact failure behavior, processing states and scheduling are not evidenced.

Glossary: reference identifier = input reference; tracking identifier = returned identifier for result retrieval. Their relationship and uniqueness across submissions are TBC.

Questions: what happens on duplicate submissions? Which validation errors are returned? What is the retry/retention policy? Which states are visible?

Exit: context summary and questions only. No To-Be specification or HTML. Move to Workflow A elicitation only if a change is requested.
