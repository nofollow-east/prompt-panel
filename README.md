# Prompt panel

A free tool from the Nofollow East Lab. Ask one question to several AI assistants and compare which ones mention your brand and which competitors they name.

**Status:** v1

## What it does
- Sends your question to ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google) and Perplexity using your own API keys.
- Highlights your brand and competitors in each answer.
- Shows whether your brand is mentioned, its order among the names mentioned, competitors named, and any sources returned.
- Demo mode shows sample answers with no keys.

## Privacy
Everything runs in your browser. Keys stay in the page's memory and are sent only to each provider. Nothing is stored. Use restricted keys.

## Limits
- These are API answers, not the consumer apps. Most APIs answer from training data without searching the web, so results can differ from what people see in the apps. Perplexity's API searches the web and returns its sources.
- Answers vary run to run. Run each question several times.
- Model names are editable because providers retire and rename models. Defaults may need updating.
- Browser calls depend on each provider allowing direct browser requests (CORS). If a provider blocks it, you will see an error on that card.

## Run locally
No build step. Open `index.html` in a browser.

## License
MIT
