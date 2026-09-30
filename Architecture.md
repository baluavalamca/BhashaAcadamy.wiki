# Architecture

```mermaid
flowchart LR
  B["Browser<br/>React 19 SPA<br/>Web Speech + MediaRecorder"] -- "/api/* + x-ai-* headers" --> S["server.ts<br/>Express :3000"]
  S --> D{"AI dispatcher"}
  D --> G["Gemini"] & O["OpenAI"] & A["Anthropic"] & DS["DeepSeek"] & OR["OpenRouter"] & OL["Ollama"]
  D -. "no key / error" .-> M["built-in sample payloads"]
```

## Server (`server.ts`)

- Express on port 3000; Vite middleware in development, static `dist/` in production.
- `getAiConfigFromHeaders()` reads the provider, model, key and endpoint the browser chose.
- One dispatcher sends each prompt to Gemini, OpenAI, Anthropic, DeepSeek, Ollama or OpenRouter.
- Mock builders (`getMockLessonPayload`, `getMockSpeechAnalysis`, `getMockDeepDive`) keep the app usable without AI.

## Front end (`src/`)

| Path | Contents |
|---|---|
| `App.tsx` | Views (Map Road, Arena, Badges, Kids, Grammar, Planner, Roadmap, Games, Quiz, Speech) and the learner profile |
| `components/` | Dashboard, TopicSearchAndLearn, AlphabetAndVocabulary, GrammarExplorer, SpeechPractice, QuizSection, KidsGamesArena, BadgeRoom, DailyChallenges, StudyPlanDirector, TeluguRoadmap, VisualConceptIllustrator, NotificationCenter, Onboarding, AiConfigModal |
| `lessons/` | Classroom lessons by school stage (`pp_primary`, `primary_school`, `primary_upper_school`, `middle_school`, `high_school`) and their types |
| `data/` | Game vocabulary, generated words, grammar data, learning plan, rhymes |
| `languagesData.ts` | The nine supported languages |
| `curriculumData.ts` | Curriculum structure |
| `speechHelper.ts` | Read-aloud helpers over the browser's speech synthesis |

## Storage

No database: the learner profile, progress, badges and AI settings are kept in the browser. Clearing site data resets
them.
