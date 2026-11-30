<!-- Open with one plain paragraph: the change as its commit message would state it. This
body becomes the squash commit body on main, so it is also what git history gets. The
title is the squash commit subject: <type>(scope): <imperative summary>, under 72
characters. Every heading below stays; write "None" rather than removing one. Each
repository checks the body against its .githooks/lint-pr-body. ASCII only. Delete these
comments or leave them; they are ignored either way. -->

## What

<!-- Sensitivity: low (docs, tests, copy) | medium (a feature or fix) | high (authentication,
stored data, a published package's contract, a deploy). One line, exactly
"Sensitivity: low", then the change as a reviewer would describe it. -->

## Why

<!-- The problem, quoting the original request in one line when there is one. -->

## How

<!-- The approach and the seams: which boundary it respects or moves, what was rejected. -->

## Rollback

<!-- "Revert the squash commit." then every stateful step a revert leaves behind, or
"None beyond the revert." -->

## Coordination

<!-- Who is affected and what they must do; "None" when none. Then one line, always:
"Docs: <what> updated" or "Docs: no docs needed". -->

## Follow-ups

<!-- One line per thing deliberately left out, or "None". -->

## How it was tested

<!-- The commands that ran and what they printed; "Not run: <reason>" for a check that
could not. -->
