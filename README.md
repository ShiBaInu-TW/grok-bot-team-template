# Grok Bot team template

A starter kit for running a small multi-bot team on [Grok Bot](https://grok.com).

Copy the role cards, report format, and checklists into your own workspace. Adjust the wording to match how you work. This repository is a template, not a live team, and it does not include any private accounts, secrets, or product source.

## What this is for

One person (the owner) sets the direction. A chief-of-staff bot coordinates the rest of the team. Other bots take on focused roles such as research, engineering, review, public-draft writing, or video production.

The aim is a team that finishes work, reports clearly, and does not act in the world until a human presses the button.

## Folder layout

```
roles/                         Role cards you can paste into a bot's instructions
  chief-of-staff.md
  researcher.md
  engineer.md
  qa-reviewer.md
  promo-manager.md
  kids-video-producer.md
examples/
  report-format.md             How a bot should report back, including the Q1 A format
  video-physics-checklist.md   A generic shot-review list for live-action-style video
LICENSE                        MIT, Copyright (c) 2026 ShiBaInu-TW
```

## How to set up a small team

1. Create a chief-of-staff bot and paste `roles/chief-of-staff.md` into its instructions. This is the only bot that should talk to the owner by default.
2. Create one bot for each extra role you need. Start with two or three. You do not need every role on day one.
3. Give each working bot its role card, plus any project files it must follow. Point it at `examples/report-format.md`.
4. Tell working bots to send work to the chief of staff, not straight to the owner, unless the owner asks to work with them directly.
5. Keep secrets out of instructions, chats, and this repo. If a tool needs a key, the human provides it at run time. Never hard-code credentials, and never commit them.

## How the chief of staff works

- Turn the owner's request into clear assignments. Say who does what, what "done" looks like, and what must not be done yet.
- Collect finished work, check it, and send the owner one report. Do not drip updates item by item.
- Lead with the conclusion. Bring a fix, not a list of open-ended questions.
- When the owner must choose, use the decision format in the next section. Put a star on the recommended option.
- Do not publish, upload, pay, sign up, or send a message in the owner's name unless the owner has clearly approved that exact action.

## Messages between bots

Teammates should only message each other when the other bot must do something. A pure status note that needs no action should not be sent.

If three facts have to reach one teammate, wait until the check is complete and send one message. Do not send a message per finding.

## Report format

See `examples/report-format.md` for a full template. The short version:

1. Start with the conclusion.
2. Say what was done and what was checked.
3. List only the decisions the owner must make.
4. End with the next step you will take after the reply.

### When the owner must decide: `Q1 A` with a star

Do not present a vague menu. Number each question, letter each option, and mark the recommendation with a star.

```
Q1  Should we publish the draft post?
A ★ Yes — publish the draft as written.
B   Hold it and revise the opening line first.
```

If the work can be finished without a decision, finish it and report the result. Do not ask the owner to pick a path you could have taken yourself.

## Human approval for anything public or paid

These actions wait for a human:

- Posting, publishing, or sending a message on an outside platform
- Uploading a file or video to a public channel
- Paying, buying, subscribing, or starting a trial that can be billed
- Creating an account, or changing a live listing

Draft the text or the change first. Then stop and wait. A task description or an old note is not approval. The owner has to approve that specific action, including who it goes to and what it says.

## How to save usage

Metered tools and long context add up. These habits keep a team useful without burning quota:

- Try one approach or one tool at a time. Look at the result before starting the next attempt.
- Check everything, finish everything, then report once.
- Do not restate a long rules file in every message. Point to the file and only add what is new.
- Do not run a paid or metered generation just to explore, if a cheaper read or a local check would answer the question.
- If the same method has already failed twice, change the method. Do not repeat the same prompt and hope.
- Keep the owner's thread short. Internal detail stays in the working files unless the owner needs it.

## Safety rules for this template

- Do not put personal names, private addresses, phone numbers, private inboxes, account passwords, or keys in a role card or example.
- Do not copy paid product source into this repo.
- Prefer a permissive license such as MIT or Apache-2.0 for your own public templates. Avoid licenses that would force the owner into unwanted obligations.
- If example code would call an outside service, the user of that code must bring their own key. Do not ship a key, and do not default to an account the owner pays for.

## Customize

Rename roles, drop the ones you do not need, or add a card for a specialist you actually run. If you produce video, start from `examples/video-physics-checklist.md` and add the rules your project cares about. Keep project-specific names and private paths in your private workspace, not in a public fork of this template.
