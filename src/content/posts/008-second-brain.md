---
number: 8
title: I Built a Second Brain for Claude. It Remembered Things Wrong.
dek: Claude kept forgetting my projects, so I gave it a shared notebook in Obsidian. The first thing it did was ignore it.
category: Dev
kicker: Field report
date: 2026-12-25
readTime: 7
tags:
  - obsidian
  - claude-code
  - second-brain
  - notes
  - meta
editorNote: The first brain is still in beta.
draft: false
---

I recently moved from a work Claude account to a personal one. (So yes, my boss is no longer paying for my smart home 'projects'.) Same projects, new account, and a (new) Claude that had no idea who I was.

Claude Code keeps little memory files while you work: what you decided, what you hate, what went wrong last time. Turns out those are tied to the account and the PC. I'd built up a decent pile of them for pokegids, my Pokémon TCG site, and they simply didn't come along.

I learnt this along the way so my last project, pokegids, got a hard rule: everything worth knowing goes in the repo, and nothing important lives only in Claude's memory. Clone it on a new machine or work on it with a different account and you have the whole story.

That works fine for one project. But knowing myself, this list would grow.

## The same thing, four times

There's pokegids. There's pokeping, my private restock tracker for Pokémon cards. There's this blog. And there's a fourth, but that's a story for a different time. Each had its own rules, its own notes and its own idea of what I'm like to work with.

Some of that belongs to one project. A lot of it doesn't. How my NAS is set up is the same everywhere. So is how I talk to Claude, and how I want it to respond. So is what I learned about scraping shops that don't want to be scraped, which I paid for with a bol.com ban and would prefer not to learn twice.

So I wanted one place for the shared stuff, that both Claude and I can read and write. I'd already picked up Obsidian because of this blog, and an Obsidian vault is just a folder of Markdown files. Claude is pretty good at folders of Markdown files.

The internet calls this a "second brain". Which works if you use your own for other things once in a while.

## Picking a plugin

You can do this with an empty folder and just 'start', but there are plugins that bring the commands and the checks. Claude's first pick was a small one that ran natively on Windows and had very few users. Another one, which I already had installed, needed WSL to write notes on Windows, and that felt like overkill for text files.

I went with [obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain), mostly because more people use it. Not a very scientific method, but if it breaks, I'd like to not be the first one to find out.

It can do a LOT. Background agents, scheduled agents, semantic search, paid research tools, a Telegram bot. I turned all of that off (for now; baby-steps). I wanted a notebook, we can always make it fancy later.

It also has a checker that complains when a note is missing its date or its summary. We fed it a deliberately terrible note to see what would happen. Nothing happened. Turns out the checker needs a little tool called `jq`, I didn't have it, and instead of saying so it just quietly approved everything. Lovely in a friend, useless in a checker. One `winget install` later it started complaining, as it should.

## Who gets to be right

If the same fact lives in two places, which one wins? Boring question, but you'd better answer it before you start copying things around.

The repo owns its own rules, so a fresh clone works without the vault. The vault owns the status, the decisions, the lessons and everything the projects share. If a rule in the vault doesn't match the repo, the repo wins and the vault gets corrected. And a decision only counts as a decision if I made it.

That last one sounds a bit dramatic. I'll come back to it.

Then there were the old memories, a multitude of them across the four projects. Just moving them over would have been the easy way. We checked every one against the repos instead: 17 were already in the repos, 8 went to the vault, 6 were rules that existed ONLY in Claude's memory and went into the repos where they belonged, and 2 were no longer true.

## It remembered, just not that

Pokeping got to go first, as that repo was the most stable. Vault connected, project page written, instructions in place. Then the test: open a completely fresh session and ask what the status of the project is.

It gave a nice, confident answer. From July, 5 months ago...

It had the new notebook right there and answered from its old memory instead. Extremely human, to be fair. The instructions told it the vault existed, but not that the vault wins, so now they say exactly that. Same question, new session, right answer.

The next test was saving something. That worked: right folder, right format, neat little summary. One small detail. It had logged one of Claude's own suggestions as a decision by me.

I'd never decided that. But it was in the notebook, with a date on it, and three months from now I would have believed it. So yes, a decision only counts if I made it. For real.

## The spaghetti phase

If you've ever seen a screenshot of Obsidian, it was the graph. All your notes as dots, with lines between them, looking like you're about to solve a murder.

I opened mine and it was all over the place. Templates, dashboards and two dots with practically the same date as their name. We cleaned that up, gave everything a name that says what's inside, and it looked good. Then the other projects moved in and it was a mess again, with barely any notes in it.

The problem was that every general note linked to all four projects. Technically correct, and it tells you nothing. If everything is connected to everything, you've drawn a ball of wool. So there's a rule now that a link has to tell you something, and the graph went from 40 lines to 17 without losing a single note.

In the middle sits `_CLAUDE`, the file with the house rules. It got hidden in the first cleanup, but I asked for it back. A brain should have a center.

## The review

At the end, a fresh Claude session that hadn't built any of it got to check everything against the plan and the actual repos. It came back with twelve findings. Nothing dramatic, but two of them I liked.

One was about a webshop that had been blocking pokeping. According to the brand new vault, the shop had put up a bot wall. According to pokeping's own notes from August, the wall was mostly us: my scraper looked at perfectly normal pages and decided they were a challenge. We had kept the version where it was someone else's fault.

The other one was about this site. The instructions Claude gets for this blog described a blog that doesn't exist. Wrong folder for the posts, wrong fields at the top of every post, and Tailwind, which I made a point of not using in the very first post here. I hadn't noticed.

So the second brain hadn't made that mistake. My first brain did..

## Is it any good?

Ask me in a few months. It has been running since yesterday, and yesterday was Christmas Eve, so let's not call this a long-term review.

What I can say is that every connected project now starts by reading its own page, and I don't have to explain my NAS again. It's all in a private GitHub repo, and each session pushes the notes it wrote. After [the folder that wasn't a backup](/posts/006-nas-backup), I figured I'd do that part on day one for once. A fifth project has already moved in. GamePile and Kwijt, my game recommender and household budget app, are on a list called "Do not ask", because not everything needs a brain, for now.

I started this because Claude forgot things. Most of the fixing went into things it remembered perfectly well, and that just weren't true.

Anyway, there's already an idea parked in there about running Claude on the NAS, so it can keep working while my PC is off. It's written down now, so I can't forget it. Which also means I no longer have an excuse. Hmm. Didn't think that one through..
