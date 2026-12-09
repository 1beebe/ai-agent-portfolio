# How I run my own work with an agent team, a second brain and a work log

**Bottom line:** I run my business with about a dozen AI agents across Grok and Claude, and Codex reads the same rules. They work because each one has a narrow lane, they share one plain-text memory, they hand work to each other through one inbox, every one of them writes down what it made, and they review their own work each week. Nothing goes out without my yes. In six weeks the work log collected 200+ entries, and "which agent made that, and where is it?" now takes one search.

This is the pattern, not the contents. The vault itself is private.

## The problem

If something isn't in front of me, I forget it. That's true of an AI tool I researched, a stray idea, or a decision I made last Tuesday.

Adding AI made it worse before it made it better. I had agents in different apps, each starting cold, each holding a piece of the picture. I'd re-explain context in every session. Agents redid each other's work. And once I genuinely couldn't tell which agent had trimmed a recording or where the file had ended up.

More agents weren't the fix. Shared memory, clear ownership, and a paper trail were.

## What changed

For most of the year I worked locally, usually with just Claude Code. Then I figured out how to work with more than one agent at a time. Different agents have different strengths, and when I run out of usage on one tool, I can carry on the same work in another. The shared vault is what makes that hand-off possible, because every agent reads the same notes and writes to the same log.

You can see the change in my commit history.

![Bar chart of my GitHub commits per week in 2026. Weeks stay under about 30 commits until late October, then jump to between 58 and 76 a week.](images/github-commits-2026.png)

*My GitHub commits per week in 2026, across public and private repos, counted from GitHub's commit search on December 5. The second brain repo started on July 11, and from then until late October I averaged about 12 commits a week. On October 26 the agents started sharing one work log, and from then through December 5 it was about 70 a week.*

## What I built

### 1. A second brain the agents share

A vault of plain markdown notes in Obsidian, mirrored to a private GitHub repo so every agent, on any platform, reads the same thing. I'm the editor; the agents are librarians.

- **Every note carries the same frontmatter:** type, source, status (current or superseded) and volatility (durable or perishable). Folders are a rough home. The metadata does the finding.
- **Durable versus perishable** lets a freshness pass retire stale notes (AI tool tactics go stale fast) without touching the frameworks and lessons that still hold.
- **Write, don't delete.** Outdated notes move to an archive or get marked superseded. Nothing is deleted without my say.
- **Screen before writing.** Credentials and tokens are stripped at capture, and notes about other people stay minimal and professional.
- **One instruction file** at the root (`CLAUDE.md`, mirrored as `AGENTS.md` for other tools) holds the shared rules, so a new agent on a new platform starts from the same conventions.

### 2. Agents with lanes, not a swarm

Each agent owns one scope and reads only what that scope needs:

| Lane | Owns |
|---|---|
| Chief of staff | Routing requests, the morning brief, the cross-lane view |
| Job search | Roles, resumes, the application tracker |
| Offer strategy | Packaging and positioning for consulting |
| Outbound | Prospect research and outreach drafts |
| Brand | LinkedIn, visual identity, post drafts |
| Blog | Answer-shaped posts for my site, published only on "ship it" |
| Warm outreach | Notes to people I already know |

Three rules keep them in their lanes:

1. **Scope is ownership.** An agent writes only in its own scope.
2. **Read on demand.** It pulls the one note it needs, not the whole vault, so its context stays small.
3. **One seam.** Agents don't read each other's folders. To hand something over, an agent drops a handoff note in the inbox.

### 3. Handoffs with a template

A handoff is a short file with three parts: **Ask** (one or two sentences), **Context** (links to the notes), and **Done when** (what a finished answer looks like). The receiving agent writes its reply directly under the request. Entries are append only, and nobody force-pushes.

That third part matters most. "Done when" turns a vague request into one an agent can actually finish and I can actually check.

### 4. A work log every agent writes to

Every agent appends one line when it finishes something for me:

```
YYYY-MM-DD | agent (platform) | what it made | where it lives
```

Deliverables, not steps: a file, a draft, a page, a repo change, or a message I approved and the agent sent. Append only. An agent that can't reach the repo ends its reply with the same line starting `LOG:`, and the next inbox sweep files it.

From October 26 to December 4 the log collected 203 entries from more than ten agents across Grok and Claude.

### 5. A kill or keep inventory

A separate inventory lists every agent and scheduled routine with its last useful signal. Each Monday the chief of staff reviews it, and anything with no useful signal for two weeks becomes a candidate to pause or delete. I make the call.

### 6. A weekly self-review

The Grok agents started it. On December 6 the Claude agents got the same instructions, and the first Claude review ran that day. Once a week each one reviews its own work and turns what it learned into something that lasts: a shared skill any agent can reuse, or a rule in its own memory. One week, the chief of staff turned its event promotion into a reusable kit (plain-text post copy with full links, one call to action, reminder emails a day and an hour before). The brand agent saved three rules, including no calls to action on holidays and always checking the live post for a formatting bug. Outbound wrote a shared skill for short pitch videos. Each change lands in the work log, so I can see what each one learned.

## What I learned

- **Approval is the architecture.** No agent sends, posts, submits or merges without my explicit yes in chat, and no agent treats another agent's say-so as my approval. That one rule is what lets me give agents real access.
- **Never invent, always ask.** Agents leave a gap or ask rather than guess a fact, a price or a date. A guessed fact in a resume or proposal costs more than the question.
- **Collisions are normal, so make them safe.** When two agents append at once, git catches it. The rule is pull, append, push, and if a merge conflicts, stop and show me. We merge and keep both sets of lines; nobody rewrites history.
- **Lessons have to land somewhere.** A self-review that ends in a note gets forgotten. One that ends in a skill or a memory rule changes what the agent does next week.
- **Agents go stale quietly.** The inventory caught a weekly routine with no signal for about ten weeks and two scheduled reminders that never fired. Without the Monday review I'd never have noticed.
- **Ownership by folder breaks down.** One folder ended up holding three lanes' work. The fix was ownership by note, written down, until it's worth splitting the folder.

## Why it's in my portfolio

This is the same pattern I teach teams: clear scope, small context, a shared source of truth, and a human who owns the output. It's how I'd set up AI for a team that has five tools and no idea who did what.

[Back to the portfolio](../README.md)
