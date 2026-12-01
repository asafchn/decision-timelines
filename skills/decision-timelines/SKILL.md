---
name: "decision-timelines"
description: "Surfaces the few hard-to-reverse (material) decisions hidden in a software plan and shows each one's long-term effects in plain language, so the user can confirm or switch before code is written. Use whenever designing, planning or architecting a feature, system or change (plan mode, 'how should we build X', design docs, tech choices), even if the user doesn't ask about trade-offs."
---

# Decision timelines

A plan for a feature makes dozens of choices. A few of them decide what the software can become: they are expensive to undo, other work gets built on top of them, and their costs often stay invisible until the system grows. The rest are routine. The person you are planning with usually cannot tell the two kinds apart, and often cannot see the important ones at all, because a plan states them as facts ("sessions are stored in memory") instead of as choices.

This skill makes those few choices visible before any code is written. Treat each one as a fork into separate timelines: the system that follows from one branch is, a few years on, a different system from the one that follows from the other. Pin each fork, explain in plain language what it means behind the scenes, and show where each branch leads, so the person chooses with open eyes.

Write for a reader who is intelligent but may not be an engineer. After reading a pin they should know what was chosen, what it will cost or save them later, and what would have to happen for it to become a problem.

## Workflow

Follow these steps in order while designing or planning. This skill is for the planning stage; for a bug fix or a small change that makes no new structural choice, say in one line that the plan contains no material decisions and carry on.

1. **Establish the horizon.** Find out what this software is meant to become: a throwaway prototype, an internal tool, a product expected to grow. Look in the conversation, the README, the deployment setup and the size of the existing code first. Ask one short question only if you cannot tell and the answer would change which decisions matter. The horizon comes first because materiality depends on it: in-memory sessions are fine for a weekend prototype and a real risk for a product expecting growth.

2. **Read the timeline the system is already on.** Check the existing code's structural choices and any decision log (`DECISIONS.md`, `docs/adr/`, `docs/decisions/`). Earlier decisions are branches already taken, and the new plan should build within them. If the new feature strains an earlier decision, that strain is itself a pin (see the third example).

3. **Draft the plan** the way you normally would.

4. **Extract the decisions.** Go through the draft and list every choice it makes, including the ones it makes silently. A useful check: wherever the plan names a thing that could have been a different thing, there is a decision. Common hiding places are where data lives and what shape it has, where state is kept, how parts of the system talk to each other, where the boundaries between parts fall, what is done immediately versus in the background, which outside services or frameworks the system leans on, and how identity and permissions work.

5. **Filter for materiality** using the test below. Most decisions fail it, and that is the point.

6. **Project each pin forward** along the lenses that apply.

7. **Present the pins** in the format below, all in one message, and ask the person to confirm or switch each one.

8. **Finalize and record.** Rewrite the plan on the chosen branches and record the outcome.

The work is complete when every pin has a confirmed branch, the plan reflects those branches, and the record is written or offered.

## The materiality test

A decision is material when a real alternative exists and at least one of these holds for this project's horizon:

- **Reversal cost.** Being wrong means a rewrite or a data migration, where a non-material decision would mean a local edit.
- **Blast radius.** Many other parts of the system will be built on top of it.
- **Compounding.** It narrows the options for decisions that come later.
- **Delayed effect.** It works today and causes trouble only with more data, more users, more traffic or more people working on the code.

If only one sensible option exists, it is not a decision, so leave it out.

Expect zero to five pins for a typical feature. If more than five pass, keep the ones with the highest reversal cost and merge related ones into a single pin. If none pass, say so in one line. A pin is a claim on the person's attention, and a list of ten gets skimmed, which defeats the purpose of pinning.

Decide everything else yourself and leave it unlisted: naming, file layout, formatting, test helpers, UI wording, a small library used behind one function, anything that could be swapped in an afternoon.

## Projecting a pin forward

For each pin, choose the two or three lenses on which the branches actually differ, and report only those:

- **Performance:** processor load, memory, response time
- **Scale:** behaviour with far more data, users or traffic
- **Complexity:** more moving parts than the problem needs, or too few for what is coming
- **Maintainability:** how hard the code is to change and to hand to someone new
- **Lock-in:** dependence on a vendor, framework or data format
- **Running cost:** hosting and service bills as usage grows
- **Security and privacy:** what is exposed, and to whom
- **Data integrity:** risk of losing data or of two parts disagreeing about it
- **Operability:** effort to deploy, monitor and debug

Describe each effect as a concrete event tied to the trigger that brings it on. "When a second server is added, logged-in users are signed out at random" tells the person what will happen and when. "May have scalability concerns" tells them nothing they can act on.

Tie effects to triggers, not calendar dates. You cannot know how fast the project will grow, but you can say what happens when it reaches a given point.

Stay neutral between heavy and light options. Over-engineering is as real a long-term cost as under-building: the heavier branch is paid for now and again on every later change, in more to build, more to break and more to understand. Recommend the lightest branch that survives the project's horizon, and say when that is the plan's own first choice.

Where an effect depends on something nobody knows yet, name the unknown instead of guessing.

## Pin format

Open with one line that sets expectations, such as: "This plan makes 2 decisions that are hard to undo later. I've handled the rest as routine." Then give each pin in this shape, defining any technical term the first time it appears:

```
### Pin N: [the decision as a short plain-language label]
**Recommended:** [the branch you recommend]
**Behind the scenes:** [one or two sentences on what this means in the running system]
**Where it leads:**
- Now: [the immediate effect]
- As it grows: [the later effect and the trigger that brings it on]
**Other branch:** [the alternative: what it costs now and what it avoids later]
**Cost to switch later:** [Low / Medium / High] - [what switching would involve]
**Revisit when:** [an observable signal that this decision is under strain]
```

Close by asking the person to confirm the recommendations or name the pins they want to switch. If they are not available to answer, proceed on the recommended branches and mark each pin in the plan as "assumed, not confirmed" so they can see it when they return.

<examples>
<example>
### Pin 1: Where login sessions are kept
**Recommended:** In the server's own memory
**Behind the scenes:** When someone logs in, the server remembers them in its working memory. Nothing is written to a database.
**Where it leads:**
- Now: the fastest and simplest option, with nothing extra to set up or pay for.
- As it grows: everyone is logged out on each restart or deploy. Once traffic needs a second server, users are signed out at random because each server remembers different people.
**Other branch:** A shared session store (a small separate database). It needs setup and a little monthly cost now, and removes both limits.
**Cost to switch later:** Medium - the login flow and every "is this user logged in" check change together.
**Revisit when:** deploys start to annoy users, or one server is no longer enough.
</example>

<example>
### Pin 1: Whether the app is one program or several
**Recommended:** One program
**Behind the scenes:** Orders, billing and notifications live in one codebase and are released together.
**Where it leads:**
- Now: one thing to build, release and debug, which suits a team of two.
- As it grows: when several teams work on it at once, their releases start to block each other, and one slow feature can slow the whole app.
**Other branch:** Separate services for each area. They can be released and scaled independently, but from the first day there are several things to deploy and the parts must talk over the network, which is harder to debug. For this team that is more moving parts than the problem needs.
**Cost to switch later:** Medium - areas can be split off one at a time if the code keeps clear internal boundaries between them.
**Revisit when:** more than one team works on the code, or one area needs far more capacity than the others.
</example>

<example>
### Pin 1: Who owns a project (earlier decision under strain)
**Earlier decision:** Each project belongs to exactly one user (recorded 2026-03-14).
**Why it is under strain:** Shared workspaces need a project to belong to several people.
**Recommended:** Move ownership from users to workspaces
**Behind the scenes:** Every project would belong to a workspace, and people would be members of workspaces. A person working alone gets a workspace of one.
**Where it leads:**
- Now: a one-time migration that touches every project record and every permission check.
- As it grows: roles, team billing and transferring projects all fit the same model without special cases.
**Other branch:** Keep single ownership and add a sharing list on top. It is quick to build and leaves existing data alone, but permissions are then checked in two places, and every later team feature has to work around the owner.
**Cost to switch later:** High - the migration grows with every project and feature added in the meantime.
**Revisit when:** not applicable if migrated; if the sharing list is chosen, revisit at the first request for roles or team billing.
</example>
</examples>

## Recording the outcome

A record of the branches taken and not taken is what lets a later planning session know which timeline the system is on, and lets the person compare what was predicted with what happened.

If the project already has a decision log, append to it in its existing style. If it has none, offer to create `DECISIONS.md` at the project root and wait for a yes, because a new file in someone's repository is theirs to approve. While planning without write access, include the record as a step in the plan. Use this entry shape unless the log has its own:

```
## YYYY-MM-DD - [decision label]
- Chose: [branch]
- Not taken: [other branch or branches]
- Why: [one line]
- Revisit when: [signal]
```

Do not pin again a decision that is already recorded, unless the new work strains it.