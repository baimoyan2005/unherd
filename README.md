# Unherd

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**Everyone answers the same five questions. The rarest right answer wins.**

Unherd is a daily trivia game built for [Pollinations Quest #23934](https://github.com/pollinations/pollinations/issues/23934) (*Rarest right answer: a daily trivia game*). There is no multiple choice: you type your answer, then a crowd of eight simulated players answers the very same questions and your points are settled by how alone you were. A text model on Pollinations drafts the day's questions, plays the crowd, and fact-checks every answer.

![Unherd screenshot](screenshot.png)

![A settled edition: total, rank, and the herds each answer landed in](screenshot-result.png)

## Play

**https://baimoyan2005.github.io/unherd/**

1. Click **Connect Pollinations** in the header. Sign in and approve a scoped key (text models only, $2 default budget, 7 days). Every request is paid from **your own Pollinations balance** — quest credit works.
2. Hit **Play today's edition**. Five open questions are drafted and frozen for the day.
3. Type a 1–3 word answer for each, or pass. Then the crowd answers too.
4. Read the settlement: every valid answer is grouped into a herd, and each group is paid `100 ÷ players in it`. Alone: 100. Two of you: 50. All nine: 11. Wrong or blank: 0. Perfect edition: 500.

Each edition is one shot. Earlier editions sit in the lobby as archive chips, and a new one is drafted every morning from the date.

## How it works

- 100% static, single `index.html`. No build step, no backend, no tracking, no cookies of its own.
- Sign-in uses the drop-in `<polli-connect>` web component from `@pollinations/ui`, so the app never sees or stores passwords and never asks for a pasted API key.
- Every model call goes to `https://gen.pollinations.ai/v1/chat/completions` with `openai/gpt-5.4-nano` (a text model available to quest credit; no paid-only models).
- **Deterministic daily edition.** All seeds are derived from the edition date, so every player gets the same questions and the same crowd:
  - an editor call drafts 10 candidate questions;
  - a second call vets each for a real spread of valid answers (8–40), and the five best — one per topic — are kept;
  - a crowd call plays eight fixed characters (The Obvious, The Show-off, The Minimalist, The Overthinker, The Casual, The Neighbour, The Contrarian, The Wildcard) answering in character;
  - five parallel judge calls fact-check every answer and give answers that mean the same thing one canonical key (`USA` = `United States` = `America`), so aliases share a herd instead of splitting it.
- Scoring, grouping, matching and the table are plain client-side arithmetic over the judge's verdicts.
- Cost per edition is about $0.004; the edition data is cached in `localStorage` so a reload never pays twice.

## Quest

Built for **#23934 — Rarest right answer: a daily trivia game**:

- A daily game where everyone gets the same open questions; answers are free text; the rarest valid answer scores most.
- Built on Pollinations models, runs entirely in the browser, Pollinations is the only backend.
- Players sign in and pay from their own balance; the complete default experience runs on quest credit.
- New public repository created for this quest (22 Dec 2026).

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8080
# http://localhost:8080
```

`polli-connect` matches the page URL as the OAuth redirect, so any static host works.

## License

MIT
