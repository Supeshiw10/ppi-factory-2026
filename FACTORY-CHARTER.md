# Personalised Product Intelligence Factory – Factory Charter

## 1. Product Line

**Factory Name:** Personalised Product Intelligence Factory (PPI Factory)

**Purpose:** Build software products that help consumers understand food and personal care products before purchasing or using them.

**Initial Product Categories:**
- Food products – nutrition facts, ingredients and potential dietary concerns.
- Personal Care products – shampoo, creams, lotions and cosmetics, including ingredient information and skin compatibility.

**Primary Consumers:** Everyday consumers, people with dietary restrictions, and people with skin sensitivities.

**Out of Scope:** Medical diagnosis, prescribing treatments, guaranteeing product safety or authenticity without verified evidence, and replacing professional medical advice.

## 2. Intake

**Intake Channel:** GitHub Issues.

Every change request should include:
- Problem or opportunity.
- Intended user.
- Expected behaviour.
- Acceptance criteria.
- Relevant constraints.

Only requests with sufficient information will proceed to specification.

## 3. Definition of Done (DoD)

A change is complete only when:

1. The change proposal and specification are documented and approved.
2. Implementation tasks are completed according to the approved specification.
3. All automated tests pass using `bun test`.
4. The smoke check passes using `bun run smoke`.
5. SpecClaw verification completes without unresolved blockers.
6. Verification evidence and a summary are included in the Pull Request.
7. An authorised human reviewer approves the Pull Request.

## 4. Human Approval Gates

**Specification Approval:** The Factory Owner reviews and approves the specification before implementation. A human must confirm that product behaviour and user expectations are correctly understood.

**Product Safety Review:** Changes involving ingredient risk interpretation, nutrition guidance or health-related claims require appropriate human review. Automated systems cannot independently establish medical suitability or guarantee safety.

**Pull Request Approval:** The Factory Owner or designated reviewer must approve the final change. Automated tests cannot determine whether the implementation is appropriate for real users.

## 5. Success Measures

| Measure | Target | Week 1 Baseline |
|---|---|---|
| Automated test pass rate | 100% of required tests pass before merge | To be measured |
| First-attempt verification rate | At least 90% | To be measured |
| Change lead time | Reduce by 30% by Week 22 | To be measured from the first change |
| Fresh-clone reliability | Bootstrap and smoke check exit successfully | To be established in Week 1 |

Measurements will be recorded using test reports, SpecClaw verification reports, GitHub timestamps and fresh-clone execution evidence.

## 6. First Factory Increment

**First Change:** Create a basic Guest Mode entry and product category selection experience.

The user should be able to enter without registration and choose between Food and Personal Care.

The first increment will establish the foundation for future product scanning, ingredient analysis, personalised summaries and scan history.

## 7. Data and Privacy Principles

- Guest access should not require a real name or profile photo.
- Personal health and skin information must remain optional.
- Real patient or sensitive personal information must not be committed to the public repository.
- API keys, passwords and other secrets must never be committed.
- Product analysis must clearly communicate limitations and uncertainty.

## 8. Charter Ownership

**Factory Owner:** Individual project owner.

**Charter Status:** Initial Draft

**Review:** The charter will be updated as the factory evolves and new requirements are approved.