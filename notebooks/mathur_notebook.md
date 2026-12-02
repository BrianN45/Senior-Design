# Kaustubh Mathur · Design Notebook

BarCat Deals · CS 5001 Senior Design I · University of Cincinnati

**Team** · Brian Nguyen, Kaustubh Mathur, Ved Sanap, Meredith Bartel, Kiki Vasilev

**Advisor** · Dr. Hrishikesh Vinayak Bhide

**Design responsibility** · C2 Owner Web Portal and QA coordination

We began meeting September 16. Our [team contract](../Team_Contract.md) sets Wednesdays at 3 p.m. in Clifton Court Hall, with 1-2 hours scheduled. We reconstructed the [Wednesday agendas](../README.md#meeting-and-review-records) from commits and project records.

Weeks begin on Mondays. We estimate 3 hours most weeks.

## Week 01 · Aug 31 · Reconstructed

**Work and evidence.** Our dated project records begin with the [September 8 initial commit](https://github.com/BrianN45/Senior-Design/commit/1a2f28a).

**Decision or next action.** Our first recorded project scope appears in Week 2.

**Hours.** 3 h estimated.

## Week 02 · Sep 7 · Reconstructed

**Work and evidence.** I added my professional biography ([September 8 commit](https://github.com/BrianN45/Senior-Design/commit/9ec17f8)). We set up the repository, recorded our roster, and drafted the [project description](../Project-Description.md).

**Decision or next action.** We focused the project on one place to compare nearby specials.

**Hours.** 3 h estimated.

## Week 03 · Sep 14 · Reconstructed

**Work and evidence.** We recorded our initial scope, [constraints](../Constraints.md), and Wednesday schedule.

**Wednesday, Sep 16 · Reconstructed agenda.** Set our meeting schedule, clarify the problem of comparing nearby specials, and review economic, social, and ethical constraints. [Team contract commit](https://github.com/BrianN45/Senior-Design/commit/d3b8c56) · [Project scope commit](https://github.com/BrianN45/Senior-Design/commit/ae74784)

**Decision or next action.** We framed the design around economic, social, and ethical constraints.

**Hours.** 3 h estimated.

## Week 04 · Sep 21 · Reconstructed

**Work and evidence.** I added and refined our stories and use cases ([initial stories](https://github.com/BrianN45/Senior-Design/commit/8e3426e), [story revisions](https://github.com/BrianN45/Senior-Design/commit/cb9dbd4)). We drafted four [user stories](../User_Stories.md) and a student browsing use case.

**Wednesday, Sep 23 · Reconstructed agenda.** Refine student and owner stories, walk through the browse flow, and define acceptance checks for age, freshness, and accessibility. [User stories commit](https://github.com/BrianN45/Senior-Design/commit/cb9dbd4)

**Decision or next action.** I documented an owner-submission case and testable stakeholder criteria.

**Hours.** 3 h estimated.

## Week 05 · Sep 28 · Reconstructed

**Work and evidence.** We drafted the [D0 architecture](../Design_Diagrams/D0_Detailed_Design.md) and I1-I5.

**Wednesday, Sep 30 · Reconstructed agenda.** Sketch our D0 service boundaries and I1-I5, and trace how owner submissions and venue posts enter the feed. [D0 commit, Oct 2](https://github.com/BrianN45/Senior-Design/commit/53a1aa7)

**Decision or next action.** We use separate clients, a backend API, persistent storage, and a background ingestion pipeline.

**Hours.** 3 h estimated.

## Week 06 · Oct 5 · Reconstructed

**Work and evidence.** I revised the D1 stack, backend, jobs, and hosting sections ([technology choices](https://github.com/BrianN45/Senior-Design/commit/cc052a2), [backend revisions](https://github.com/BrianN45/Senior-Design/commit/d4aecd8)). We documented the relational model, API contract, and technology choices in [D1](../Design_Diagrams/D1_Detailed_Design.md).

**Wednesday, Oct 7 · Reconstructed agenda.** Review D1's deal model, shared backend contracts, and the choice of PostgreSQL for durable background jobs. [D1 commit](https://github.com/BrianN45/Senior-Design/commit/2078264) · [Backend revisions](https://github.com/BrianN45/Senior-Design/commit/d4aecd8)

**Decision or next action.** I documented FastAPI and the database-backed job approach.

**Hours.** 3 h estimated.

## Week 07 · Oct 12 · Reconstructed

**Work and evidence.** I took PR-05 to define the extraction evaluation with the ingestion owner ([peer review action log](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items)). We developed [D2](../Design_Diagrams/D2_Detailed_Design.md) and recorded feedback in the [peer review action log](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items).

**Wednesday, Oct 14 · Reconstructed agenda.** Walk through D2 client and ingestion flows. Record peer review actions on source access, feed behavior, edge cases, references, and AI quality. [D2 commit](https://github.com/BrianN45/Senior-Design/commit/f2eb33b) · [Peer review notes](../Design_Diagrams/Peer_Review_Notes.md)

**Decision or next action.** We need ambiguous and missing-field examples and an approval step before publication.

**Hours.** 3 h estimated.

## Week 08 · Oct 19 · Reconstructed

**Work and evidence.** We set October 21 as the follow-up date for the [peer review action log](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items).

**Wednesday, Oct 21 · Reconstructed agenda.** Follow up on our five peer review actions. Check access evidence, the today-versus-active example, and the proposed AI evaluation. [Scheduled review follow-up](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items)

**Decision or next action.** For PR-05, I need to outline the evaluation checklist and cover the manual-publication path.

**Hours.** 3 h estimated.

## Week 09 · Oct 26 · Reconstructed

**Work and evidence.** My Task 02 in the [task list](../Planning/Tasklist.md) covers owner price policy and submission validation. We added the [planning package](../Planning/Planning.pdf), [requirements](../Requirements_Document.md), and [technical specification](../Technical_Specification.md).

**Wednesday, Oct 28 · Reconstructed agenda.** Align requirement IDs and interfaces, assign tasks and milestones, and record owners for open decisions. [Requirements and spec commit](https://github.com/BrianN45/Senior-Design/commit/38e9256) · [Task list commit](https://github.com/BrianN45/Senior-Design/commit/3e08bf3)

**Decision or next action.** We propose a message for missing owner prices and hold automated offers with missing prices under OQ-03.

**Hours.** 5 h estimated.

## Week 10 · Nov 2 · Reconstructed

**Work and evidence.** The [test schedule](../Test_Plan.md#7-test-schedule) assigns me to coordinate evidence and links the owner cases to Task 02. We drafted the [test plan](../Test_Plan.md) with fixtures, pass criteria, and cases linked to requirements.

**Wednesday, Nov 4 · Reconstructed agenda.** Map tests to requirements and review fixtures for age gating, schedule limits, accessibility, and owner publication timing. [Test plan commit](https://github.com/BrianN45/Senior-Design/commit/6a4350b)

**Decision or next action.** We plan to test omission, authority, rollback, and visibility in TC-005/012.

**Hours.** 3 h estimated.

## Week 11 · Nov 9 · Reconstructed

**Work and evidence.** We recorded responsible-use controls in the [ethics statement](../Ethics_Statement.md) and checked repository credentials in the [security audit](../Security_Audit.md).

**Wednesday, Nov 11 · Reconstructed agenda.** Review our responsible-use controls for alcohol offers, data retention, source permission, and credential handling. [Ethics and audit commit](https://github.com/BrianN45/Senior-Design/commit/e33d2ff)

**Decision or next action.** We limit personal data and require approved access, funding, and quality checks before enabling automation.

**Hours.** 3 h estimated.

## Week 12 · Nov 16 · Reconstructed

**Work and evidence.** We prepared the [slides](../Presentation/Senior-Design-Presentation.pptx), [run sheet](../Presentation/Run_Sheet.md), and [advisor feedback record](../Presentation/Advisor_Feedback.md). My assigned section was slides 3-4 on the application and user stories.

**Wednesday, Nov 18 · Reconstructed agenda.** Check our slide order, speaking handoffs, timing, and anticipated questions. Record advisor feedback. [Run sheet commit](https://github.com/BrianN45/Senior-Design/commit/1a6d03a) · [Advisor feedback](../Presentation/Advisor_Feedback.md)

**Decision or next action.** We assigned slide order, speaking handoffs, timing, and anticipated questions.

**Hours.** 4 h estimated.

## Week 13 · Nov 23 · Reconstructed

**Work and evidence.** We assembled our [design report](../README.md) and notebooks. The November 24 [export commit](https://github.com/BrianN45/Senior-Design/commit/db5d8c3) contains the report PDF.

**Wednesday, Nov 25 · Reconstructed agenda.** Review the report export, check design and test links, and compare weekly entries with the commit history. [Report export commit](https://github.com/BrianN45/Senior-Design/commit/db5d8c3) · [Contribution records](../README.md#individual-effort-evidence)

**Decision or next action.** Our [Budget](../README.md#9-budget) records zero expenses, donated items, or credits as of November 23. We plan to use a Claude plan with the budget still open. My assumed review focus was to trace the owner submission flow from the portal design to missing-price and publication timing tests.

**Hours.** 3 h estimated.

## Week 14 · Nov 30 · Completed December 1

**Work and evidence.** We completed our report and notebook work on December 1. We reconciled the weekly estimates to 45 hours per member and checked the PDFs.

**Wednesday, Dec 2 · Submission checkpoint.** Use the completed report and notebook PDFs, check the repository revision, and check the status of the signed advisor form. [Report contents](../README.md#contents) · [Design notebooks](../README.md#7-self-assessment-essays)

**Decision or next action.** My handoff links the owner workflow in the [technical specification](../Technical_Specification.md) to the price and publication timing cases in the [test plan](../Test_Plan.md).

**Hours.** 3 h estimated.

## Contribution summary

**Total hours.** 45 h estimated across 14 weeks.

My dated work covers user stories and D1 technology decisions. I own the owner workflow, price-policy review, extraction evaluation input, and acceptance evidence coordination. We need to settle price completeness and measure end-to-end publication timing. See our [shared contribution records](../README.md#individual-effort-evidence).
