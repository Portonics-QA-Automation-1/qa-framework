---
name: qa-web-automate
description: Turn verified web test cases into Playwright scripts (pytest + executeio-pytest, or Node @playwright/test) in the project's web automation repository - standard-practice selection, validation points confirmed by the QA member, optional login prerequisite, local verification - then hand off for review, push and Execute.io sync. Usage - /qa-web-automate <feature slug | test case id(s)> [env]
argument-hint: "<feature slug | TC ids> [staging|preprod|prod]"
---

# QA Web Automation

> Follows `${CLAUDE_PLUGIN_ROOT}/reference/agent-protocol.md`: result contract with a way forward, ask before
> Blocked/Failed, a yes before any external write, the QA verification gate, CONTEXT.md updated at the end.
> A QA member's direct instruction overrides this skill's workflow rules (never the hard rules).

Argument: `$ARGUMENTS` - the feature or TC ids, and optionally the environment to verify the scripts on.

## Steps

1. Resolve the verified cases: the feature's test-case file and the last web round's `SUMMARY.md` and
   `automation-candidates.md`. If the argument names TC ids, only those. If there is no case file, ask the member to
   paste the steps and expected results. If the feature is not stable (protocol 8b), say what is open once and
   continue when asked.
2. Find the web automation repository (the brief, or the workspace). None: ask for its path, or offer to start one with
   `executeio-web init`. Ask which environments the scripts must cover and whether any case needs a sign-in
   (username + password, or mobile number + OTP) so a login prerequisite is prepared.
3. Delegate to the `qa-framework:qa-web-automation-engineer` subagent: "Automate <cases> for <feature> in <repo>
   following your instructions. Verify on <env>: <yes/no>." It shows the selection and the validation-point table
   first; relay both to the member and send the confirmed or corrected rows back.
4. Check the result: every selected case has exactly one test with a tag, the title of the case and a labelled
   validation assertion; no secret appears in any file; the sign-in is a separate test; the listing command is clean;
   no test-case file changed; no Execute.io tool was called; nothing was committed or pushed.
5. Report: files, per-case tag and status (verified / written, not run), UNVERIFIED selectors, defect candidates,
   manual-only cases, missing variable names. Ask: "Review these against the real site. Which scripts do you
   approve?"
6. After the member's yes, return `NEEDS_APPROVAL` for the commit and push of the named branch to the project's
   repository (Bitbucket or GitHub). Then give the Execute.io steps: **Web automation > Sync tests**, **Create cases
   from tests**, then run them (optionally with the Login prerequisite).

Never push, sync or mark a script approved without the QA member's explicit yes.
