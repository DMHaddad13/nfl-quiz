# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A multiple-choice quiz about the 2026 NFL season, built as a single self-contained `index.html`. The owner is a beginner and edits the questions by hand.

## Rules

- **One file.** The whole quiz lives in `index.html`. Don't add a build step, package manager, framework, external script or CDN. It must work when someone double-clicks the file.
- **No images or logos.** Don't add image files, embedded images or team/NFL logos. Emoji and CSS styling are fine.
- **Questions stay in one list.** Every question goes in the `QUESTIONS` array near the top of the file, inside the clearly marked `EDIT YOUR QUESTIONS HERE` / `END OF QUESTIONS` block, with the beginner-friendly comment that explains its fields. Keep its format simple enough to edit by hand.
- **Reliable facts, dated.** Facts must come from reliable web sources (see "Question content" below). Keep the disclaimer under the title: "Facts as of <date>. Unofficial fan quiz, not affiliated with the NFL." Update that date whenever any question is added, removed or changed.
- **"Save a checkpoint".** When the user says this, commit all changes with a short, clear message. If the folder isn't a git repository yet, run `git init` first and tell the user you did.
- **Never rewrite history.** Never force-push, and never delete commits, branches or history (no `reset --hard`, rebase or amend of earlier commits).
- **Talking to the user.** The user is a beginner. Explain changes simply, with no jargon, and keep answers brief unless they ask for detail.

## Running and testing

There are no build, lint or test commands. To run it, open `index.html` in a browser. To check it, play through a game: confirm that wrong answers turn red with the correct one turning green, that buttons lock after an answer, that the final score is correct, and that **Play Again** resets to Question 1.

## How `index.html` is laid out

1. A `<script>` in `<head>` defines the global `QUESTIONS`. It loads before the logic script at the end of `<body>`, which reads it.
2. `<style>` sets the color tokens on `:root`.
3. Three `<section>` screens (`#start-screen`, `#question-screen`, `#end-screen`). `showScreen()` switches between them by toggling the `.hidden` class.
4. The quiz logic sits at the end of `<body>`, with state in `current` and `score`.

Each question object has these fields:

- `question` (string)
- `choices` (exactly 4 strings)
- `answer` (**the exact text of one choice, not an index**)
- `funFact` (optional)
- `source` (optional URL)

`checkAnswer()` compares choice text to `answer`, so a typo in `answer` makes that question impossible to get right. The logic sets user-facing text with `textContent`; keep it that way rather than switching to `innerHTML`.

## Question content

Questions cover the current season, so the facts go out of date. When adding or refreshing questions, look up current facts on NFL.com or ESPN (AP News is not reachable by the search tool), give each one a `source` link, and avoid facts that the sources disagree on, such as exact standings that differ between pages.
