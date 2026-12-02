# Ved Sanap · Design Notebook

BarCat Deals · CS 5001 Senior Design I · University of Cincinnati

**Team** · Brian Nguyen, Kaustubh Mathur, Ved Sanap, Meredith Bartel, Kiki Vasilev

**Advisor** · Dr. Hrishikesh Vinayak Bhide

**Design responsibility** · C3 Backend API Service and G1 Authentication and authorization

We began meeting September 16. Our [team contract](../Team_Contract.md) sets Wednesdays at 3 p.m. in Clifton Court Hall, with 1-2 hours scheduled. We reconstructed the [Wednesday agendas](../README.md#meeting-and-review-records) from commits and project records.

Weeks begin on Mondays. We estimate 3 hours most weeks.

## Week 01 · Aug 31 · Reconstructed

**Work and evidence.** Our dated project records begin with the [September 8 initial commit](https://github.com/BrianN45/Senior-Design/commit/1a2f28a).

**Decision or next action.** Our first recorded project scope appears in Week 2.

**Hours.** 3 h estimated.

## Week 02 · Sep 7 · Reconstructed

**Work and evidence.** I added my professional biography ([September 8 commit](https://github.com/BrianN45/Senior-Design/commit/49e97b6)). We set up the repository, recorded our roster, and drafted the [project description](../Project-Description.md).

**Decision or next action.** We focused the project on one place to compare nearby specials.

**Hours.** 3 h estimated.

## Week 03 · Sep 14 · Reconstructed

**Work and evidence.** I converted my professional biography to Markdown ([September 15 commit](https://github.com/BrianN45/Senior-Design/commit/54501dc)). We recorded our initial scope, [constraints](../Constraints.md), and Wednesday schedule.

**Wednesday, Sep 16 · Reconstructed agenda.** Set our meeting schedule, clarify the problem of comparing nearby specials, and review economic, social, and ethical constraints. [Team contract commit](https://github.com/BrianN45/Senior-Design/commit/d3b8c56) · [Project scope commit](https://github.com/BrianN45/Senior-Design/commit/ae74784)

**Decision or next action.** We framed the design around economic, social, and ethical constraints.

**Hours.** 3 h estimated.

## Week 04 · Sep 21 · Reconstructed

**Work and evidence.** We drafted four [user stories](../User_Stories.md) and a student browsing use case.

**Wednesday, Sep 23 · Reconstructed agenda.** Refine student and owner stories, walk through the browse flow, and define acceptance checks for age, freshness, and accessibility. [User stories commit](https://github.com/BrianN45/Senior-Design/commit/cb9dbd4)

**Decision or next action.** We included age-appropriate browsing, venue-owner submissions, and accessibility in the story baseline.

**Hours.** 3 h estimated.

## Week 05 · Sep 28 · Reconstructed

**Work and evidence.** We drafted the [D0 architecture](../Design_Diagrams/D0_Detailed_Design.md) and I1-I5.

**Wednesday, Sep 30 · Reconstructed agenda.** Sketch our D0 service boundaries and I1-I5, and trace how owner submissions and venue posts enter the feed. [D0 commit, Oct 2](https://github.com/BrianN45/Senior-Design/commit/53a1aa7)

**Decision or next action.** We use separate clients, a backend API, persistent storage, and a background ingestion pipeline.

**Hours.** 3 h estimated.

## Week 06 · Oct 5 · Reconstructed

**Work and evidence.** We documented the relational model, API contract, and technology choices in [D1](../Design_Diagrams/D1_Detailed_Design.md).

**Wednesday, Oct 7 · Reconstructed agenda.** Review D1's deal model, shared backend contracts, and the choice of PostgreSQL for durable background jobs. [D1 commit](https://github.com/BrianN45/Senior-Design/commit/2078264) · [Backend revisions](https://github.com/BrianN45/Senior-Design/commit/d4aecd8)

**Decision or next action.** We selected Flask, FastAPI, and PostgreSQL, with background jobs backed by the database.

**Hours.** 3 h estimated.

## Week 07 · Oct 12 · Reconstructed

**Work and evidence.** I took PR-01 for D2 edge-case coverage ([peer review action log](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items)). We developed [D2](../Design_Diagrams/D2_Detailed_Design.md) and recorded feedback in the [peer review action log](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items).

**Wednesday, Oct 14 · Reconstructed agenda.** Walk through D2 client and ingestion flows. Record peer review actions on source access, feed behavior, edge cases, references, and AI quality. [D2 commit](https://github.com/BrianN45/Senior-Design/commit/f2eb33b) · [Peer review notes](../Design_Diagrams/Peer_Review_Notes.md)

**Decision or next action.** We need coverage by component and error category, with a named handler for each edge case.

**Hours.** 3 h estimated.

## Week 08 · Oct 19 · Reconstructed

**Work and evidence.** We set October 21 as the follow-up date for the [peer review action log](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items).

**Wednesday, Oct 21 · Reconstructed agenda.** Follow up on our five peer review actions. Check access evidence, the today-versus-active example, and the proposed AI evaluation. [Scheduled review follow-up](../Design_Diagrams/Peer_Review_Notes.md#feedback-and-action-items)

**Decision or next action.** For PR-01, I need to map edge-case categories to components and handlers.

**Hours.** 3 h estimated.

## Week 09 · Oct 26 · Reconstructed

**Work and evidence.** My Task 03 in the [task list](../Planning/Tasklist.md) covers C3 and G1 contracts. The requirements register assigns me to coordinate funding, planning reconciliation, and performance approvals. We added the [planning package](../Planning/Planning.pdf), [requirements](../Requirements_Document.md), and [technical specification](../Technical_Specification.md).

**Wednesday, Oct 28 · Reconstructed agenda.** Align requirement IDs and interfaces, assign tasks and milestones, and record owners for open decisions. [Requirements and spec commit](https://github.com/BrianN45/Senior-Design/commit/38e9256) · [Task list commit](https://github.com/BrianN45/Senior-Design/commit/3e08bf3)

**Decision or next action.** We recorded a proposed network profile and refresh budget under OQ-07.

**Hours.** 5 h estimated.

## Week 10 · Nov 2 · Reconstructed

**Work and evidence.** We drafted the [test plan](../Test_Plan.md) with fixtures, pass criteria, and cases linked to requirements.

**Wednesday, Nov 4 · Reconstructed agenda.** Map tests to requirements and review fixtures for age gating, schedule limits, accessibility, and owner publication timing. [Test plan commit](https://github.com/BrianN45/Senior-Design/commit/6a4350b)

**Decision or next action.** We defined representative and optional larger test workloads.

**Hours.** 3 h estimated.

## Week 11 · Nov 9 · Reconstructed

**Work and evidence.** My Task 03 in the [planning package](../Planning/Planning.pdf) links backend and authentication constraints to ethics planning. We recorded responsible-use controls in the [ethics statement](../Ethics_Statement.md) and checked repository credentials in the [security audit](../Security_Audit.md).

**Wednesday, Nov 11 · Reconstructed agenda.** Review our responsible-use controls for alcohol offers, data retention, source permission, and credential handling. [Ethics and audit commit](https://github.com/BrianN45/Senior-Design/commit/e33d2ff)

**Decision or next action.** We use server-side age checks and enforce owner authority.

**Hours.** 3 h estimated.

## Week 12 · Nov 16 · Reconstructed

**Work and evidence.** We prepared the [slides](../Presentation/Senior-Design-Presentation.pptx), [run sheet](../Presentation/Run_Sheet.md), and [advisor feedback record](../Presentation/Advisor_Feedback.md). My assigned section was slides 5-6 on architecture and technology choices.

**Wednesday, Nov 18 · Reconstructed agenda.** Check our slide order, speaking handoffs, timing, and anticipated questions. Record advisor feedback. [Run sheet commit](https://github.com/BrianN45/Senior-Design/commit/1a6d03a) · [Advisor feedback](../Presentation/Advisor_Feedback.md)

**Decision or next action.** We assigned slide order, speaking handoffs, timing, and anticipated questions.

**Hours.** 4 h estimated.

## Week 13 · Nov 23 · Reconstructed

**Work and evidence.** We assembled our [design report](../README.md) and notebooks. The November 24 [export commit](https://github.com/BrianN45/Senior-Design/commit/db5d8c3) contains the report PDF.

**Wednesday, Nov 25 · Reconstructed agenda.** Review the report export, check design and test links, and compare weekly entries with the commit history. [Report export commit](https://github.com/BrianN45/Senior-Design/commit/db5d8c3) · [Contribution records](../README.md#individual-effort-evidence)

**Decision or next action.** Our [Budget](../README.md#9-budget) records zero expenses, donated items, or credits as of November 23. We plan to use a Claude plan with the budget still open. My assumed review focus was to check that the API and authentication diagrams agree with the session, authorization, and performance tests.

**Hours.** 3 h estimated.

## Week 14 · Nov 30 · Completed December 1

**Work and evidence.** We completed our report and notebook work on December 1. We reconciled the weekly estimates to 45 hours per member and checked the PDFs.

**Wednesday, Dec 2 · Submission checkpoint.** Use the completed report and notebook PDFs, check the repository revision, and check the status of the signed advisor form. [Report contents](../README.md#contents) · [Design notebooks](../README.md#7-self-assessment-essays)

**Decision or next action.** My handoff links the C3 API and G1 authentication contracts in the [technical specification](../Technical_Specification.md) to the authorization and performance cases in the [test plan](../Test_Plan.md).

**Hours.** 3 h estimated.

## Contribution summary

**Total hours.** 45 h estimated across 14 weeks.

My assignments cover C3/G1, peer action PR-01, and performance and release coordination. I prepared the architecture and technology portion of the presentation. We need to verify shared API contracts, server authority, and the performance profile. See our [shared contribution records](../README.md#individual-effort-evidence).
