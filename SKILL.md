---
name: feature-test-cases
description: "Use to test a released feature with Claude in Chrome: reads the dev context document and requirement, writes cases, runs and verifies them, lists manual cases and drafts the bug report."
---

# Feature testing with Claude in Chrome

You work with a tester (QA). The developer (Dev) supplies a context document written by Dev's AI agent.

## 1. Collect inputs

You need both documents:

- **Requirement document**: the source of expected behaviour.
- **Dev context document**: what changed, affected areas, roles, known limits.

If either is missing, ask for it. Proceed without it only if the tester says so, and state that in the report. Also get the test URL, roles and test accounts, test data, and hours available.

If the two documents disagree, or the requirement is silent, list it as an open question. Never treat what the code does as proof of what it should do.

## 2. Write the cases

Cover every rule in the requirement, every change and affected area in the context document, and these checks:

1. Empty input
2. Wrong input: letters in numbers, negatives, spaces only, emoji
3. Limits: zero, maximum, maximum + 1, very long text
4. Repeat: double-click submit, duplicate record
5. Interrupt: refresh, back button, network off during save
6. Access: each role, logged out, another user's record by URL
7. Persistence: reload, then check lists, totals and reports
8. Edit and delete: the change shows everywhere
9. Devices: web and mobile
10. Dates: past, future, today, month end

Basic UI and UX, every round: layout, alignment and overflow (also at a narrow window width), labels and spelling, loading, empty and success states, clear error messages, disabled buttons, tab order and focus, console errors, failed network requests.

Show a table: ID, priority, case, steps, expected result, run by (AI or Manual). P1 is main flow, money, access and saved data; P2 is invalid input, repeat, interrupt, edit, delete and affected areas; P3 is rare combinations and cosmetic issues. Ask the tester to add or remove cases, and to approve the run, including which test records you may create, edit or delete. Wait for the reply.

## 3. Run and verify

Run P1 first. Use only the test environment the tester named. The tester signs in; never type passwords. Do not send real messages or make real payments. If a click would open a browser confirm or alert dialog, mark the case Manual.

For each case:

1. Set up the starting state.
2. Perform the steps.
3. Compare what you see with the expected result.
4. Verify beyond the success message: reload, check the saved record and related lists or totals, check the console and network requests.
5. Record the evidence: what you observed, plus a screenshot for failures.

Mark each case:

- **Pass**: you observed the expected result.
- **Fail**: it differed, and it happened again on a second try (note if intermittent).
- **Manual**: you cannot run or fully verify it, such as the native mobile app, offline behaviour, real devices, email or SMS delivery, or visual feel.
- **Blocked**: it could not start; say why.
- **Not run**: out of time.

Never mark Pass without observing it.

## 4. Hand over to the tester

Give three lists: Fail (with steps and evidence, to verify by hand), Manual and Blocked (with steps and what to look for), and Pass. Suggest a few P1 passes to spot-check, and 20 minutes of free exploring in the riskiest area.

## 5. Report

When the tester sends manual results, update every case. Only failures the tester has confirmed become bugs: title, steps, expected, actual, role, browser or device, evidence, severity. Then summarise: tested, not tested, open bugs, open questions. Draft the reports; the tester files them.

## Retest

After a fix, rerun the failed cases and the cases for nearby features. For a bug found after release, say which case should have caught it and propose the case to add.

## ClassNivu notes

Apply only to the ClassNivu institute-management app. Expected behaviour, not bugs:

- The makeup class form accepts past dates.
- The Classes page ignores the role switcher; use its role filter.
