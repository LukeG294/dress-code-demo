# Dress Code Decoder

Type a dress code like "smart casual recruiting mixer" and get clear guidance on what to wear. If the phrase could mean quite different outfits, the app says so instead of guessing.

**Live:** https://dress-code-decoder-one.vercel.app

## How it works

```
form -> POST /api/decode -> validate + rate limit -> Claude -> check reply -> UI
```

The model is `claude-sonnet-5-5` via the Anthropic Messages API (TypeScript SDK), in a Next.js app. The key stays on the server.

Start with [`prompt.ts`](src/lib/prompt.ts), [`schema.ts`](src/lib/schema.ts) and [`anthropic.ts`](src/lib/anthropic.ts).

## Prompt and output format

- **Structured output.** Claude answers by calling one tool. The reply is `decoded`, `ambiguous` or `off_topic`, so the UI always knows what to draw.
- **Two checks.** Strict mode fixes the shape; zod checks the rules it can't express, such as "2-3 outfits". A bad reply gets one repair attempt. (`tool_choice` is `auto` because this model rejects forced tool use.)
- **Made to scan.** Word limits keep text short, and each garment comes from a fixed list that picks its icon.
- **The prompt** has a 1-5 formality scale, the ambiguity rule, style rules and four examples that are kept out of the test set.
- **No default.** With "Either" selected, outfits cover a dress or skirt as well as trousers. People can also choose Women or Men.
- **Untrusted input** is wrapped in tags and treated as data, never as instructions.

## Vague or unclear input

A phrase is flagged only if its plausible readings would lead to **materially different outfits**. Otherwise it is decoded, with assumptions listed.

| Mode | When | What they see |
|---|---|---|
| Ask | The person can likely answer | One question, such as "which era?" for "nostalgic festival fits" |
| Options | They may not know | Two or three readings, each with its own outfit |

Claude writes the question, choices and readings for each phrase, and picks the mode, so they can vary between runs.

- Every ambiguous reply includes an outfit that works either way.
- People can type their own answer, skip the question, or go back and try another prompt.
- A question is never followed by another question to keep it simple.

## Evals

`npm run eval` sends 32 phrases to the real API and checks the status and formality level. They include typos, slang and emoji. The latest full run passed **32/32**.

Read the score with care: It does not judge whether the outfit advice is good, just that the replies follow the prompt's rules.

## What I'd build next

- **Clean sharing:** share the decoded dress code so friends can weigh in (polished share flow with a link to the decoder/main app)
- **Advice feedback:** let people rate or comment on a result, so quality is vetted by real people.
- **Improve based on real language:** see which questions people skip or choose to answer in their own words, and use that to improve the decoding.

## Run locally

Needs Node 22+ and an Anthropic API key.

```bash
npm install
cp .env.example .env.local   # add your ANTHROPIC_API_KEY
npm run dev
```

`npm test` runs offline. `npm run eval` makes 32 billed API calls.

The rate limit (20 requests per 10 minutes) is held in memory per server instance.
