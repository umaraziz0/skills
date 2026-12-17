---
name: implement-with-verify
description: Implement work from a spec or tickets, verify it by exercising the running change, then review it.
disable-model-invocation: true
---

# Implement with verify

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once green, call the Skill tool with "verify-implementation", passing the spec and the change set. When the work spans several independent tickets, verify each ticket as it lands rather than once at the end. Implementation is done when every scenario in the verification matrix is pass, fixed, or escalated and answered by the user.

Once verified, commit your work in chunks to the current branch. When a pre-commit hook checks the whole working tree rather than the staged files, set the rest aside for each chunk: `git stash push --keep-index --include-untracked`, commit, then `git stash pop`.

Then call the Skill tool with "code-review-full" to review all commits made in this session. Fix every finding it reports and commit the fixes on top. Ask the user only about a finding whose fix would change what the spec or the user agreed, such as an API's shape or a product rule. Done when each finding is fixed or asked about.
