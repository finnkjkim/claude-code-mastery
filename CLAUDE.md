# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a practice sandbox for learning Claude Code and git workflows (README: "클로드 코드 실습" — Claude Code practice). It contains **no application code, build system, or test suite**. Do not look for one or invent build/lint/test commands — there are none.

The tracked files are short placeholder Markdown notes, each standing in for a "feature" or change rather than holding real logic:

- `login.md`, `singup.md` — login / signup "features" (note: `singup.md` is a typo for "signup")
- `dev1.md`, `dev2.md` — generic development milestones
- `bug.md`, `bug1.md` — bug-fix notes
- `README.md` — project title only

Content is written in Korean. Match that language when editing these notes or writing commit messages, to stay consistent with the existing history.

## How work is done here

The point of the repo is the **git workflow**, not the file contents. History is built around a branch-and-merge model:

- `main` — integration branch (also the PR target)
- `develop` — feature integration, merged into `main` (e.g. commit `개발1/2 완료`)
- `feature/*`, `hotfix/*` — short-lived branches merged back via merge commits (e.g. `hotfix/결제-오류` for a payment bug)

When practicing changes, create a branch off `main`, make the edit, and merge back — preserving this pattern is the exercise. Commit messages in the log are terse Korean phrases describing the action (`로그인 수정`, `버그 수정`, `회원가입 구현`).
