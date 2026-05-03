# skeptic

A sharp prompt that gives engineering teams without a DS the questions a senior DS would ask before they ship.

Not an agent. Not a platform. One opinionated prompt + a few real war stories, designed to push back on metric/measurement decisions before they harden.

## Who this is for

Eng managers and senior ICs at companies without dedicated DS support, who are about to:

- Define success for an AI/agent product
- Pick a launch criterion or experiment OEC
- Set up dashboards a stakeholder will look at

The thesis: most of these decisions get made on instinct + whatever ChatGPT returned. There are 5 questions a senior DS would force into the room. This prompt is those 5 questions, with real stories attached.

## How it works

Paste your context into the prompt. Get back a structured push-back on 5 dimensions:

1. **Decision coupling** — what action does this metric trigger? If none, it's decoration.
2. **Metric type** — north star vs OEC vs guardrail vs proxy. Mixing these is the #1 source of org misalignment.
3. **Proxy gap** — where does your metric diverge from the real outcome, and in what scenario does the gap blow up?
4. **Gaming / segment harm** — if the team optimized this number 100%, what bad behavior shows up? Which user segment gets sacrificed?
5. **Saturation** — is this metric already maxed out? How much room is left to move it?

Each check has a war story inline as few-shot, so the push-back lands as "I've seen this go wrong" rather than "here is a textbook concept."

## Usage (v0)

```
1. Open prompt.md
2. Paste it into Claude.ai or your tool of choice as a system message
3. Provide your project context: what the product does, who the user is, what metric you're considering, what decision it will inform
4. Read the push-back. Disagree with anything that doesn't apply.
```

CLI wrapper TBD once the prompt stabilizes. Not before.

## What this is NOT

- Not a replacement for a DS. It's a checklist with teeth.
- Not a RAG system. The corpus is small enough to inline as few-shot.
- Not deployed. No web UI, no Slack bot, no API. Distribution is a GitHub repo and a copy-paste.
- Not comprehensive. It covers measurement decisions only. Not experiment design, not causal inference, not modeling.

## v0 success criteria

5 real users. At least 3 say "I hadn't thought of that" on at least one of the 5 checks.

If <3: the prompt is not sharp enough. Iterate the prompt, do not add features.
If ≥3: stable enough to wrap in a CLI and share more widely.

## Roadmap (only if v0 succeeds)

- More skepticism modules beyond MEASURING_SUCCESS (e.g. EXPERIMENT_DESIGN, LAUNCH_READINESS)
- Router that picks the right module from the user's question
- Retrieval over a larger war-story corpus once N > ~50 stories
- Distribution: CLI, then Slack bot if pull is real

None of this gets built before v0 hits its bar.

## Provenance

Spun out of a /office-hours session on the `yujun_agent` portfolio project (2026-05-02). The portfolio version stays a RAG-over-interview-notes showcase for hiring managers. This repo is the product cut: a single sharp layer for real users, no architecture theater.
