---
name: qa-web-round
description: Run a manual test round on a web application - an AI agent executes the approved test cases step by step in the QA member's own Chrome on staging, preprod or production, records each result in the named Execute.io run with evidence, and summarises. Usage - /qa-web-round <feature> <run name> [case ids | all] [env]
argument-hint: "<feature slug> <run name> [case ids | all] [staging|preprod|prod]"
---

# QA Web Manual Round

> Follows `${CLAUDE_PLUGIN_ROOT}/reference/agent-protocol.md`: result contract with a way forward, ask before
> Blocked/Failed, a yes before any external write, the QA verification gate, CONTEXT.md updated at the end.
> A QA member's direct instruction overrides this skill's workflow rules (never the hard rules).

Argument: `$ARGUMENTS` - the feature, the Execute.io run (and plan) name, which cases, the environment (default
staging).

## Steps

1. If the run name, the case list or the environment is missing, ask the QA member in one question. Never create a
   run; if it does not exist, ask whether to create it (names first).
2. Get the site address of the environment (brief, `get_project_context`, conventions) and the login method for it:
   none, username + password, or mobile number + OTP, and where the values come from (`Login values: from Execute.io
   (<environment>)` or `from the member`). Run `/qa-framework:qa-env-readiness` for the accounts, the VPN and any
   browser authentication; show the gaps and ask whether to start.
3. Ask the recording choice unless the request says it (no recording / full session / each case / failed only) and
   pass it on (protocol section 4d).
4. Launch the `qa-framework:qa-web-executor` subagent with the case list, run and plan names, environment, site
   address, login method and recording choice. One executor per Chrome window; prefer a separate session for long
   rounds so the member can keep working.
5. When it finishes, check: every case has a status; every Failed/Blocked has a comment and evidence; `SUMMARY.md`
   exists; results are in Execute.io (or `results.json`, said so).
6. Report counts and failures. Offer `/qa-framework:qa-triage` for each Failed case. When the round is verified and
   the feature is stable, offer `/qa-framework:qa-web-automate` to script the stable cases.
