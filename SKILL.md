---
name: web-handoff-qa
description: Run final acceptance QA on a website or web app before client handoff or launch. Test key user journeys and report what passed, what needs fixing, and what still needs verification.
---

# Web handoff QA

Test the build the client is expected to receive. Use the agreed scope, acceptance criteria, or project notes when available. Identify the target URL or build, environment, and release-critical journeys. If no URL was provided, use a project preview or the repo's documented local startup command when available. Make progress on accessible checks while gathering missing details. Report a coverage gap when a required environment, role, device, or integration is unavailable.

## Test the product

- Start with the journeys that matter most. For a website, check the primary calls to action, navigation, and lead or booking forms if present. For a web app, exercise the main task from entry to outcome, including sign-in, relevant roles, and whether changes persist when those features are in scope.
- Check representative pages at desktop and mobile widths. Use the browser or device matrix the project requires when available. Record the actual browser and viewport or device tested.
- Exercise the failure and recovery paths that matter to those journeys. Check invalid input, visible error and success feedback, and loading or empty states where relevant. For test submissions, verify the expected receipt, record, or downstream result if that surface is accessible. A success message alone supports a claim about the UI only.
- Check keyboard use and visible focus on the main journey, along with usable labels and messages on the forms it uses. Look for broken assets, layout overflow, placeholder content, and obvious usability or loading problems on the pages reviewed. Use agreed thresholds when reporting measured performance.
- Run relevant existing tests when available and record their actual results. Use browser evidence for claims about what a user can see or do. Label observed results, code observations, and unverified behavior accurately.

Use an isolated preview or staging setup with test accounts and data for workflows that create records, reach external recipients, charge money, or change someone else's state. On a live site, keep checks read-only unless the user authorizes the specific side effect. Keep credentials and customer data out of the report and supporting evidence. Treat approval to run QA as separate from approval to deploy or send the report.

## Report for the client

Lead with a handoff recommendation and its reason. Use **Ready** when agreed critical journeys pass and remaining issues fit the agreed release criteria. Use **Fixes required** when a verified issue blocks handoff. Use **Verification pending** when missing evidence prevents a readiness recommendation. If both a blocker and a coverage gap exist, lead with the blocker and list the gap.

Include the build or URL, environment, date, and actual coverage. List:

- **What passed** with the specific flows checked and the observed result.
- **What needs fixing** in priority order. For each issue, record the affected page or flow, user impact, environment, short reproduction steps, expected and observed behavior, and the proposed fix or next action. Attach a sanitized screenshot or evidence link when it helps. Use **Blocker**, **High**, or **Low** based on impact and a practical workaround. Treat failures of agreed acceptance criteria according to the release criteria.
- **What still needs verification** with the checks that were skipped, blocked, or only partially verified, and the access or action needed to finish each one.

If the user also asks for fixes, make authorized changes in the project and rerun the affected journeys plus relevant regression checks. Report a fix as verified only after it passes on the build identified in the report. Identify any fixes verified locally that still need confirmation on the handoff build. Draft the report for the user to share unless they explicitly authorize sending it.
