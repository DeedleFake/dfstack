---
name: pr-status-page
description: Build or update a status Page (canvas) for a pull request or merge request that lists anything important to its status, such as known and suspected issues, their statuses, and decisions waiting on the owner. Use for "status page for PR/MR #N", "issues and decisions page", or keeping such a page current as review findings come in.
---

# PR status page

A Page for a pull request that answers three questions: what decisions are mine, what is wrong or might be wrong, and what state each item is in.

## What goes on it

Anything important to the PR's status such as known and suspected issues with their statuses, and decisions the owner needs to make.

If an issue's status depends on evidence, give the conclusion in the row's `detail` field in one sentence, for example "Not live: the only caller passes contact fields."

## Layout

Build it with the `grok/canvas` components `Page`, `Section`, `Rows`, and `NumberedList`. Read the canvas skill before writing the Page.

1. **`Page`**
   - `width="column"`.
   - `title`: `<PR reference> <short name>: issues and decisions`, using the reference style of the PR's host.
   - `summary`: one sentence ending in `As of <date>, <time> <TZ>.`
2. **`Section heading="Decisions for you"`**
   - A `NumberedList`.
   - Each item is a question the owner can answer in a word or two, and it names the row it's about. For example: "Item 1: add the guard now, or leave it for the cleanup pass?"
   - Put this section first. Omit it when nothing is waiting.
3. **Sections of `Rows`**, in this order, skipping any that would be empty:
   1. "Introduced by this PR"
   2. "Suspected, checked and clear"
   3. "Already on <base branch>, for after merge", with `caption="This PR doesn't make these worse."`
   4. Add other groups only when they're truly distinct, such as "Open" for a PR that is itself a fix.

## Rows

Each row is an object `{ lead, title, detail, status: { label, tone } }` passed in `Rows`' `rows` array. Omit `detail` when the title says it all, and omit `tone` for neutral statuses.

| Field | Content |
|---|---|
| `lead` | A short, stable ID such as `"1"`, `"9"`, or `"S"`. Never renumber across updates, so the owner can refer to items by ID. |
| `title` | The problem in a few plain words. |
| `detail` | One to three sentences on what goes wrong, when, and whether it's live today. Put code identifiers in backticks. |
| `status` | One of the labels below. |

Status labels:

| Label | Tone | Use when |
|---|---|---|
| Needs decision | `warning` | It's waiting on the owner, and it also appears under "Decisions for you". |
| Open | `warning` | It's a known problem that still needs work. |
| Suspected | `warning` | It's plausible but not verified. Say who suspects it and that it's unverified. |
| Fixed | `success` | The PR now fixes it. Name the commit if that helps. |
| Clear | `success` | It was suspected, then checked, and it's not a problem. |
| Latent | none | It's real but not reachable by any caller today. |
| Pre-existing | none | It's already on the base branch and the PR doesn't make it worse. |

## Updating

- Edit the existing Page in place with EditCanvas. Don't create a new one.
- When an item is resolved, flip its status instead of deleting its row.
- When the owner makes a decision, remove it from "Decisions for you".
- Add new findings as new rows with new IDs, in the right section.
- Bump the "As of" time on every edit.
