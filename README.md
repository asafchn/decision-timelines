# decision-timelines

A Claude plugin for the planning stage of software work. A plan for a feature makes dozens of choices, and a few of them are expensive to undo. This plugin makes Claude find those few, pin them, and explain in plain language where each branch leads, so you can confirm or switch before any code is written.

Status: first draft (0.1.0), not yet tested against real plans.

## What it does

While designing or planning, Claude:

1. Works out what the software is meant to become (prototype, internal tool, growing product).
2. Reads the decisions the project has already made.
3. Drafts the plan, then extracts every choice the plan makes, including the silent ones.
4. Keeps only the material decisions: hard to reverse, widely depended on, compounding, or with delayed effects.
5. Shows each one as a pin and asks you to confirm or switch.
6. Records the branches taken and not taken in the project's decision log.

Routine choices such as naming and file layout are left alone.

## Example pin

```
### Pin 1: Where login sessions are kept
**Recommended:** In the server's own memory
**Behind the scenes:** When someone logs in, the server remembers them in its
working memory. Nothing is written to a database.
**Where it leads:**
- Now: the fastest and simplest option, with nothing extra to set up or pay for.
- As it grows: everyone is logged out on each restart or deploy. Once traffic
  needs a second server, users are signed out at random.
**Other branch:** A shared session store. It needs setup and a little monthly
cost now, and removes both limits.
**Cost to switch later:** Medium - the login flow and every login check change together.
**Revisit when:** deploys start to annoy users, or one server is no longer enough.
```

## Install in Claude Code

The repository is private, so the machine needs git access to it.

```
/plugin marketplace add asafchn/decision-timelines
/plugin install decision-timelines@asafchn
```

## Layout

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   lets the repository be added as a marketplace
skills/decision-timelines/SKILL.md   the skill itself
```
