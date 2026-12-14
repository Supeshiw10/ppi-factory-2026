# Design Note — L1: Intent and Specification

**Project:** Personalised Product Intelligence Factory (PPI Factory)
**Layer:** L1 — Intent and Specification
**Status:** Draft for Review
**Date:** 10 December 2026
**Revised:** 11 December 2026. §5, §8 and §9 updated for the staged implementation plan (ADR-001 §6).
**Related:** [FACTORY-CHARTER.md](FACTORY-CHARTER.md) | [ADR-001.md](docs/adr/ADR-001.md)

## 1. Design Question

How does a product-related request become clear, actionable input that our factory can plan, build, verify and deliver?

The Personalised Product Intelligence Factory needs a structured way to understand user problems, identify the intended users, define expected product behaviour and convert requests into small changes that can be implemented and tested without guessing.

The intake process should ensure that every accepted request has sufficient information to create a clear specification and measurable acceptance criteria.

## 2. Three Answers at Three Scales

Different reference systems handle intent differently depending on the scale and complexity of the factory.

| Reference System | How it handles intent | Why this approach fits its scale |
|---|---|---|
| **SpecClaw — A Line** | Each request becomes a numbered change directory. It follows a structured lifecycle using artefacts such as proposals, specifications, designs, tasks and verification reports. | A single repository and a small number of human reviewers can manage detailed specifications and review each change. |
| **MCD — A Fleet** | Projects maintain proposed work in `GOALS.md`. A clarity scorer identifies vague requests before agents work on them. Existing SpecClaw state can also be used as backlog information. | A fleet operator cannot manually review every request, so automated clarity checks help manage work across multiple projects. |
| **Agent Nexus — A Platform** | Intent is represented using a schema-validated, versioned agent DSL. It can enter through direct submission or a guided AI builder and is stored as a Draft in the Registry. | Multiple tenants and services need a structured and validated representation of intent that can be consumed consistently. |

**Reference scope:** These descriptions follow the Week 01 Reference Systems learning material, particularly the sections covering the three systems at a glance and L1: Intent and Specification. Exact implementation paths and detailed source references should be validated against the supplied Reference Systems guide and original repositories before making implementation-level claims.

### 2.1 Comparison

The three systems demonstrate different approaches to accepting and managing intent:

- **SpecClaw:** Focuses on structured changes within an individual repository.
- **MCD:** Focuses on managing work across multiple projects using clarity checks and backlog information.
- **Agent Nexus:** Focuses on standardising intent across a platform through a validated and versioned representation.

The main difference is the scale at which each system operates and how much structure or automation is needed to manage incoming requests.

## 3. Our Intake Decision

**Selected intake channel: GitHub Issues**

GitHub Issues will be the main internal entry point for change requests to the Personalised Product Intelligence Factory.

Each request should contain the following minimum information:

1. **Problem or opportunity:** What problem needs to be solved?
2. **Intended user:** Who will benefit from the change?
3. **Expected behaviour:** What should the product do?
4. **Acceptance criteria:** How will we determine that the change works correctly?
5. **Relevant constraints:** Are there technical, privacy, safety or business limitations?

The Factory Owner reviews incoming requests and determines whether sufficient information is available.

Requests that are unclear or incomplete will be returned for clarification. Only requests that meet the minimum information requirements will proceed to the SpecClaw proposal stage.

### 3.1 Request Flow

1. A user or stakeholder submits a change request through GitHub Issues.
2. The Factory Owner reviews and categorises the request.
3. Missing or unclear information is identified and clarification is requested.
4. An accepted request is prepared for the SpecClaw proposal stage.
5. The request moves through specification, planning, implementation and verification.
6. Verification evidence is included in the Pull Request.
7. An authorised human reviewer reviews and approves the final Pull Request before merging.

## 4. Why GitHub Issues?

GitHub Issues was selected because it provides a simple and traceable way to record, organise and manage change requests within the same repository used for development.

It also supports traceability between the original request, implementation work and the final Pull Request.

Keeping requests and development artefacts together makes it easier to understand why a change was introduced and how it was verified.

### 4.1 Alternatives Considered for Intake

| Alternative | Advantage | Limitation |
|---|---|---|
| Email | Easy for non-technical users to communicate requests. | Difficult to maintain structured request tracking and traceability. |
| Microsoft Forms | Allows structured information collection. | Requires additional integration or manual transfer into the development workflow. |
| Direct chat messages | Convenient for quick communication. | Requests can become difficult to track, prioritise and audit. |
| GitHub Issues | Connected to the repository, development work and Pull Requests. | Some non-technical users may need assistance using GitHub. |

**Decision:** GitHub Issues is the most suitable starting point because the factory is initially operating through a single repository and needs a transparent, traceable intake process.

The limitation for non-technical users will be managed by allowing the Factory Owner to record requests on behalf of stakeholders when necessary. App consumers will not need GitHub accounts to use the product.

## 5. Product Line Decision and Trade-offs

The factory considered three possible product-line directions.

| Product Line Option | Advantages | Limitations |
|---|---|---|
| Food Intelligence only | Narrower initial scope and a clear focus on nutrition and food ingredients. | Does not support consumers who need personal care ingredient information. |
| Personal Care Intelligence only | Focuses on ingredients, skin compatibility and personal care products. | Excludes food-related product information and dietary concerns. |
| Food and Personal Care Intelligence | Supports two related consumer needs through one product intelligence approach. | Broader scope creates additional complexity in ingredient analysis, personalisation and validation. |

**Selected Product Line: Food and Personal Care Intelligence**

The factory will support both food and personal care product information. These categories share a common objective: helping consumers understand products before purchasing or using them.

The decision allows the factory to establish a reusable foundation for product identification, ingredient information and personalised summaries.

However, the broader scope introduces additional complexity. Food nutrition analysis and personal care ingredient compatibility require different evaluation rules and appropriate review processes.

To manage this risk, the AI-powered platform will be delivered in five stages through six smaller changes rather than one large change (ADR-001 §6). Each change stays within the 400-line Pull Request limit, so Stage 1 is delivered as two changes:

| Stage | Change | Scope |
|---|---|---|
| 1 | 001 | Guest Mode entry and Food and Personal Care category selection |
| 1 | 002 | Product image upload (photos processed on the device only) |
| 2 | 003 | AI product identification and information extraction |
| 3 | 004 | Results screen and extracted information validation |
| 4 | 005 | Food product analysis |
| 5 | 006 | Personal Care product analysis |

The first factory increment (Stage 1: changes 001 and 002) is limited to the entry experience, category selection and preparing product images for identification on the device. It does not identify or analyse products. Each change goes through its own intake, proposal, specification approval and verification. Product Safety Review applies separately to the Food (005) and Personal Care (006) analysis changes.

## 6. Closest Reference System

Our intake approach is closest to **SpecClaw — A Line**.

Like SpecClaw, our factory uses a structured repository-based workflow where requests become documented changes with clear specifications, implementation tasks and verification evidence.

This approach is appropriate for the factory's current scale because it operates through one repository with a Factory Owner who can review each incoming request.

We are not initially adopting the fleet-wide clarity-scoring approach of MCD or the platform-level validated agent DSL approach of Agent Nexus.

Those approaches may become useful if the factory expands to multiple independent projects, teams or tenants. Introducing that complexity at the beginning would add unnecessary operational overhead.

## 7. Human Approval and Responsibility

Automated systems can help structure requests, generate specifications and verify technical requirements. However, they cannot independently take responsibility for decisions that require human judgement, professional expertise or an understanding of real user needs.

The following human approval points are therefore required:

**Specification Approval**
- The Factory Owner reviews and approves the specification before implementation.
- A human must confirm that the requested behaviour reflects the actual user need and business intent.

**Product Safety Review**
- Changes involving nutrition guidance, ingredient risk interpretation, personal health information or product safety claims require appropriate human review.
- Nutrition-related claims may require review by a suitably qualified nutrition or healthcare professional.
- Personal care ingredient and skin compatibility claims may require review by a person with relevant ingredient or product safety expertise.
- Automated analysis cannot independently establish medical suitability or guarantee product safety.

**Pull Request Approval**
- The Factory Owner or an authorised reviewer must approve the final Pull Request.
- Automated tests cannot independently determine whether a feature is appropriate, understandable and responsible for real users.

## 8. Trade-offs and Limitations

The selected intake approach provides several benefits:

- Requests remain connected to the source repository.
- Requirements and acceptance criteria are documented.
- Implementation work can be traced back to the original request.
- Pull Requests provide a clear record of implementation and review.
- The process is simple enough for a single-repository factory.

However, some limitations remain:

- GitHub Issues may not be convenient for every consumer or non-technical stakeholder.
- The Factory Owner must manually review and clarify requests.
- Request quality depends on the completeness of the submitted information.
- Supporting both Food and Personal Care categories increases the complexity of product analysis and validation.
- AI-based identification and extraction can misread product labels, so uncertain or unavailable information must be shown explicitly rather than guessed.
- The staged plan means early changes deliver limited end-user value until identification, results and analysis are in place.

The initial factory will therefore use GitHub Issues as its internal development intake rather than requiring every application user to create a GitHub account.

Future intake integrations or automated request-quality checks may be considered if request volume and operational needs justify them.

## 9. Conclusion

The Personalised Product Intelligence Factory will use GitHub Issues as its initial intake channel and follow a structured, repository-based workflow inspired by SpecClaw.

The selected product line will cover Food and Personal Care Intelligence. The overall goal is an AI-powered product intelligence platform, delivered in five stages through six changes. The first increment (Stage 1, changes 001 and 002) covers Guest Mode entry, product category selection and product image upload. AI identification and extraction, results and validation, Food analysis and Personal Care analysis follow as separately approved changes.

This decision provides a practical starting point while keeping the factory's workflow understandable, traceable and verifiable.

The factory will retain human approval at specification, product safety and Pull Request stages to ensure that automated implementation remains aligned with user needs and responsible product information.

As the factory grows, its intake process and product scope can be reviewed and expanded based on actual evidence and operational requirements.

## 10. References

- Week 01 Learning Material: *What a Software Factory Is* — Module 3, “Three Answers at Three Scales”.
- Week 01 Reference Systems Guide — “The Three Systems at a Glance”.
- Week 01 Reference Systems Guide — “L1: Intent and Specification”.
- Week 01 Challenge: *Charter Your Factory and Ship Through One* — Design Note deliverable and R1–R7 requirements.
- SpecClaw reference materials — change lifecycle and structured change artefacts.
- MCD reference materials — `GOALS.md` and clarity-scoring approach.
- Agent Nexus reference materials — agent DSL and Registry Draft approach.

**Note:** Exact page numbers, repository paths and implementation-level citations should be added after checking the original reference materials.