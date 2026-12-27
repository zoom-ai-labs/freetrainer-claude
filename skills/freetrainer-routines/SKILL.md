---
name: freetrainer-routines
description: How FreeTrainer's tools turn freediving training described in words (a coach's message, a notebook page, a request in the chat) into a routine, or a validated coach's training, saved to the user's FreeTrainer account. Use when the user asks to write, check, change or save a freediving routine in FreeTrainer, such as a Static or Dynamic apnea table (CO2, O2), a Competition, a Swim, breathing, Pranayama, stretching or Gym session, or a coach's training.
---

# Building FreeTrainer routines

FreeTrainer is a freediving training app: a watch app runs the routines, and the phone app and the website list them. This plugin connects Claude to FreeTrainer's server (the `freetrainer` MCP server), which reads and saves routines in the signed-in user's account. The first call asks the user to sign in to FreeTrainer and allow the connection.

## The server's tools

- `routine_format`
- `get_account`
- `check_routine`
- `save_routine`
- `update_routine`
- `delete_routine`
- `save_training`
- `update_training`
- `delete_training`
- `list_routines`
- `get_routine`
- `list_trainings`
- `get_training`
- `list_my_trainings`
- `get_my_training`

## What the server says about itself

The server sends these instructions when it connects (copied from the server's source when this plugin was built):

> FreeTrainer stores freediving routines, and a validated coach’s trainings, in the user’s account; the watch app runs them. routine_format returns the routine JSON format, its ranges and its safety rules, including a "For AI assistants" section on how routines are expected to be written. get_account returns which account is connected (its alias and Account ID, as the app shows them), the user’s role, plan and limits; when the user asks which account is connected, its alias answers (the Account ID when asked). The trainings tools apply only to a validated coach, for whom a training is saved with save_training, not as a routine. check_routine checks a routine without saving it. Saves, updates and deletes take effect immediately (there are no drafts; a routine syncs to the watch), one routine or training per call; the user is expected to review the routine, its expected time, any value they did not give, and its safety notes, and to agree, before it is saved, updated or deleted. saveAnyway is for when the user has agreed to keep fire breathing right before a breath-hold. The warnings and safety notes in an answer come from the app’s rules and are written for the user. The optional language argument (the chat’s language, e.g. "es") sets the language of what the user reads in an answer: errors, warnings, safety notes, refusal messages, the card, the app guide links and app place names; English when it is not given or not one of the app’s languages. An answer’s where tells where an item is in the app: text and path (the app’s place names), in that language, guideUrl (the app guide) and screenshotUrl (an image of the screen). routine_format’s sessionKinds gives each session kind’s guide link and screenshot.

## How a routine is written

`routine_format` returns the whole routine format: every item kind with its ranges, how a coach's words map to it, what to do with missing numbers, the checks before handing it over, a worked example, and what differs in a coach's training. When the text below says "this page" or names a part, it means that format.

The usual order of the calls: `routine_format` once, `check_routine` on the draft, the routine shown to the user, then `save_routine` (or `update_routine`, or `save_training` for a validated coach) after the user agrees.

### For AI assistants

This section of the format is copied from FreeTrainer's routine guide when this plugin is built:

How saving through an AI assistant works, and what the service expects around it:

- **Saves are immediate.** There is no draft: a saved routine runs on the watch as soon as it syncs. The service expects the user to have seen, before each save, the routine in plain words (each item, with its times), its expected time, every value that was guessed, and the safety notes apart from the rest, and to have agreed to that list.
- **Max efforts are the user's choice.** An O2 table or a Competition is added only when the user asks for it; a table the user didn't name is not an O2 table.
- **Breath-hold lengths and counts come from the user.** A hold, a declared time, a dive with no distance or time, cycles, laps and rounds are not guessed: when the text doesn't give them, they are a question for the user.
- **Rests, recoveries and preparations keep the user's values.** A routine is never shorter in rest or harder than the text.
- **Fire breathing** appears only when the user asks for it, never in water, and never right before a breath-hold. When it is right before a hold, the save returns that warning and the suggestion to move it (at least 2:00 of rest, stretching, square breathing or Swim in between); `saveAnyway` is meant only for when the user has answered yes to that question in the chat.
- **Warnings and notes come from the app's rules.** Each one the save returns is meant to reach the user as written.
- **No medical advice.** The service doesn't judge whether the user is fit to train. Breath-holds in water are never done alone: Static in water with a trained buddy close by, Dynamic in the pool with a trained buddy watching (draft text, pending the safety text's process, FRE-343).
- **Gym or dry-land work** is a single `gym` item alone in its routine or training, with its estimated time (part 6). Gym and pool work are two routines or trainings.

Every number on this page comes from the app's shared rules (the `libs/training-rules` package in the free-trainer repository; for the repo's agents, the training tables in `docs/`). If this page and the app ever disagree, the app's import decides: a value it refuses is refused.
