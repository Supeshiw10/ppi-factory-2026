# Design Note — L1: Intent and Specification

**Project:** Personalised Product Intelligence Factory (PPI Factory)  
**Layer:** L1 — Intent and Specification  
**Status:** Draft for Review  
**Date:** 10 December 2026  
**Related:** [FACTORY-CHARTER.md](FACTORY-CHARTER.md)

## 1. Design Question

How does a product-related request become clear, actionable input that our factory can plan, build, verify and deliver?

The factory needs a structured way to understand user problems, define expected product behaviour and convert requests into small changes that can be implemented and tested without guessing.

## 2. Three Answers at Three Scales

| Reference System | How it handles intent | Why this approach fits its scale |
|---|---|---|
| **SpecClaw — A Line** | Each request becomes a numbered change directory. It follows a structured lifecycle using artefacts such as proposals, specifications, designs, tasks and verification reports. | A single repository and a small number of human reviewers can manage detailed specifications and review each change. |
| **MCD — A Fleet** | Projects maintain proposed work in `GOALS.md`. A clarity scorer identifies vague requests before agents work on them. Existing SpecClaw state can also be used as backlog information. | A fleet operator cannot manually review every request, so automated clarity checks help manage work across multiple projects. |
| **Agent Nexus — A Platform** | Intent is represented using a schema-validated, versioned agent DSL. It can enter through direct submission or a guided AI builder and is stored as a Draft in the Registry. | Multiple tenants and services need a structured and validated representation of intent that can be consumed consistently. |

**Reference note:** These descriptions follow the Week 01 Reference Systems learning material. The detailed implementation paths and source documents should be checked against the original reference repositories and documentation before making implementation-level claims.

## 3. Our Intake Decision

**Selected intake channel: GitHub Issues**

GitHub Issues will be the main entry point for requests to the Personalised Product Intelligence Factory.

Each request should contain:

- Problem or opportunity.
- Intended user.
- Expected behaviour.
- Acceptance criteria.
- Relevant constraints.

The Factory Owner reviews incoming requests and checks whether enough information is available.

Requests that need clarification are returned for additional information. Ready requests can proceed to the SpecClaw proposal stage.

### Request Flow

1. A user or stakeholder submits a GitHub Issue.
2. The Factory Owner reviews and categorises the request.
3. Missing information is requested where necessary.
4. An accepted request is prepared for SpecClaw.
5. The request moves through specification, planning, implementation and verification.
6. A human reviewer approves the final Pull Request.

## 4. Why GitHub Issues?

GitHub Issues provides a simple way to record, organise and track requests within the same repository used for development.

It also provides traceability between the original request, implementation work and the final Pull Request.

### Alternatives Considered

| Alternative | Advantage | Limitation |
|---|---|---|
| Email | Easy for non-technical users | Difficult to maintain structured request tracking |
| Microsoft Forms | Structured information collection | Requires an additional integration or manual transfer |
| Direct chat messages | Convenient for quick communication | Requests can become difficult to track and audit |
| GitHub Issues | Connected to repository and Pull Requests | Some users may need help using GitHub |

GitHub Issues was selected because it keeps requests and development evidence connected in one place.

## 5. Closest Reference System

Our intake approach is closest to **SpecClaw**.

Like SpecClaw, our factory uses a structured repository-based workflow where requests become documented changes with clear specifications, tasks and verification evidence.

Human approval remains important because automated checks cannot independently decide whether a product-related feature is appropriate, understandable and safe for its intended users.

## 6. Human Approval

The Factory Owner reviews specifications before implementation.

Changes involving nutrition guidance, ingredient risk interpretation, personal health information or product safety claims require appropriate human review.

Pull Requests must also receive approval from an authorised reviewer before merging.

## 7. Trade-offs and Limitations

GitHub Issues provides traceability and a simple starting point, but it may not be convenient for every consumer.

The initial factory will therefore use GitHub Issues as its internal development intake rather than requiring every app user to create a GitHub account.

Future intake integrations may be considered if request volume or operational needs justify them.

## 8. Conclusion

The Personal