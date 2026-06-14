# Tea Project — Vision & Handoff

> **Status:** Planning / brain-dump (living document)
> **Started:** 2026-06-14
> **Owner:** Zachariah
> **Builder:** (friend — summer internship / learning project)

This is a **living document**. The top sections (Vision, Hard Constraints, Goals) define
*what* we want and the boundaries it must live within. Everything about *how* to build it —
language, frameworks, database, LLM runtime, schema, architecture — is **deliberately left
open**. Figuring that out is the point of the project.

New thoughts get added to the **Running Log** at the bottom, dated.

---

## The Big Idea

A self-hosted **"tea bot"**: a local LLM that knows me (and eventually others) and our tea
preferences, remembers everything about our tea life, and stores it in a database we design
ourselves. Around that brain, a small **web app** for recording and exploring tea — especially
gong fu sessions — where the LLM does almost all the work and the human barely has to click or type.

It should feel less like filling out forms and more like talking to a knowledgeable tea friend
who never forgets anything.

## Why This Project Exists

- A real, end-to-end product to **learn software development on** — database, backend, frontend,
  and a local LLM, all working together.
- It's a genuine tool I'd actually use, not a throwaway exercise.
- It's a natural on-ramp into **homelab** work (self-hosting, services on a local network,
  running models locally).
- The builder owns the technical decisions. Getting them wrong, learning why, and redoing them
  *is* the curriculum.

---

## Hard Constraints (non-negotiable)

These are set. Everything else is open.

1. **Runs on the homelab.** Self-hosted on the local network — not a cloud SaaS.
2. **Local / self-hosted LLM.** The bot's brain runs locally. No external LLM API
   (no OpenAI, Anthropic, etc.) as the core dependency.
3. **LLM-first UX.** The primary way to interact is *conversational* — minimal clicking and
   typing. Manual forms/buttons are allowed, but only as a fallback, never the main path.
4. **A real, designed database.** Preferences and tea-session data persist in a database that
   we intentionally design and create (not just a pile of text files).

---

## Goals & Capabilities (the "what", not the "how")

Roughly in the order the vision builds. These are **outcomes to aim for**, not a build sequence —
sequencing is the builder's call.

### 1. The Tea Bot (memory + preferences)
- Knows me and remembers everything about my tea preferences over time.
- Can hold preferences for **multiple people**, kept distinct.
- I tell it things in plain language; it figures out what to store and stores it.
- I can ask it things in plain language ("what oolongs have I liked?", "what should I brew
  tonight?") and it answers from what it knows.

### 2. The Database (designed by us)
- Persists tea preferences and the data behind everything else.
- Designed intentionally — what's a tea? a session? a person? a preference? how do they relate?
- The bot reads from and writes to it.

### 3. The Web App — Tea Session Logging
- Record details of tea sessions, especially **gong fu** (the tea, water, vessel, ratios,
  steep times/counts, observations per infusion, mood, etc.).
- The LLM does the heavy lifting: I describe the session, it captures the structured details.
- Manual entry exists as an option for when I want it.

### 4. Tea Explorer / Onboarding
- A way to introduce someone to tea and to explore what's in the system.
- **Flavor-wheel-first** perspective — start from taste/aroma and navigate outward to teas,
  rather than starting from a list of tea names.

---

## What's Open (the builder decides — this is the learning)

I am **not** prescribing any of this. Research it, pick something, write down *why* you picked it,
and change your mind later when you learn more. Wrong turns are expected and welcome.

- Programming language(s) and frameworks (backend and frontend).
- Which local LLM runtime and which model(s).
- How the LLM talks to the database and to the app.
- Database engine and the actual schema design.
- How "memory" works (what gets stored, how it's recalled, how the bot stays consistent).
- How structured data gets reliably extracted from free-form conversation.
- How it's deployed and run on the homelab.
- Where the flavor wheel data comes from and how it's modeled.
- Everything else not listed under Hard Constraints.

When you make a real decision, jot it in the **Running Log** with a one-line "why." That record
of your reasoning is as valuable as the code.

---

## Open Questions / Things to Think About

(A scratch list — add to it freely. Not assignments, just things worth chewing on.)

- What does "remembering everything" actually mean in practice? Where's the line between useful
  memory and noise?
- How do you keep multiple people's preferences from bleeding together?
- How much should the bot infer vs. ask to confirm before saving something?
- What's the minimum first version that's actually usable and fun?

---

## Running Log

> Newest entries at the bottom. Date everything. Capture thoughts, decisions, dead ends, links.

### 2026-06-14 — Zachariah
- Initial brain-dump captured (this document).
- Core vision: local "tea bot" LLM with persistent memory of tea preferences for me + others,
  backed by a database we design.
- Wants a web app for logging tea sessions (gong fu focus) where the LLM does almost all the work.
- Wants a tea explorer/onboarding that starts from a flavor-wheel perspective.
- Decided: this is a learning handoff for a friend — **they** make all the technical decisions.
  I set the vision and the hard constraints only.
