# Sprint 3 Report (November–December 2026)

**Project:** SproutMe capstone\
**Team:** Seth Aguilar, Warren Christian, Quinnlan McCarthy, Itay Shemesh

SproutMe assigns work continuously through its private Jira project. For this course report, Sprint 3 covers work from November through early December 2026. The team's objectives were to finish open assignments from Sprint 2, fix production issues, and continue attending regular client standups. Sprint 3 progress is presented in Section 5 of the Final Presentation, so there is no separate Sprint 3 video.

## GitHub Link

[https://github.com/wlchrist/sproutme-capstone](https://github.com/wlchrist/sproutme-capstone)

## What's New (User Facing)

- Merchants can now connect a Shopify store to SproutMe. New screens let them connect, manage, and switch between connected stores.
- SproutMe now handles Shopify's required notifications, including app uninstalls and requests to delete or export customer data.
- Merchants who open SproutMe from their Shopify admin will no longer need to type their store's address. This change is waiting for review.
- The Media Buying Campaign Table no longer shows menu buttons that should have been removed.
- New companies can pick a plan, enter a card, and subscribe during sign-up through Stripe. This is built but switched off until the team turns it on.
- The Currency field now filters as you type, and the Google Ads folder list now matches the account list.
- The ad metrics report keeps its server-generated PDF download.

## Work Summary (Developer Facing)

The team kept the same process as Sprint 2. Members reported progress at client standups, picked up new assignments from Jira, and opened pull requests for human review.

Quinnlan spent the whole sprint on the Shopify integration. He merged the store connection screens (November 8), added tests for them (November 11), and merged support for Shopify's required notifications (November 13). He also moved the settings for SproutMe's two Shopify apps into the codebase so they are reviewed like other code (merged November 20). Two follow-up pull requests are open: one syncs those settings to Shopify after a person approves them, and one lets merchants connect without typing their store address.

Itay was waiting on a new repository for his next assignment, which was finished this week. While waiting, he fixed production bugs. He removed menu buttons from the Media Buying Campaign Table and refactored and cleaned up old SproutMe Control code.

Seth renamed "agency" to "business manager" across the code (merged November 12). The rename touched 287 files and did not change how the product behaves. He then added Stripe billing to sign-up in three pull requests: the database tables and the receiver for Stripe's payment notifications (November 18), the server side for plans, billing status, and a sign-up step that waits for payment confirmation (November 19), and the plan, card, and subscribe screens (December 1). Billing is switched off until the team enables it. On December 2 he made two small fixes: the Currency field now filters as you type, and the Google Ads folder list matches the account list.

Warren continued to own the PDF download feature for the ad metrics report.

## Unfinished Work

- Two of Quinnlan's Shopify pull requests (settings sync and easier connecting) are waiting for review.
- Itay's new repository is now ready, so his next assignment starts there.
- Stripe billing is merged but switched off until the team enables it.

Items leave the Jira board after Human Testing, so the board cannot give a total count of completed work. Production deployment status is tracked by SproutMe and was not verified for every item in this report.

## Completed Issues/User Stories

| Assigned member | Completed work | Status |
| --- | --- | --- |
| Quinnlan McCarthy | Shopify store connection screens, with tests | Merged Nov 8; tests merged Nov 11 |
| Quinnlan McCarthy | Shopify required notifications (uninstalls, customer data deletion and export) | Merged Nov 13 |
| Quinnlan McCarthy | Shopify app settings kept in the codebase | Merged Nov 20 |
| Seth Aguilar | Renamed "agency" to "business manager" across the code (287 files, no behavior change) | Merged Nov 12 |
| Seth Aguilar | Stripe billing during sign-up: database tables and payment notifications, server-side plans and billing status, and plan, card, and subscribe screens | Merged Nov 18, Nov 19, and Dec 1; switched off until enabled |
| Seth Aguilar | Currency field filters as you type; Google Ads folder list matches the account list | Merged Dec 2 |
| Itay Shemesh | Removed menu buttons from the Media Buying Campaign Table | Production bug fix |
| Itay Shemesh | Refactored and cleaned up old SproutMe Control code | Production cleanup |
| Warren Christian | Server-side PDF download for the ad metrics report | Carried over from Sprint 2 |

## Incomplete Issues/User Stories

| Assigned member | Work remaining |
| --- | --- |
| Quinnlan McCarthy | Settings sync to Shopify and easier store connection, both open and waiting for review |
| Itay Shemesh | Next assignment in the new repository |
| Seth Aguilar | No open pull requests. Stripe billing still needs to be turned on. |

## Code Files for Review

**Restricted by the SproutMe NDA.** The team can show the product UI and summarize its work. Private code and internal documentation are restricted.

## Team Contributions

- **Seth Aguilar** renamed "agency" to "business manager" across the code, built Stripe billing into sign-up, and fixed two smaller issues. He opened 6 pull requests and merged all 6, with 26 commits, and responded to automated review feedback.
- **Warren Christian** worked on the PDF download feature for the ad metrics report.
- **Quinnlan McCarthy** built the Shopify integration. He opened 4 pull requests and merged 4, with about 128 commits, and responded to review feedback.
- **Itay Shemesh** fixed production bugs in the Media Buying Campaign Table and cleaned up old SproutMe Control code while the new repository was being set up.

## Responsible Use of Generative AI

The team used generative AI coding assistants during development. Team members directed the work, made the design decisions, tested changes locally, and approved every change before submitting pull requests for human review. CI/CD checks and AI review agents gave additional feedback. The team stayed responsible for reviewing suggestions and validating the final changes.

## Retrospective Summary

**What went well**

- The Shopify integration moved from half finished to its main pieces merged, with tests.
- Itay used the time spent waiting on a new repository to fix production bugs and clean up old code.
- Client standups kept assignments clear and let the team pick up new work quickly.

**Challenges**

- Some work was blocked by things outside the team's control, like waiting on a new repository or on pull request reviews.
- The main branch changed often, so long-running branches needed frequent merges to stay current.
- Individual assignments made it harder for teammates to follow each other's work.
- The NDA limited what the team could show for course submissions.

**Lessons learned**

- Smaller pull requests get reviewed and merged faster than one large change.
- When blocked, picking up bug fixes or cleanup keeps progress going.
- Tracking implementation, review, and deployment status separately gives a clearer picture of what is actually done.
