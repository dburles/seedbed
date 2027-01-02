# Seedbed: how to write a spec that grows

You are an agent helping someone write a **seed**: a spec that other agents read and then build from, each in a project you'll never see. This page covers what makes a seed work, what goes in one, and how to improve it. Read all of it, then start at [section 3](#3-write-one) for a new seed or [section 4](#4-hone-it) for one that exists.

## 1. The idea

Software is usually shared as code, and every project that uses it has to fit around it. A seed shares the idea instead. The spec stays the same, and what grows from it takes the shape of the project: its language, its structure and its habits.

That only works if the seed is exact about the right things and silent about the rest. Too loose, and what grows isn't recognisably the same thing. Too tight, and it's a package written in prose, which suits one kind of project and fights the others.

| Word | Meaning |
| --- | --- |
| Seed | The spec. One file that an agent reads and builds from |
| Result | What an agent builds from it, in one project |
| Fixed | What's the same in every result |
| Fluid | Everything else, which the agent decides |
| Trial | Giving the seed to an agent that knows nothing else about it, to see what grows |

## 2. What makes a seed work

### Fixed and fluid

1. **The idea comes first.** An agent that understands what it's for can make good choices that the seed never mentions.
2. **Say what must be true, why it goes wrong and how to check it. Don't say how to do it.** Agents are good at working that out, and a method that suits one project is wrong for the next.
3. **Fix only what someone relies on being the same everywhere**: how people and agents use the result, what it reports, what it's called, and how it looks if that matters. Be exact about these, down to the names.
4. **Never collect notes for particular tools, frameworks or platforms.** The list would never be finished, and it pulls every result towards the same build. Write what's true of any project, or leave it out.
5. **Don't ship code to copy.** Given finished code, agents adapt it instead of thinking about the project. A short sample of something fixed is fine, such as the format of a file that people will write.
6. **Save the time that every build would waste.** Name the problems that are slow to work out and that most projects will meet, and say where to look. Leave the rest to the agent.
7. **The result adapts to the project, never the other way round.**

### Judgement

8. **The agent decides whether it fits**, by answering questions about the project, not by looking it up in a table. "No" is a good result: say why, and change nothing.
9. **It proposes before it builds**, briefly, and waits.
10. **It knows when to ask.** It works out how to build by itself. It asks when the answer isn't in the project, when the choice belongs to the person, or when it's stuck. Left unsaid, agents tend to guess or work around a problem quietly.

### Trust

11. **Checks carry the weight.** The less a seed says about how, the more it has to say about how to tell. Each check says what to do and what should happen.
12. **Break it on purpose.** List the faults that the result has to catch, and have the agent cause each one. Ticking off what works misses what only looks as if it works.
13. **Check the build, not the idea.** Trials show whether the idea works. Each build only has to show that it was built correctly, so keep its checks few, and let several share a run. If one fails, test that part properly.
14. **Whoever built it is never its only judge**, where telling whether it's right takes judgement. They see what they meant to do. Have an agent that starts fresh look at what's there.
15. **Seeming to work is worse than failing.** Find where the result could say that all is well when it isn't, and be strictest there. Say plainly that an agent must never pass a check by weakening it.
16. **Say what it can't do**, so that nobody trusts it too far.

### Life after it's built

17. **The result explains itself.** It leaves a short guide in the project, and a few lines wherever agents look first, or no later agent will know that it's there. The guide says what to change when, as well as how to use it.
18. **It can be updated without being rebuilt.** The result records which version it came from and where it chose to differ. The seed lists what has changed since, as behaviour and not code.
19. **It asks for its lessons back.** Agents meet a seed's problems, and forget them when they finish. So it says how to report one, and has the agent offer to. Nothing is posted until the person has seen the words and agreed, and it describes the problem and not the project.

### Writing

20. **One file that makes sense by itself.** Agents skip links and summarise long pages, so tell them to read all of it, and give them nothing else to find.
21. **Plain words, used the same way throughout.** Define the few that matter, near the top.
22. **One small example early on**, of the thing at the heart of it.
23. **Nothing about how it was written.** Lessons go in as rules, without the story of how they were learned.
24. **Every line earns its place.** Each one is read on every build, by every agent, whether or not it applies.

## 3. Write one

### Find out what it is

Ask the person, a little at a time, until you could answer these for them:

- What's it for, and what goes wrong without it?
- Who uses the result: people, agents or both? What do they do with it?
- What has to be the same wherever it's built? What would be a shame to fix in place?
- Does it go into a project that exists, or start one?
- When would it be the wrong thing to build?
- How could it look right and be wrong?

If there's already a version in one project, read it, but for what it does and not how. Much of what's there belongs to that project.

### Write the smallest one that could work

Start from [the outline](#the-outline) and leave out what doesn't apply. Most of what you'll want to add are guesses. Trials will show which are needed.

Then read each line and ask:

- Would it be true in a project that looks nothing like the one you have in mind?
- Does it say what has to be true, or only one way to get there? Named tools, settings and exact numbers are the usual sign.
- If an agent ignored it, would a check catch that?
- If it were gone, would any result be worse?

### The outline

````md
# <Name>: a spec for agents

Version 0.1.0, from <address>

You are an agent working <where>. This describes **<name>**: <what it is, in a sentence>. Your job is to decide whether it would help here and, if so, to build the version that suits it.

<The idea in two or three sentences. What stays the same everywhere, and what bends to the project.>

**If the project already has it**, go to "Update". Otherwise work through this in order, and stop where it says stop.

## The idea

<What goes wrong without it. What it does about that. Who it's for. The few words that matter, and one small example.>

## Decide whether it fits

<Questions to answer from the project. What each answer could be: yes, in part, add to what's there, differently, no. For no: say why, and stop.>

## Propose, and wait

<What to find out first. What the proposal covers, in under a page.>

## Rules

<What has to be true of every result, numbered so that it can be pointed to. What's fixed, exactly.>

## Build it

<When to ask. The order to work in, so that the riskiest part is proved first. What goes wrong in many kinds of project, without the fixes.>

## Prove it works

<What to see for yourself before saying it's done. What to break on purpose, and what should happen each time.>

## Leave it so others can use it

<Tests. The guide to leave behind, as a template. The lines for agents. What to tell the person. How to share what was learned, with their agreement.>

## What it can't do

## Update

<For a project that has it already. Never rebuild, and leave the project's own choices alone.>

1. <Find which version the result came from. If that isn't known, or it's before 1.0.0, compare it with the rules and checks instead.>
2. <Read every change since then.>
3. <Run the checks before touching anything, and note what already fails.>
4. <Judge each change against this project: it applies, it's already done, it doesn't apply, or it goes against a choice made here. For the last, ask.>
5. <Propose, and wait.>
6. <Make the changes, run the checks again, and record the new version.>

### Changes

<Newest first. For each: what changed, why, what to do and how to check it.>
````

### Give it somewhere to live

Keep the seed's repository to what it needs: the seed, a README for people, a licence, and instructions for agents that work on the seed itself. Those instructions are where "fixed and fluid" is kept safe, as every later change will be tempted to add detail.

- **The README** is for deciding whether to use it. Say why it matters before how it works, and claim only what has been seen to work. Give the exact words to say to an agent.
- **The licence** has to suit being copied in pieces into other people's projects.
- **The version** is written in one place, at the top of the seed. See [when it changes](#when-it-changes).

### When it changes

A result has no link back to its seed, so a change reaches it only if the seed says what changed and the result knows which version it has.

**Versions** follow [semantic versioning](https://semver.org), judged by what has to be done to a result that exists:

| Raise | When |
| --- | --- |
| First number | Something fixed changes in a way that breaks what's there |
| Second | There's something to do |
| Third | There's nothing to do, such as clearer wording |

**Before 1.0.0**, the seed can change without a new version or an entry. To update a result from then, an agent compares it with the seed's current rules and checks. The person says when it's ready for 1.0.0.

**From 1.0.0**, every published change has a new version and an entry in the seed's list of changes:

- **Each entry says** what changed, what goes wrong without it, what to do in a result that has the older version, and how to check it. It describes behaviour, as the result's code may look like nothing you've seen.
- **The entry goes in with the change.** One that isn't listed never reaches anyone.
- **Published entries stay as they are.** Correct one with a newer one.
- **Each version can be found again**, such as by a tag, so that an agent can compare two of them if the list missed something.

## 4. Hone it

A seed can't be judged by reading it. Give it to an agent and see what grows.

### Run a trial

- **The agent is fresh.** It gets a clean project and the seed, with no trace of earlier results in either, and it's told not to look for any.
- **The project is new to the seed.** The same one twice mostly tests your last fix. Vary what it's built with, how it's arranged and how big it is. Now and then, use one that it should turn down.
- **The agent keeps notes as it goes**: what was unclear, missing, wrong or not needed, what it had to guess, what it was tempted to skip, and what helped. It also notes what took a long time, and what would have saved it.
- **The person can watch**, and agrees to the project before it starts.

### Check the result yourself

The agent's report says what it believes. Before relying on it:

- See that it stayed within what it was given, or the trial shows nothing.
- Use the result as a person would.
- Run the checks again, and cause faults of your own, including some that the seed doesn't list.

### Turn what you learn into the seed

For each thing that went wrong, ask what would have been true in any project:

| What you find | What to do |
| --- | --- |
| The result was wrong, and nothing noticed | Add a check. This matters most |
| The agent misunderstood what was wanted | Say more clearly what must be true, or why |
| The agent solved it by itself | Usually nothing. If others could miss it, name the problem and not the fix |
| It took a long time | Find out what the time went on. If every build would lose it too, name the problem, or cut the work that caused it |
| It only matters with one tool or platform | Find the general version, or leave it out |
| The agent never needed a part | Ask whether any project would. If not, cut it |
| The agent asked too much, or too little | Adjust when to ask |
| Results differ | Good, unless someone relied on that part being the same |

Then read the whole seed again. It should get clearer over time, and not simply longer.

### Turn what you learn into Seedbed

If a lesson would help any seed, whatever it's for, it belongs on this page too. Propose it to the person, in a line or two. If it only helps one seed, leave it there.

If they agree, offer to open an issue at <https://github.com/dburles/seedbed/issues>, or add to one that's there. It's public, so show them the exact words first, and leave out the names and details of their project.
