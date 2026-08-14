# claude-verifier

A read only subagent for [Claude Code](https://claude.com/claude-code) whose entire job is to **try to
disprove** the claim that a change is live.

## Why

The failure mode is boringly consistent: a deploy reports success, the agent says the change is live,
and it is not. The agent that made the change is the worst possible judge of whether the change
worked, because it carries the whole context of having just made it, and that context reads as
confidence.

This agent starts with none of that context. It receives one concrete claim, for example "the organic
section is gone from the live report", and it goes and reads the live state to attack it. Fresh eyes,
no memory of the work, no confirmation bias, and no write access so it cannot quietly fix what it was
asked to check.

## When to use it

- After any deploy, before telling the user it is done
- After a build that mutates an external system (ads accounts, CMS, DNS)
- When the user doubts a past fix ("didn't we already fix that?")

## Install

Drop `verifier.md` into `~/.claude/agents/`. Claude Code picks it up as a subagent type; the
description contains the trigger conditions, so it can also be dispatched proactively.

Tools are deliberately limited to `Read, Grep, Glob, Bash, WebFetch`. No write tools, on purpose.

## Origin

It came out of an audit of my own session transcripts, which showed the same pattern repeatedly: a
change declared done, followed by the user pointing out it was not. Cheaper to spend one subagent than
to lose the user's trust in every "done".

MIT licensed.
