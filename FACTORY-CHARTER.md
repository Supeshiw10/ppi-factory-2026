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

## 6. First Factory Increment

**First Change:** Create a basic Guest Mode entry and product category selection experience.

The user should be able to:

- Enter the application without registration.
- Choose between Food and Personal Care categories.

This first increment will establish the foundation for future product scanning, ingredient analysis, personalised summaries and scan history.

The first increment will remain limited to the entry experience and category selection. Advanced scanning and personalised analysis will be introduced through later approved changes.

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

**Charter Status:** Version 1.0 – Initial Draft for Review.

**Review Frequency:** The charter will be reviewed when significant changes occur in the factory's product scope, intake process, quality standards or governance requirements.

## 9. Revision Log

| Version | Date | Changes | Status |
|---|---|---|---|
| v1.0 | 10 December 2026 | Initial Factory Charter created, covering product scope, intake process, Definition of Done, human approval gates, success measures, first factory increment and data privacy principles. | Initial Draft |

