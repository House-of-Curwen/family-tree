# HOUSE OF CURWEN — Project Family Tree

## FTEP — Family Tree Establishment Programme

| Document control | Value |
|---|---|
| Identifier | FTEP |
| Version | 1.0 |
| Date | 16 December 2026 |
| Project | CUR — Project Family Tree |
| Issuing workspace | FT00 — Family Tree Orchestrator |
| Authority | Project Owner |
| Status | Approved and Locked — 16 December 2026 |

## 1. Mandate and scope

Project Family Tree shall progressively reconstruct and maintain a comprehensive, evidence-supported genealogy of the House of Curwen. Completeness, integrity and continuity underpin the undertaking; completeness shall never override evidence.

Scope includes Curwen and Culwen lineages, earlier ancestral families, maternal and paternal ancestry, male- and female-line descendants, collateral and associated families, emigrant and international branches, disconnected candidate groups and contemporary and future generations. Associated families are included to the extent relevant to the genealogy. Inclusion does not establish membership of a historical house, succession, title or heraldic entitlement.

The authoritative resource is the genealogical record, not a visual pedigree. Research, storage and presentation shall remain separable.

## 2. Governance and common instructions

The Project Owner retains ultimate authority over governance, standards, permanent workspace assignments, material genealogical determinations, baseline acceptance, platform selection, expenditure, external correspondence, privacy and publication. Routine research, assessment and integration within delegated standards do not require repeated approval.

FT00 coordinates establishment, priorities, specialist activities, material reconciliation, inter-project communication, risks and continuity. All workspaces shall follow this FTEP, distinguish evidence from inference, preserve uncertainty, disclose limitations and avoid unsupported relationships. Material unresolved issues shall be escalated to FT00 and, where necessary, the Owner.

Maintain only useful records and controls. Do not convert routine discussions into formal reports. Preserve substantive findings outside conversations. Never assume access, automatic communication or successful external actions without verification.

Upon approval this consolidated FTEP supersedes earlier establishment proposals and incompatible operating provisions, including the original function-based specialist structure. The originating FT00-INIT-01 remains a historical establishment record. Amendments to the locked FTEP require Owner approval and version history.

## 3. Workspace architecture

| Workspace | Responsibility |
|---|---|
| FT00 — Family Tree Orchestrator | Governance, coordination, priorities and escalation |
| FT01 — Tree Architect | Master Map of Maps, branch boundaries, identifiers and structural reconciliation |
| FT02 — Repository Curator | GitHub architecture, data integration, validation, identifiers and changelogs |
| General Discussion | Exploratory discussion and referral; not an authoritative record |
| nnn-XXX — Contributing Branch | Research and reconstruction of an assigned branch |

Establish workspaces progressively when needed, under Owner authority. Do not establish separate historical, international or associated-family workspaces by default. A future Website Liaison is deferred.

FT01 maintains genealogical structure, allocates branch identifiers, coordinates cross-branch findings and proposes subdivision or integration. FT02 maintains the repository and implements accepted conclusions; technical reconciliation does not confer authority to change genealogical conclusions. Branch workspaces assess evidence, develop their assigned trees, identify uncertainties and prepare updates. FT00 resolves responsibility overlaps and escalates material disputes.

## 4. Genealogical architecture

Organise by genealogical branch, with geographical classification as a secondary navigational dimension. Migration alone does not establish a branch. Branch boundaries reflect lineage, historical identity, research requirements and manageability. Disconnected or provisionally connected branches may exist independently.

Each branch has a permanent numerical identifier, unique descriptive code, name, scope, workspace and repository directory. Preferred display format: `nnn-XXX` (illustrative: `004-SAL — Salem Branch`). Numbers are not reused or renumbered. Code changes preserve aliases and references. FT01 administers allocations. No example constitutes an actual allocation.

Each branch maintains a contributing tree. Additional sheets may use suffixes such as `004-SAL-01` without creating new workspaces. Connections identify shared individuals or explicit relationships and are reciprocal in generated views. Uncertain connections remain visibly qualified.

FT01 maintains the Master Map of Maps: branch coverage, connections, shared identities, disconnected groups and geographical associations. It is a map of contributing maps, not a duplicate of all individual records. Genealogical, numerical, alphabetical and geographical indexes are views of the same branch data.

## 5. Genealogical standard

### 5.1 Evidence and assertions

Record identifiable sources, precise locators where available, provenance, relevant extracts or observations, reasoning and conflicting evidence. Assess source quality, proximity to events, independence and consistency; repeated derivative pedigrees do not constitute independent corroboration. Reference the Archive rather than duplicate its inventory. Distinguish source statements from genealogical assertions and accepted conclusions.

Apply confidence to individual assertions, not entire people or branches:

| Confidence | Meaning |
|---|---|
| Established | Evidence sufficient to establish the assertion under Project standards |
| Strongly Supported | Substantial support with residual uncertainty |
| Probable | More persuasive than competing interpretations, but not established |
| Possible | Plausible with limited support |
| Unsupported | Insufficient supporting evidence |
| Undetermined | Assessment incomplete or inconclusive |

Maintain separate dispute status (No Known Dispute, Disputed, Resolved) and acceptance status (Proposed, Provisional, Accepted, Rejected, Superseded). Acceptance does not erase uncertainty. Do not invent numerical confidence scores or promote hypotheses to facts merely to complete a tree.

### 5.2 Identity and relationships

Assign persistent global identifiers independently of names, dates, locations or branch membership. Preserve recorded names, variants, uncertain dates and places, and alternative identity hypotheses. Shared individuals retain one identity and a primary record custodian. Merges and splits must be traceable and reversible; do not silently discard superseded identifiers.

Represent biological, adoptive, legal, step, marriage, partnership, guardianship and other relevant relationships distinctly. Record uncertainty and evidence at relationship level. Derived relationships should not duplicate canonical assertions. Preserve historical kinship descriptions without inventing intermediate generations. Check chronological and structural consistency without treating anomalies as automatic disproof.

### 5.3 Branch classification

Classifications may overlap: Principal Historical, Subsidiary, Ancestral, Descendant, Associated, Geographical, Emigrant and Candidate. Connection status: Connected, Provisionally Connected, Disconnected or Connection Disputed. Continuity status: Continuing, Extinct or Undetermined; extinction must specify the lineage and scope concerned. Geography and classification may evolve without changing permanent identity.

## 6. Repository and canonical data

A dedicated GitHub repository shall be the persistent genealogical backend, separate from the existing Archive. It shall support human and machine reading, AI ingestion, version control, validation and future consumption by independent applications. It is not a website.

Initial proposed layout (FT02 may refine implementation details with FT01):

```text
family-tree/
  README.md
  AGENTS.md
  CHANGELOG.md
  governance/FTEP.md
  architecture/
    README.md
    branch-index.json
    connections.json
    master-map.md
  schemas/
  branches/
    nnn-XXX/
      README.md
      CHANGELOG.md
      branch.json
      individuals.json
      relationships.json
      evidence.md
      unresolved.md
      tree.md
  exports/
  validation/
```

Keep branch directories at a common level; encode genealogy in records, not filesystem nesting. Preserve stable paths or redirects when descriptive codes change. FT02 shall define canonical ownership of each record and avoid duplicate authoritative assertions. Branch indexes and connection records must have clearly defined ownership; generated views must not become independent sources of truth.

Use structured JSON and JSON Schema as initial preferred technologies. Define schemas before substantive ingestion, including identifiers, assertions, evidence associations, confidence, acceptance, provenance and revision metadata. Markdown supports human-readable context. ASCII/Unicode and Mermaid may serve as initial tree representations and progressively become generated outputs. GEDCOM interoperability shall be supported through exports without sacrificing richer canonical information.

The logical register domains remain MIR (Master Individual Register), GRR (Genealogical Relationship Register), FBR (Family Branch Register), UGR (Unresolved Genealogy Register) and GSR (Genealogical Submission Register). Implement these through integrated records and indexes rather than duplicate standalone registers. Restricted submissions and records must remain outside public history.

## 7. Research and integration workflow

1. Branch workspace consults the current repository revision and assesses evidence.
2. Branch workspace prepares a Genealogical Update Package (GUP), identifying origin, baseline revision, additions/corrections, relevant identifiers, evidence, confidence, unresolved issues and cross-branch impact.
3. FT02 checks existing identities, allocates individual and relationship identifiers, validates and identifies conflicts.
4. FT01 coordinates structural or cross-branch reconciliation where required; material unresolved decisions go to FT00/Owner.
5. FT02 integrates authorised records, records significant changes and confirms the resulting commit or revision.
6. Relevant workspaces resume from the integrated baseline.

Batch routine updates where useful. Initially FT02 prepares and integrates repository changes. Later branch workspaces may prepare proposed patches or pull requests, with central validation and integration. No automatic collection of conversation findings is assumed; use explicit handovers until a verified mechanism exists.

Git history preserves technical changes; repository and branch changelogs explain significant genealogical changes. Preserve corrections and superseded conclusions subject to privacy and lawful retention. FT02 shall maintain recoverability through periodic independent backups and tested restoration procedures.

## 8. Validation and continuity

Validate schemas, identifier uniqueness, references, canonical ownership, map reciprocity, ancestral cycles, evidence associations and potential chronological inconsistencies. Automated checks assist but do not establish genealogical truth. Introduce GitHub Actions and generated representations progressively where beneficial.

Root README and AI instructions shall explain navigation, authority, conventions and restrictions. Branch README files shall define scope, adjacent maps and required resources. A replacement workspace should be able to reconstruct its working baseline from repository records and outstanding work, without dependence on prior conversation memory. AI instructions are subordinate to Owner authority and privacy controls.

## 9. Privacy, submissions and publication

Living individuals are private by default. Restricted records, contact details, consent information, unpublished submissions and sensitive findings shall remain in separately controlled storage, not in public Git history. A private repository may be established if approved. Assess disclosure risks to living relatives even in historical records.

Record consent, permitted use and withdrawal requirements where applicable. Limit access and collect only necessary information. Review publication eligibility before any public commit; deletion from the current tree does not remove historical Git copies. Establish a response procedure for accidental disclosure and correction before public operation.

Public contributions shall be moderated proposals, not direct authoritative edits. Record provenance, permission and assessment; accept, reject or retain as provisional under the same evidence standards. Do not solicit private personal information through public issues. Licensing and rights to source material must be settled before public release. Owner approves publication policy and material exceptions.

## 10. Inter-project coordination

| Function | Boundary |
|---|---|
| Archaeology | Discovery of historical evidence |
| Acquisition and Archiving | Acquisition, cataloguing and preservation of sources |
| Historical Research | Historical interpretation |
| Family Tree | Genealogical identities, relationships and reconstruction |
| Website Management | Presentation and publication of approved information |

Formal coordination occurs through respective Project Orchestrators. Family Tree references authoritative source identifiers and does not establish a competing archive. Website development remains outside this Project; future website consumption shall use approved structured datasets or exports. A Website Liaison may be established later under Owner authority.

## 11. Establishment and initial baseline

Following approval and lock:

1. Establish the GitHub container and commit the approved FTEP as its foundational governance record. Confirm access, repository name, visibility and publication restrictions before committing content.
2. Bring FT02 online to establish repository conventions, schemas, validation and maintenance procedures; bring FT01 online when structural design and branch assessment require it. Coordinate their overlapping design responsibilities through FT00.
3. Assess existing genealogical material and archive references; identify candidate branches and initial boundaries without assuming connections.
4. Allocate identifiers, establish the Master Map of Maps and create branch directories and workspaces progressively.
5. Ingest and reconcile initial records, preserving source provenance and uncertainties. Validate the initial dataset and submit its baseline for Owner acceptance.
6. Continue substantive reconstruction and maintenance. Defer public contribution mechanisms, advanced automation and website integration until justified and authorised.

The establishment baseline shall identify repository revision, implemented schemas, allocated branches, outstanding issues, privacy arrangements and verified capabilities. No baseline is accepted merely because infrastructure exists.

## 12. Approval and lock

This document consolidates the establishment programme into one governing resource. It does not certify that repositories, workspaces, schemas, integrations or genealogical branches have already been established.

Project Owner approval was granted on 16 December 2026, establishing FTEP v1.0 as the locked governing baseline. FT00 shall coordinate implementation. Subsequent changes shall be versioned and approved where material.

---
End of FTEP v1.0 — approved and locked.
