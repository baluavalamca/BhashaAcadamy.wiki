# AI and Speech

## API endpoints

| Route | Input | Returns |
|---|---|---|
| `GET /api/health` | — | Server status |
| `POST /api/explain-topic` | `topic`, `language`, `conceptLevel` (Beginner / Intermediate / Advanced), optional `userAge`, `userInterests` | A lesson for that topic in the target language with English and Hindi explanations |
| `POST /api/analyze-speech` | `base64Audio`, `phrase`, `language` | Accent-coach feedback on the recording |
| `POST /api/conjugate` | `subject`, `gender`, `tense`, `verb`, `language` | The conjugated verb with explanation |
| `POST /api/deep-dive` | a word and language | A deeper look at the word: meaning, usage and cultural notes |

When the default provider (Gemini) has no key, `explain-topic`, `analyze-speech` and `deep-dive` return built-in **sample
payloads**, and they fall back to those samples if a model call fails — the UI never breaks.

## Providers

The **AI settings** dialog lets a learner choose the provider, model, key and (for Ollama) endpoint:

| Provider | Notes |
|---|---|
| **Gemini** (default) | Server key `GEMINI_API_KEY`, or a personal key |
| OpenAI | Personal key |
| Anthropic (Claude) | Personal key |
| DeepSeek | Personal key |
| OpenRouter | Personal key, or the server fallback `OPENROUTER_API_KEY` |
| Ollama | Local models; set the endpoint |

The browser sends the choice to the server in request headers (`x-ai-provider`, `x-ai-model`, `x-ai-key`,
`x-ai-endpoint`), and the server's dispatcher calls the right API.

## Keys and privacy

- A **personal key** typed into the settings dialog is saved in that browser's local storage and sent to your own server
  with each AI request. Use it only on your own device.
- For any shared or public deployment, prefer a **server key** in the environment so no key lives in the browser.
- Speech recordings are sent to the server only for that one analysis request.
