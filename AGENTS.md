# Agent Guide

<!-- awc harness start -->

## Process

Follow [harness/references/development.md](harness/references/development.md) for when SPECs and ADRs are required and how to document changes.

If a conflicting process exists in this project, stop — ask the user to consolidate and update this file before proceeding.

<!-- awc harness end -->

This is `tabs.vim` — a Vim plugin for managing tabs efficiently.

## Repo Structure

```
tabs.vim/
├── harness/
│   ├── specs/                   # living architecture specs
│   ├── adrs/                    # architecture decision records, one flat sequence
│   └── references/              # development.md, the process; synced, do not edit here
└── README.md
```

## Verify

There are no tests: check a change in the editor, and report what was not checked.

- Load only this checkout, from its root: `vim -Nu NONE -c 'set rtp^=.' -c 'runtime plugin/tabs.vim'`. The user's own config loads an installed copy instead.
- Do the same in `nvim`, with `-u NONE`: some events exist in Vim only.

## Rules

- **ADRs are one flat sequence** — the next number after the highest. Never renumber.
- **Match existing patterns** — read 2-3 similar files before writing new ones.
- **Don't create docs unprompted** — no SPECs or ADRs unless the work warrants one.
- **Pin dependencies** — no `^` or `~` ranges. Exact versions only.
