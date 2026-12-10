---
name: code-review-full
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along three axes: Bugs (does the change introduce real defects?), Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs the axes in parallel sub-agents, validates every bug before reporting it, and reports the axes side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Three-axis review of the changes since a fixed point the user supplies:

- **Bugs**: does the change introduce defects that will break at runtime or produce wrong results?
- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?

All axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list. Include the root `AGENTS.md` / `CLAUDE.md` plus any `AGENTS.md` / `CLAUDE.md` in a directory that contains a changed file or one of its parents; a nested file applies only to changes under its own directory.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn the review sub-agents in parallel

Issue all sub-agent calls together, in the foreground: two Bug hunters, one Standards, one Spec. Give the Bug hunters and validators the strongest model available.

**Bug hunter sub-agent prompts** (two, with different lenses) should include:

- Both diff commands and the commit list.
- The spec title and summary, if found in step 2, so the hunters know the intent.
- The high-signal bar and exclusion list below, pasted in full.
- Hunter A's lens: "Scan the diff itself for obvious bugs. Do not read context outside the diff; do not flag anything you cannot validate from the diff alone."
- Hunter B's lens: "Look for problems in the introduced code: incorrect logic, broken control or data flow, unhandled error paths, data loss, security holes at trust boundaries. Read surrounding code as needed to confirm, but flag only issues that sit in changed lines."
- The brief: "Return candidate bugs as a list. For each: file, line, a one-sentence statement of the defect, and the concrete input or state that triggers the wrong output or crash. If you are not certain an issue is real, do not flag it. Under 400 words."

**High-signal bar.** Flag only:

- Code that will fail to compile, parse, or load.
- Code that will definitely produce wrong results, crash, or lose data, with a concrete trigger you can name.
- A security hole the diff opens, with a concrete exploit path.

**Do not flag:**

- Pre-existing issues the diff does not touch or make worse.
- Something that looks like a bug but is correct on a closer read.
- Pedantic nitpicks a senior engineer would not raise.
- Issues a linter, type checker, or compiler will catch (do not run them to check).
- Potential issues that depend on unlikely inputs or state you cannot name.
- General quality concerns (test coverage, style, naming, performance) — the Standards axis owns those.
- Code explicitly silenced with a lint-ignore or similar comment.

**Standards sub-agent prompt** should include:

- Both diff commands and the commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Validate the bugs

Merge the two hunters' lists, dropping exact duplicates (same file, line, and defect). Then spawn one validator sub-agent per candidate bug, all in parallel, each with a fresh context. Each validator gets the diff commands, the spec title and summary, the single candidate bug, and the exclusion list from step 4, with the brief: "Confirm or reject this bug with high confidence. Read whatever code you need. Reply `CONFIRMED` or `REJECTED`, then one sentence of reasoning; if confirmed, restate the trigger in one sentence."

Drop every candidate that is not `CONFIRMED`. Skip this step when the hunters returned nothing.

### 6. Aggregate

Present the reports under `## Bugs`, `## Standards` and `## Spec` headings. The Bugs section lists only confirmed bugs, one per line: `file:line — defect. Trigger: <input or state>.` If none survived, write "No bugs found." The other two reports go in verbatim or lightly cleaned. Do **not** merge or rerank findings across axes, because the axes are deliberately separate (see _Why separate axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why separate axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

- Code that does what was asked, in house style, but crashes on an empty list → **Spec and Standards pass, Bugs fail.**

Reporting them separately stops one axis from masking another.

## Why bugs get validated

Bug findings are the ones a reader acts on without thinking twice, so a false positive is expensive. Each candidate gets an independent validator in a fresh context, and only confirmed bugs reach the report. Standards and Spec findings are not validated: they carry their own evidence (a quoted rule or spec line) and the reader can judge them directly.
