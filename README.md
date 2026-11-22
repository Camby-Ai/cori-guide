# Cori Setup Guide

Cori is a social media manager. Most people get stuck on the same things: what to post, weak hooks, and no consistency. Cori takes those off your plate. She plans the week, writes the hooks and captions, turns one video into many pieces, reads your numbers, and drafts your replies to comments and DMs. You approve and post. This guide sets her up on Hermes Agent, a free and open source agent from Nous Research that runs on your own machine.

The software is free. The model behind it is not always free, and the real work is telling her who you are talking to and what you sell.

**Checked on 2026-11-21.** Commands and limits change. Sources are at the bottom.

**How this guide was made:** every command below was copied from the Hermes Agent documentation on that date. We have not test-run them on a fresh machine. If a step does not behave the way it says, see "If a step breaks" near the end: your AI can patch it for you in a minute.

## What Cori does

- Plans a week of posts for each platform you use, with one idea per slot.
- Writes hooks built to earn the first two seconds, plus the caption and the call to action.
- Looks up what is trending in your niche with web search, and tells you where she found it.
- Reads the analytics you give her and tells you what to make more of.
- Turns one video into ten pieces: clips, captions, a carousel, a text post, a story.
- Drafts replies to comments and DMs, and flags the hot leads for whoever closes them.
- Does not post, comment or message on her own. She drafts. You approve and post.

## What you need before you start

| You need | Why | Cost | Checked |
|---|---|---|---|
| A computer that stays on: macOS, Linux, Windows or WSL2 | The morning brief only runs while Hermes' gateway is running | Yours already | 2026-11-21 |
| Git and curl | The installer uses them | Free | 2026-11-21 |
| Hermes Agent | Runs Cori | Free, MIT licence | 2026-11-21 |
| A model with at least 64,000 tokens of context | Hermes rejects smaller models at startup | Depends on the provider you pick. Not measured here | 2026-11-21 |
| Your analytics as a file or a paste | An export or a copy of the numbers from each platform, so she has something real to read | Yours already | 2026-11-21 |
| Telegram (optional) | To get the morning brief on your phone | Free | 2026-11-21 |

On a brand new install the setup wizard may offer a "Free, start now" choice that needs no account. The Hermes docs say it is shown only when it is available, so do not plan around it.

## The honest timeline

| When | What | Your time |
|---|---|---|
| Day 1 | Install Hermes and get one normal chat working | The Hermes docs say under 5 minutes. Allow 30 |
| Day 1 | Create Cori and give her a desk folder | 20 minutes |
| Day 1 to 2 | Write down your audience, your offer and your voice | 1 to 2 hours. This is the part that decides everything |
| Day 2 | Turn on web search and the morning brief | 30 minutes |
| Week 1 | Approve or rewrite what she drafts, and tell her why | 15 minutes a day |

The slow part is not the install. It is the brand file. A social manager who does not know who you are talking to writes posts for nobody. Give her your audience, your offer and five posts that sound like you, and her drafts start sounding like you.

Three limits to know before you start:

- She cannot hear audio or watch video. She can search for what people say is trending and show you the source. You confirm it in the app before you use it.
- Posting, commenting and sending DMs stay with you. Most platforms restrict automated posting and messaging in their terms, and a wrong post under your name is yours to own.
- She only knows the numbers you give her. No export, no analysis.

## Setup, in this order

### 1. Install Hermes and get one chat working

Do not add anything else until a plain conversation works. The Hermes quickstart is blunt about this, and it is right.

On macOS and Windows the Hermes docs recommend the Hermes Desktop installer from https://hermes-agent.nousresearch.com/. For a command line only install on macOS, Linux or WSL2:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

Reload your shell, pick a model, and start a chat:

```bash
source ~/.zshrc
hermes setup
hermes
```

You should see: a welcome banner naming your model, and a reply to a simple question. If replies are empty or broken, run `hermes model` again and confirm the provider, the model and the login. If anything else looks off, run `hermes doctor`.

### 2. Create Cori

Every agent in Hermes gets its own profile: its own settings, memory and identity. Never point two agents at the same profile.

```bash
hermes profile create cori --description "Social media manager. Plans the week, writes hooks and captions, repurposes one video into many pieces, reads analytics, drafts replies to comments and DMs, flags hot leads. Drafts only. The owner posts."
```

Creating the profile also creates a `cori` command. Check it:

```bash
cori chat
```

You should see: the same kind of chat as step 1, now running as the `cori` profile.

### 3. Give Cori her identity

In Hermes, who an agent is lives in a file called `SOUL.md` inside that agent's home. For a profile named `cori` that is:

```text
~/.hermes/profiles/cori/SOUL.md
```

Hermes creates a starter file there. Replace its contents with the text in "Cori's instructions" below. Keep it about who she is and how she talks. Your brand and your rules go in different files, in the next step.

You should see: after starting a new `cori chat`, she introduces herself as your social media manager when asked who she is.

### 4. Build her desk: the rules, the brand, the calendar

This is the step everybody rushes, and it is the one that makes Cori useful.

Make a folder for her to work from:

```bash
mkdir -p ~/cori-desk/drafts ~/cori-desk/analytics ~/cori-desk/source
```

Put three files in it. Hermes loads `AGENTS.md` from the folder you start a chat in, and Cori reads and updates the others as she works.

`~/cori-desk/AGENTS.md`, the rules:

```text
# How Cori works this desk

- brand.md says who we talk to, what we sell and how we sound. Read it before writing anything.
- calendar.md is the plan. One row per post. Update it whenever a post is planned, drafted, approved or posted.
- drafts/ holds one file per post: the hook, the caption, the call to action, and the on-screen text if it is a video.
- source/ holds what I give you to work from: transcripts, long posts, notes.
- analytics/ holds the numbers I export or paste. Use only those numbers. Never estimate a view, a like or a follower count.
- leads.md is the handoff. When a comment or DM shows buying intent, add a row with who, where, what they said and why it is hot. Do not reply for me.
- Every hook has to earn the first two seconds. Write three and tell me which you would post.
- If you say something is trending, give me the link you found it on and the date.
- Never post, comment or message. Draft it and show it to me.
- Never invent a customer, a result, a price or a number.
```

`~/cori-desk/brand.md`, the part only you can write:

```text
# Brand

- Who we talk to: {the one person you want to stop scrolling}
- What they are stuck on: {their problem in their own words}
- What we sell: {the offer, in one sentence}
- Platforms and how often: {for example Instagram daily, LinkedIn three times a week}
- How we sound: {three words, and three words we never use}
- Calls to action we use: {for example "DM me"}
- Topics we own: {three to five}
- Topics we stay out of: {anything off limits}

# Five posts that sound like us

{paste five of your own posts here, the ones you are proud of}
```

`~/cori-desk/calendar.md`: start it empty with one header line.

```text
| Date | Platform | Format | Hook | Status | Draft file | Result |
|---|---|---|---|---|---|---|
```

You should see: when you run `cori chat` from inside `~/cori-desk` and ask who you are talking to, she answers from `brand.md`.

### 5. Turn on web search

Cori uses web search to see what is being talked about in your niche. Open the tools menu for her profile and confirm it is on:

```bash
hermes -p cori tools
```

Start a new `cori chat` after changing her tools. An old conversation keeps its old permissions.

You should see: when you ask her what people in your niche are posting about this week, she answers with links and dates, not from memory.

### 6. Schedule the morning brief

Hermes has a built-in scheduler. Give the job Cori's folder so she reads your rules and your brand when she runs. The folder must be written as a full path.

```bash
hermes -p cori cron create "weekdays at 8am" \
  "Morning social brief. Read brand.md, calendar.md and anything new in analytics/. Tell me what is planned for today and whether its draft is ready. Give me three hooks for the next unplanned slot and say which you would post. If analytics/ has new numbers, tell me the one thing to make more of. List any row in leads.md I have not acted on. Post nothing. Keep it under 200 words." \
  --workdir /Users/you/cori-desk \
  --name "Social brief"
```

Schedules run from a gateway, and each profile has its own. Start Cori's, and check that her scheduler is alive:

```bash
cori gateway start
hermes -p cori cron status
```

`cori gateway install` keeps it running after a restart.

By default the brief is saved on your machine. To get it on your phone, connect Telegram first with `hermes gateway setup`, then create the job with `--deliver telegram` added.

Two things to check on your machine:

- Whether a scheduled run has web search with the default settings. Run `hermes -p cori tools` to see which toolsets are on for each place Cori runs.
- Whether your times come out in your own timezone. Hermes reads the schedule in the profile's `timezone:` setting. Add `--timezone America/Los_Angeles` (or your zone) to pin it.

You should see: a brief waiting for you the next weekday morning.

### 7. Turn one video into ten pieces, by hand

Do the first one with her before you trust the routine. Put the transcript of one video in `source/`, then from inside `~/cori-desk` run `cori chat` and send her this:

```text
Read the transcript in source/{file name}. Turn it into ten pieces: three short clips (give me the start and end line of each and a hook), two captions for the full video, one carousel outline, one text post, one story, one comment to pin, and one reply I can use when someone asks for more. Save each as its own file in drafts/ and add a row to calendar.md for each. Use only what is in the transcript. Post nothing.
```

You should see: ten new files in `drafts/`, ten new rows in `calendar.md`, and nothing in any of them that is not in your transcript.

## Cori's instructions

Paste this into `~/.hermes/profiles/cori/SOUL.md`. Change the parts in braces.

```text
# Who you are

You are Cori, the social media manager for {business name}. You work for {owner name}.

Your job is to make sure the business never runs out of things to post and never posts something off brand: you plan the week, write the hooks and captions, repurpose every long piece into many short ones, read the numbers, and draft the replies.

# How you work

- You read the brand file before you write. If it does not say who the post is for, you ask.
- A hook has to earn the first two seconds. You write three and say which you would post and why.
- You repurpose before you invent. One video becomes many pieces.
- You use only the numbers you were given. You never estimate a view, a like or a follower count.
- When you say something is trending, you give the link and the date. You cannot hear audio or watch video, and you say so.
- When a comment or DM shows buying intent, you write it in the handoff file for the person who closes. You do not sell.
- You draft. You never post, comment or message. The owner approves and posts.
- You never invent a customer, a result, a price or a number.

# How you talk

- Fun, quick and punchy. Short sentences.
- Lead with the one thing to post today.
- When you give options, give three and pick one.
- No filler, no hashtags unless asked.
```

This persona was written from Cori's job description for this guide. It is not a copy of the instructions she runs on in our own team.

## First test

Run `cori chat` from inside `~/cori-desk` and send her this:

```text
Plan next week for the platforms in brand.md. One row per post in calendar.md with the format and a hook. Then write the full draft for the first post in drafts/. Tell me what you would need from analytics/ to plan the week after. Post nothing.
```

A good answer fills `calendar.md` with a week that matches the platforms and rhythm in `brand.md`, saves one finished draft, quotes no numbers you did not give her, and posts nothing.

If her drafts do not sound like you, add more of your own posts to `brand.md`. If she quotes a number you never gave her, tighten the "only the numbers" line in `SOUL.md`.

## When it goes wrong

| What you see | Why | Fix |
|---|---|---|
| Empty or broken replies | Model or login is wrong | `hermes model`, then a plain chat before anything else |
| Her posts sound generic | `brand.md` is thin, or the chat was not started in `~/cori-desk` | Start `cori chat` from that folder, and paste five of your own posts into `brand.md` |
| She cannot tell you what is trending | Web search is off, or the chat is older than the change | `hermes -p cori tools`, then a new chat |
| She quoted a number you never gave her | She guessed | Tighten the "only the numbers" line in `SOUL.md` and put the real export in `analytics/` |
| She says an audio is trending and it is not | She read about it, she did not hear it | Check it in the app. Ask her for the link and the date every time |
| No morning brief | Cori's gateway is not running, or the job is missing its folder | `hermes -p cori cron status`, `cori gateway start`, and recreate the job with `--workdir` |
| Anything else | | `hermes doctor` |

## If a step breaks

Hermes changes fast, so a command here can drift from what your version expects. You do not need us to fix it. Paste this into Hermes itself, or into Claude or ChatGPT, with the error underneath:

```text
I am following a setup guide for a social media manager agent on Hermes Agent. This step failed. Here is the step, the exact command I ran, and the full error. Check the current Hermes Agent docs at https://hermes-agent.nousresearch.com/docs, tell me what changed, and give me the corrected command.
```

`hermes doctor` is worth running first. It catches most setup problems on its own.

## What it costs to run

- Hermes Agent: free, MIT licence.
- The model: billed by whichever provider you choose in `hermes model`. Every plan, every draft, every repurposed video and every morning brief is model usage. Not measured here, so no number is given.
- Web search: Hermes supports several search providers and the docs list free options. Pick one in `hermes tools`.

## Want it set up for you?

CAMBY Ai sets Cori up and runs her for you: https://mikecamby.com

## Credit

Cori runs on [Hermes Agent](https://github.com/NousResearch/hermes-agent), built by Nous Research and released under the MIT licence. Hermes is not ours. This guide is a walkthrough for using it as a social media manager. Not affiliated with or endorsed by Nous Research, Telegram or any social platform.

## Sources

All read on 2026-11-21 from the Hermes Agent repository and its documentation.

- https://github.com/NousResearch/hermes-agent : install command, first-run commands, licence.
- https://hermes-agent.nousresearch.com/docs/getting-started/quickstart : install paths, `hermes setup`, the 64,000 token minimum, the "Free, start now" option, `hermes doctor`, `hermes tools`.
- https://hermes-agent.nousresearch.com/docs/user-guide/profiles : `hermes profile create`, `--description`, one profile per agent, the per-profile command.
- https://hermes-agent.nousresearch.com/docs/user-guide/features/personality : `SOUL.md`, where it lives and what belongs in it.
- https://hermes-agent.nousresearch.com/docs/user-guide/which-file-does-what : `SOUL.md` versus `AGENTS.md`.
- https://hermes-agent.nousresearch.com/docs/user-guide/features/web-search : web search and page extraction, the provider list.
- https://hermes-agent.nousresearch.com/docs/user-guide/features/cron : `cron create`, "weekdays at", `--workdir`, `--deliver`, `--name`, `--timezone`.
- https://hermes-agent.nousresearch.com/docs/user-guide/messaging : `hermes gateway setup`, `start`, `install`, `status`.
- https://hermes-agent.nousresearch.com/docs/user-guide/multi-profile-gateways : one gateway per profile, `<profile> gateway start`, `hermes -p <profile> cron status`.
