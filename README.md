# PrepSphere

A placement-preparation web app covering learning roadmaps, interview practice and job-application outreach, with LLM-backed generation features. It is also a small engineering study of two ways to integrate an LLM API: a direct synchronous proxy and a schema-validated asynchronous job queue.

[**Live demo**](https://prepsphere000146.vercel.app) · [**Source**](https://github.com/yamini-nlp/PrepSphere) · [Architecture](#architecture) · [Evaluation](#evaluation) · [Limitations](#limitations)

![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=node.js&logoColor=white)
![BullMQ](https://img.shields.io/badge/Queue-BullMQ_+_Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Zod](https://img.shields.io/badge/Validation-Zod-3068B7?style=flat-square)
![Groq](https://img.shields.io/badge/LLM-Groq_API-F55036?style=flat-square)
![Vercel](https://img.shields.io/badge/Frontend-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

---

## Screenshots

<p align="center">
  <img src="docs/pathfinder.png" alt="Pathfinder roadmap output" width="49%"/>
  <img src="docs/mock%20my%20interview.png" alt="MockMyInterview topics and questions" width="49%"/>
</p>
<p align="center">
  <img src="docs/mcq%20generator.png" alt="AI quiz generator" width="49%"/>
</p>
<p align="center"><sub>Pathfinder roadmap (async queue) · MockMyInterview · Quiz generator</sub></p>

---

## Motivation

LLM APIs fail in ways that are easy to miss in development: output that parses as JSON but has the wrong shape, silent fallbacks when a request is rate limited, and failures that look identical to the caller. PrepSphere implements the same generation tasks through two integration paths, then measures schema conformance with an evaluation harness. Placement preparation is the application domain; the reliability comparison is the technical question.

## Features

**Learning**
- Curated roadmaps for technical, non-technical and conventional career tracks (static content).
- **Pathfinder:** generates a roadmap for any free-text role, with ordered steps, resources, practice tasks and project ideas. Runs on the async queue.
- A guided three-phase flow (Foundation, Preparation, Apply) that links the modules together.

**Interview practice**
- **MockMyInterview:** paste a job description to get 5–7 focus topics and 10 questions with model answers.
- **AI quiz generator:** paste any text to get a 10-question multiple-choice quiz.
- **MockIt:** round-specific preparation pages for Group Discussion, Aptitude, Technical, HR and JAM (static content).
- **PrepMaster:** company-wise preparation material for 30+ companies and assessment platforms, linked from Google Drive.

**Applications**
- Resume and cover-letter builders with PDF export, each with an ATS keyword extractor that pulls 15 terms from a pasted job description.
- **HireHub:** guidance and templates for cold emails, LinkedIn messages and post-rejection follow-ups (static content).

**Progress**
- A dashboard showing completion across four modules (resume, cover letter, quiz, MockMyInterview), stored in the browser's `localStorage`.

## Architecture

Two integration paths serve the same kind of task, so their behaviour can be compared directly.

```mermaid
flowchart LR
    B[Browser]
    subgraph A["Path A: direct proxy"]
        P[Vercel serverless<br/>api/groq.js]
    end
    subgraph Bp["Path B: async queue"]
        E[Express on Render] --> Q[BullMQ queues<br/>Upstash Redis]
        Q --> W[Worker]
        W -->|Zod validation| M[(MongoDB<br/>Job, 1 h TTL)]
    end
    G[Groq API]
    B -->|POST /api/groq| P --> G
    B -->|POST, returns 202 + jobId| E
    B -.->|poll GET /api/jobs/:id| E
    W --> G
```

| | Path A: direct proxy | Path B: async queue |
|---|---|---|
| Flow | Browser → serverless function → Groq → response | Browser → Express → BullMQ → worker → Groq → Zod → MongoDB |
| Retry | None | Exponential backoff, 3–5 attempts per queue |
| Output validation | None; parsed JSON is returned as-is | Zod schema checked before a job is marked complete |
| Persistence | None | `Job` documents with a one-hour TTL |
| Used by | MockMyInterview, quiz, ATS keyword extractor | Pathfinder roadmap (live); buzzword, interview and quiz queues (implemented, not yet called by any page) |

Authentication (register and login) is served by the Express backend as plain routes, with bcrypt-hashed passwords and JWTs that expire after 7 days.

## Engineering notes

- **Queues:** four BullMQ queues with per-queue retry/backoff and worker concurrency. A schema failure throws, which triggers a retry instead of storing a malformed result.
- **Rate limiting:** Redis-backed, per client IP, per route (3–10 requests per minute depending on the endpoint). It fails open if Redis is unreachable.
- **Observability:** Bull Board is mounted at `/admin/queues` behind HTTP basic auth.
- **Frontend:** plain HTML, CSS and JavaScript with no build step, deployed as static files with one serverless function.
- **Model:** `openai/gpt-oss-120b` through the Groq API, with `reasoning_effort: "low"` and JSON mode where JSON is expected.

## Evaluation

`backend/eval/runEval.js` calls each of the four generation functions directly, using 5 fixed inputs repeated 6 times per feature (30 runs each, 120 in total), and validates every output against its Zod schema. The table is computed from the committed `backend/eval/results.json`.

| Feature | Runs | Passed | Pass rate | Mean latency |
|---|---|---|---|---|
| Roadmap | 30 | 30 | 100% | 4.8 s |
| Buzzwords | 30 | 30 | 100% | 1.0 s |
| Interview | 30 | 30 | 100% | 5.1 s |
| Quiz | 30 | 29 | 96.7% | 3.9 s |

**Finding.** The single failure was a `ZodError` (`expected array, received null`). Each function in `aiService.js` catches errors and returns a fallback value rather than re-throwing, so a provider error, a rate limit and a malformed response all reach the caller looking the same. The harness surfaced this observability gap; it is the first item under [Roadmap](#roadmap).

**Scope.**
- Schema conformance only. Semantic quality and factual accuracy are not measured.
- Generation functions are called directly, so the BullMQ retry path is not exercised.
- These results were recorded on 2026-06-27 with `llama-3.3-70b-versatile`. The code now targets `openai/gpt-oss-120b`, so the harness should be re-run before treating the numbers as current.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript, html2pdf.js |
| Proxy (Path A) | Vercel serverless function |
| Backend (Path B) | Node.js, Express 5, BullMQ, Upstash Redis |
| Data | MongoDB Atlas, Mongoose |
| Validation | Zod |
| Auth | bcryptjs, JSON Web Tokens |
| LLM | Groq API, `openai/gpt-oss-120b` |

## Project structure

```
PrepSphere/
├── backend/
│   ├── server.js            Express app, routes, CORS, Bull Board
│   ├── aiService.js         Four generation functions
│   ├── schemas.js           Zod schemas for each feature
│   ├── workers/aiWorker.js  BullMQ worker for all queues
│   ├── queues/              Queue definitions, Redis connection
│   ├── routes/              auth.js, jobs.js
│   ├── middleware/          rateLimiter.js, authMiddleware.js
│   ├── models/              User.js, Job.js
│   └── eval/                runEval.js, results.json
├── docs/                    README screenshots
└── Frontend/
    ├── api/groq.js          Serverless Groq proxy (Path A)
    ├── js/config.js         API base URL (local vs. deployed)
    ├── roadmap/ mmi/ quiz/ resume/ coverletter/ dashboard/ prepmaster/ hirehub/
    ├── MockIt/ gd/ hr/ technical/ aptitude/ Jam/
    └── index.html, login.html, register.html, vercel.json
```

## Getting started

**Prerequisites:** Node.js 20.19 or later (required by Mongoose 9), a MongoDB connection string, a Groq API key and a Redis instance (Upstash or local).

```bash
git clone https://github.com/yamini-nlp/PrepSphere.git
cd PrepSphere/backend
npm install
```

Create `backend/.env`:

```
MONGO_URI=your_mongodb_connection_string
GROQ_API_KEY=your_groq_api_key
JWT_SECRET=your_jwt_secret
REDIS_URL=rediss://default:your_password@your-host.upstash.io:6379
ADMIN_PASSWORD=your_bull_board_password
```

Use `rediss://` (TLS) for Upstash. `ADMIN_PASSWORD` is required: the server exits at startup if it is not set.

```bash
npm start
```

`npm start` runs the API on port 5000 and starts the queue workers in the same process. Then, in another terminal:

```bash
cd ../Frontend
npx vercel dev
```

`vercel dev` serves the static pages and the `/api/groq` function; set `GROQ_API_KEY` in its environment as well. To run the evaluation harness: `cd backend && npm run eval`.

## API overview

| Method | Endpoint | Purpose | Limit |
|---|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Create account, sign in | None |
| POST | `/api/roadmap` | Enqueue roadmap job, returns `202` + `jobId` | 3 / min |
| POST | `/api/generate-buzzwords` | Enqueue keyword extraction | 10 / min |
| POST | `/api/mock-interview` | Enqueue interview prep | 5 / min |
| POST | `/api/generate-quiz` | Enqueue quiz generation | 8 / min |
| GET | `/api/jobs/:jobId` | Poll job status and result | None |

## Limitations

- Only the Pathfinder roadmap is served from the validated queue in the live app. The interview, quiz and keyword features still use the unvalidated proxy.
- The generation endpoints are public and protected only by per-IP rate limits. `authMiddleware.js` exists but is not applied to any route.
- Jobs are created without a `userId`, so the ownership check in `/api/jobs/:jobId` does not take effect; anyone with a job ID can read that job.
- The serverless proxy sets `Access-Control-Allow-Origin: *`. It holds no user data, but this should be tightened if that changes.
- Google OAuth code (`passport.js`) and its dependencies are present but not wired into the server.
- Dashboard progress is per-browser (`localStorage`); there is no server-side progress record.
- Roadmap tracks, round-preparation pages, HireHub and PrepMaster are static content, and PrepMaster is not maintained dynamically.
- Plain-text input only (no PDF or document upload); English only; no automated test suite beyond the evaluation harness.

## Roadmap

- Re-throw typed errors from `aiService.js` so provider errors, rate limits and schema mismatches can be told apart.
- Move the interview, quiz and keyword features to Path B and re-run the evaluation against the current model.
- Apply authentication to generation routes and attach `userId` to jobs.
- Extend evaluation to semantic quality, and exercise the retry path.
- Add PDF resume parsing and server-side progress tracking.

## Author

Built by **Yamini G** · [GitHub @yamini-nlp](https://github.com/yamini-nlp)

## License

Released under the [MIT License](LICENSE).
