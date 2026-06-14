# Tea Project

A self-hosted **"tea bot"** — a local LLM that remembers tea preferences (mine and others'),
backed by a database we design — plus a small web app for logging tea sessions (gong fu focus)
and a flavor-wheel-first tea explorer. The goal is an LLM-first experience: you mostly *talk* to
it, with manual entry only as a fallback.

## Start here

**Read [`PLAN.md`](PLAN.md) first.** It is the source of truth for this project:

- the **vision** and why it exists,
- the **hard constraints** (the few things that are fixed), and
- the **goals**, plus everything that's intentionally left open.

## How this project works

This is a learning project. **You own all the technical decisions** — language, frameworks,
local LLM runtime, database, schema, architecture, how it's deployed on the homelab. None of
that is decided yet, and that's on purpose.

There are only two rules:

1. Stay inside the **Hard Constraints** in `PLAN.md`.
2. When you make a real decision, write it (and a one-line *why*) in the **Running Log** at the
   bottom of `PLAN.md`. The record of your reasoning matters as much as the code.

Wrong turns are expected and welcome — figuring out *how* is the whole point.
