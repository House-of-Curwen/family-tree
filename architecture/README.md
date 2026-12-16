# Technical architecture — foundation v0.1

Authority: FTEP v1.0. Custodian: FT02. Established 16 December 2026.

Canonical records reside in flat branch directories under branches/. Each individual and relationship has exactly one primary record custodian; other branches reference global identifiers. FT01 owns branch allocation, boundaries and structural conclusions; FT02 integrates approved changes. Branch index and connections are maintained by FT02 from FT01-approved structural data. Master map and tree views derive from canonical records; do not edit generated views as evidence.

Logical registers: MIR = individual records; GRR = relationship records; FBR = branch index and metadata; UGR = unresolved records; GSR = submission/integration metadata. No duplicate authoritative registers.

JSON is UTF-8, with stable keys, two-space indentation and newline termination. Use JSON Schema Draft 2020-12 for Stage 2. Schema versions are independent of FTEP. Preserve unknown values and uncertainty explicitly; do not substitute guesses. Source references point to Archive identifiers and precise locators, not copied inventories. Evidence, assertions and acceptance are distinct.

See [identifiers](identifiers.md). Schemas, index structures and branch templates are pending Stage 2–3; no branch is allocated here.

Public history contains only publication-eligible material. Restricted records and submissions remain outside this repository. Review every proposed commit before integration. Do not infer permission to publish from technical access.

Integrate against a verified main revision; use atomic commits, no force pushes, and verify resulting head and changed paths. Record significant changes in changelogs. Escalate structural conflicts to FT01 and material governance matters to FT00/Owner. Independent backup and restoration testing remain pending Stage 4.
