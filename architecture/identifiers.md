# Identifier administration — foundation v0.1

FT02 allocates individual and relationship identifiers only during authorised integration. FT01 allocates permanent branch numbers and descriptive codes under FTEP §4.

Technical convention: individual identifiers use I- followed by a lowercase UUID v4; relationship identifiers use R- followed by a lowercase UUID v4. Generate using a cryptographically secure UUID generator; check uniqueness against all canonical records and retired identifiers before integration. These opaque identifiers encode no name, date, place, branch or status. No identifiers are allocated by this document.

Never reuse identifiers. Branch moves preserve identifiers. A merge retains a surviving identifier and explicit supersession mapping; a split retains traceable provenance and allocates new identifiers as necessary after approval. Preserve revision history and reversible reconciliation metadata subject to privacy rules. Do not silently redirect ambiguous split references.

Branch identifiers follow FTEP; descriptive code changes preserve aliases and stable paths or redirects. FT01 and FT02 must agree the storage representation before branch ingestion.

Assertion, evidence-association and submission identifier conventions will be defined with their schemas. Do not ingest substantive records until schemas and validation are ready.
