# Personalised Product Intelligence Factory – Factory Charter

## 1. Product Line

**Factory Name:** Personalised Product Intelligence Factory (PPI Factory)

**Purpose:** Build software products that help consumers understand food and personal care products before purchasing or using them.

**Initial Product Categories:**
- **Food Products** – Nutrition facts, ingredients and potential dietary concerns.
- **Personal Care Products** – Shampoo, creams, lotions and cosmetics, including ingredient information and skin compatibility.

**Primary Consumers:** Everyday consumers, people with dietary restrictions, and people with skin sensitivities.

**Out of Scope:**
- Medical diagnosis or prescribing treatments.
- Guaranteeing product safety or authenticity without verified evidence.
- Replacing professional medical advice.
- Making unsupported health or product suitability claims.

## 2. Intake

**Intake Channel:** GitHub Issues.

Every change request should include:

- Problem or opportunity.
- Intended user.
- Expected behaviour.
- Acceptance criteria.
- Relevant constraints.

The Factory Owner reviews incoming requests and checks whether the information is sufficient.

Requests with missing or unclear information must be clarified before proceeding to specification.

Only approved requests will proceed to the specification stage.

## 3. Definition of Done (DoD)

A change is considered complete only when all the following conditions are satisfied:

1. The change proposal and specification are documented and approved by the Factory Owner.
2. Implementation tasks are completed according to the approved specification.
3. All required automated tests pass using `bun test`.
4. The smoke check passes using `bun run smoke`.
5. SpecClaw verification completes without unresolved blockers.
6. Verification evidence, including relevant test and verification results, is included in the Pull Request.
7. The Pull Request contains a clear summary of the implemented change.
8. An authorised human reviewer reviews and approves the Pull Request before merging.

## 4. Human Approval Gates

Human approval is required at important stages because automated systems cannot independently confirm business intent, professional suitability or accountability for decisions affecting users.

**4.1 Specification Approval**

- **Responsible Person:** Factory Owner.
- The Factory Owner reviews the proposal and specification before implementation.
- The reviewer confirms that the problem, intended user, expected behaviour and acceptance criteria are clearly understood.
- Implementation must not proceed until the specification is approved.

**4.2 Product Safety Review**

Changes involving nutrition interpretation, ingredient risks, dietary concerns, skin compatibility or health-related claims require appropriate human review.

- Nutrition-related claims should be reviewed by a suitably qualified nutrition or healthcare professional when necessary.
- Personal care ingredient and skin compatibility claims should be reviewed by a person with relevant ingredient or product safety expertise when necessary.
- Reviewers must assess the evidence, limitations and uncertainty behind the proposed information.
- Automated systems must not independently make medical decisions, guarantee safety or establish that a product is suitable for every individual.

**4.3 Pull Request Approval**

- **Responsible Person:** Factory Owner or designated authorised reviewer.
- The reviewer checks implementation quality, specification alignment, test results and verification evidence.
- Changes involving product safety must also satisfy the relevant safety review requirements.
- The Pull Request must receive human approval before merging.

## 5. Success Measures

The factory will use the following measures to evaluate delivery quality, verification reliability and development efficiency.

| Measure | Target | Week 1 Baseline | Evidence |
|---|---|---|---|
| Automated test pass rate | 100% of required automated tests pass before merge | To be recorded from the first test run | `bun test` output |
| First-attempt verification rate | At least 90% of changes pass verification on the first attempt | To be measured from Week 1 verification runs | SpecClaw verification reports |
| Change lead time | Reduce average change lead time by 30% by Week 22 compared with the Week 1 baseline | To be calculated from the first completed change | GitHub Issue and Pull Request timestamps |
| Fresh-clone reliability | Bootstrap and smoke check complete successfully in a fresh clone | To be recorded during Week 1 | Fresh-clone execution evidence |

**Measurement Approach:**

- Test pass rate will be calculated using the required automated test results.
- First-attempt verification rate will be calculated from the number of changes passing verification without a retry.
- Change lead time will be measured from the start of an approved change to its completed Pull Request.
- Fresh-clone reliability will be checked by cloning the repository into a clean environment and running the documented setup and smoke-check commands.

Week 1 baseline values will be recorded using actual execution results and evidence. Targets will be reviewed as the factory develops.

## 6. Staged Implementation Roadmap and First Factory Increment

The overall goal is an AI-powered product intelligence platform. It will be delivered in five stages through six changes rather than one large change, as recorded in ADR-001 §6. Each change stays within the 400-line Pull Request limit without a size waiver, so Stage 1 is delivered as two changes:

| Stage | Change | Scope | Additional human gates |
|---|---|---|---|
| 1 | **001** | Guest Mode entry and Food and Personal Care category selection | Specification approval; review of draft notice wording before release |
| 1 | **002** | Product image upload (photos processed on the device only) | Specification approval; review of draft privacy notice before release |
| 2 | **003** | AI product identification and information extraction | Approval of the AI provider and its data-handling terms |
| 3 | **004** | Results screen and extracted information validation | Review of user-facing results wording |
| 4 | **005** | Food product analysis | Product Safety Review (§4.2) |
| 5 | **006** | Personal Care product analysis | Product Safety Review (§4.2) |

Each change follows the full intake, proposal, specification approval, verification and Pull Request approval process in this charter. Changes 003–006 are planned and are not approved until their own proposals are approved.

**First Increment (Stage 1: changes 001 and 002):** Create the Guest Mode entry and product category selection experience (001), then the product image upload experience (002).

The user should be able to:

- Enter the application without registration (001).
- Choose between Food and Personal Care categories (001).
- Capture or upload product images, which are validated and prepared for identification on the device (002).

This first increment establishes the foundation for AI product identification, results, product analysis and, later, personalised summaries and scan history.

The first increment does not identify or analyse products and makes no product, health or safety statements. Those capabilities are introduced through the later approved changes listed above.

## 7. Data and Privacy Principles

- Guest access must not require a real name or profile photo.
- Personal health and skin information must remain optional.
- Real patient information and sensitive personal data must not be committed to the public repository.
- API keys, passwords, access tokens and other secrets must never be committed to the repository.
- Only synthetic or non-sensitive sample data should be used in public development and testing.
- Product analysis must clearly communicate limitations, uncertainty and the evidence behind its conclusions.
- Personal information must only be collected when necessary for an explicitly defined feature and handled with appropriate protection.

## 8. Charter Ownership and Review

**Factory Owner:** Project Owner.

**Responsibilities of the Factory Owner:**
- Review and prioritise incoming change requests.
- Approve specifications before implementation.
- Ensure required human review takes place for safety-related changes.
- Review verification evidence and approve Pull Requests.
- Maintain and update this Factory Charter when approved changes affect factory policies or direction.

**Charter Status:** Version 1.1 – Draft for Review.

**Review Frequency:** The charter will be reviewed when significant changes occur in the factory's product scope, intake process, quality standards or governance requirements.

## 9. Revision Log

| Version | Date | Changes | Status |
|---|---|---|---|
| v1.0 | 10 December 2026 | Initial Factory Charter created, covering product scope, intake process, Definition of Done, human approval gates, success measures, first factory increment and data privacy principles. | Initial Draft |
| v1.1 | 11 December 2026 | §6 replaced with the staged implementation roadmap for the AI-powered platform: five stages delivered through six changes (Stage 1: 001 Guest Mode and category selection, 002 product image upload; Stage 2: 003 AI identification and extraction; Stage 3: 004 results and extracted information validation; Stage 4: 005 Food analysis; Stage 5: 006 Personal Care analysis). The first increment now includes product image upload, split across two changes to respect the 400-line Pull Request limit. Aligned with ADR-001 §6 and DESIGN-NOTE §5. | Draft for Review |

