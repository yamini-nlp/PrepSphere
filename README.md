# 🎯 PrepSphere

**Full-stack AI placement preparation platform** — role-aligned learning roadmaps, AI interview prep, and outreach guidance — built as a controlled comparison of two LLM-integration reliability strategies: a direct synchronous proxy versus a schema-validated async job queue.

**Live Demo:** https://prepsphere000146.vercel.app

**Repository:** https://github.com/yamini-nlp/PrepSphere

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Llama%203.3%2070B%20%7C%20Groq-orange?style=flat-square)
![Queue](https://img.shields.io/badge/Queue-BullMQ%20%7C%20Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Database](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Validation](https://img.shields.io/badge/Validation-Zod-3068B7?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey?style=flat-square)

---

## 💡 Motivation

LLM APIs fail in ways that are easy to miss in development and expensive to discover in production: malformed output that passes JSON parsing, silent fallbacks on rate limits, and schema drift between model versions. Most application code collapses all of these into a single undifferentiated error. This project was built specifically to study that problem — implementing two integration strategies for the same generation tasks, measuring schema conformance across 120 evaluation runs, and identifying a latent observability gap where a real failure was entirely invisible to the caller. The platform — placement preparation — is the deployment context; the reliability comparison is the research question.

---

## 🧭 Overview

PrepSphere is a placement-preparation platform covering three stages of job-seeking — learning, interview practice, and application outreach — built as a Vanilla JS frontend on Vercel with a separate Node.js/Express backend on Render.

The project implements **two parallel integration strategies** for the same underlying problem (an LLM API call that can fail, return malformed output, or run long), rather than a single pipeline:

1. A **direct, synchronous proxy** to the Groq API (`Frontend/api/groq.js`) — used by MockMyInterview, the AI MCQ Generator, resume generation, cover letter generation, and the resume/cover-letter buzzword extractor.
2. An **asynchronous job-queue backend** (Express + BullMQ + MongoDB on Render), built with retry logic and Zod output validation. Of its four generation queues, one — the custom-role roadmap generator ("Pathfinder") — is live and called directly from the frontend; the other three (buzzwords, mock interview, quiz) are implemented and independently verified working, but not yet wired to any page. Auth (register/login) also runs through this backend, as plain Express routes with no queue involved.

This split is documented rather than hidden: the [Architecture](#️-architecture-two-reliability-strategies) and [Limitations](#️-limitations) sections describe exactly which path serves which feature today.

---

## 🎯 Problem Statement

Placement preparation is typically fragmented across separate tools — a learning-roadmap site, a resume editor, an interview question bank, an outreach template generator — each requiring its own context and login. PrepSphere consolidates the learning, practice, and outreach stages into one application, using LLM generation tailored to a specific target role or job description rather than static, generic content.

---

## 🧩 What It Does

PrepSphere covers three stages of job-seeking in one application:

**Learning & Orientation**
The Roadmap module offers curated, static learning content for three fixed tracks — tech, non-tech, and conventional — plus **Pathfinder** (`/roadmap/pathfinder.html`), a free-text generator for any other target role. Pathfinder is the one AI feature currently running on Path B end-to-end: it `POST`s to `/api/roadmap`, receives a `jobId`, and polls `/api/jobs/:jobId` until the BullMQ worker returns a Zod-validated roadmap of ordered steps, topics, curated resources, and project ideas. Resume and cover letter generation follow the Path A pattern instead — role or JD in, structured content out via the Groq proxy — and each of those two pages also includes a buzzword/ATS-keyword extractor (same proxy) that pulls 15 key terms out of a pasted job description.

**Interview Practice**
MockIt is a preparation hub whose guided flow leads into round-specific pages for Group Discussion, Aptitude, Technical, HR, and JAM rounds — each with curated content, strategies, and examples. Two AI-powered modules sit alongside it: MockMyInterview (`/mmi/`) takes a job description and generates 5–7 core preparation topics plus 10 interview questions with expert answers; the AI MCQ Generator (`/quiz/`) takes any text and produces a 10-question multiple-choice quiz with indexed answers. Both call `llama-3.3-70b-versatile` via the Vercel serverless proxy (Path A). PrepMaster (`/prepmaster/`) provides targeted preparation notes for a curated set of companies — this is static reference content, not a dynamically generated dataset.

**Outreach Guidance**
HireHub (`/hirehub/`) covers the application execution stage. It explains cold emailing, LinkedIn direct messaging, and post-rejection follow-up strategies, with sample templates and pro tips for each. This is curated static guidance, not AI generation.

**Progress Tracking**
A Dashboard page (`/dashboard/`) shows a completion ring across four modules (resume, cover letter, quiz, MMI), driven entirely by `localStorage` flags set as each page is completed. This is a per-browser convenience indicator, not a server-persisted or cross-device progress record.

---

## 🏗️ Architecture: Two Reliability Strategies

The core design choice is implementing both strategies — not picking one — so their behaviour under the same failure conditions can be directly compared.

### Path A — Direct Proxy (live path for most AI generation today)

```
Browser → fetch('/api/groq') → Vercel serverless function → Groq API → JSON returned synchronously
```

No persistence. No retry. No schema validation. If the model returns syntactically valid JSON with a mismatched shape, it reaches the frontend unchanged. This path currently serves MockMyInterview, the AI MCQ Generator, resume generation, cover letter generation, and the buzzword extractor.

### Path B — Async Job Queue (implemented; live for auth and one of four generation queues)

```
Browser → POST /api/{feature} → Express (Render) → BullMQ queue → aiWorker.js → Zod validation → MongoDB Job document
                                                                         ↑
                                                               retry/backoff on validation failure
```

A `POST` returns `202 Accepted` with a `jobId`. `workers/aiWorker.js` consumes all four queues, validates output against a Zod schema before marking a job complete, and triggers BullMQ's retry policy on failure rather than persisting a malformed result. `GET /api/jobs/:jobId` exposes job status for polling. The queue infrastructure has been independently exercised and works correctly for all four queues, but only two routes are currently called from the frontend: `/api/auth/*` (login/register — no queue) and `/api/roadmap` + `/api/jobs/:jobId` (the Pathfinder custom-role generator). `/api/generate-buzzwords`, `/api/mock-interview`, and `/api/generate-quiz` are implemented and covered by the evaluation harness, but no frontend page currently calls them.

**Why both exist:** Path A is simpler and lower-latency; Path B adds retry, persistence, and runtime schema enforcement. The comparison is the point, and Pathfinder's roadmap generator is the first feature to have completed the migration described in [Future Work](#-future-work).

---

## 🧠 LLM Output Validation

The four generation functions in `backend/aiService.js` — `generateRoadmap`, `generateQuiz`, `generateMockInterview`, `extractBuzzwords` — call Groq with `response_format: { type: "json_object" }` where applicable (all except `extractBuzzwords`, which requests a comma-separated string, not JSON). This guarantees syntactically valid JSON but not field-level correctness.

Path B validates every response against a Zod schema before persistence. Four schemas are defined in `backend/schemas.js`:

```js
const QuizSchema = z.array(
  z.object({
    question: z.string(),
    options: z.array(z.string()).length(4),
    answer: z.number().int().min(0).max(3),
  })
);
```

A failed validation throws, which triggers BullMQ's retry policy rather than persisting a malformed result. Path A has no schema validation — the parsed response is returned to the page as-is.

---

## 📊 Evaluation & Findings

`backend/eval/runEval.js` runs each of the four generation functions against 5 fixed sample inputs, 6 times each — 30 runs per feature, 120 total — and validates every result against its Zod schema. Results are logged to `backend/eval/results.json`. The numbers below were reproduced directly from the committed `results.json`.

| Feature | Runs | Passed | Pass Rate |
|---|---|---|---|
| 🗺️ Roadmap | 30 | 30 | 100.0% |
| 🏷️ Buzzwords | 30 | 30 | 100.0% |
| 🎤 Interview | 30 | 30 | 100.0% |
| 📝 Quiz | 30 | 29 | 96.7% |

**🔍 Finding:** The single quiz failure raised `ZodError: expected array, received null` — meaning `generateQuiz()` returned its generic fallback (`null`) rather than propagating the underlying error. This exposed a structural problem: all four functions in `aiService.js` wrap their Groq calls in a `try/catch` that logs to console and returns a typed fallback rather than re-throwing. As a result, a transient API error, a rate limit, and a schema mismatch are indistinguishable to the caller — they all surface as the same fallback. This was not assumed; it was discovered through the evaluation harness. It is documented as a known observability gap and is the first item in [Future Work](#-future-work).

**Scope:** schema conformance only, measured by calling the generation functions directly. Semantic quality, relevance, and factual correctness of generated content are not measured, and these runs do not exercise the BullMQ retry path itself (a first-attempt pass counts as a pass regardless of what a retry would have done).

---

## ⚙️ Key Design Decisions

| Component | Choice | Rationale |
|---|---|---|
| 🤖 LLM | `llama-3.3-70b-versatile` via Groq | Low-latency inference compatible with synchronous Path A requests |
| 📬 Queue | BullMQ + Upstash Redis | Retry/backoff without managing dedicated queue infrastructure |
| 🗄️ Database | MongoDB Atlas + Mongoose | Schema flexibility across heterogeneous generation outputs; backs Path B `Job` collection with 1-hour TTL |
| ✅ Validation | Zod (Path B only) | Runtime enforcement of expected output shape before persistence |
| 🔐 Auth | JWT, stateless | No server-side session store required |
| 🌐 Frontend | Vanilla JS, no build step | Zero pipeline; direct static deployment to Vercel |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| AI proxy (Path A) | Vercel serverless function (`api/groq.js`) |
| Backend (Path B) | Node.js, Express — deployed on Render |
| LLM | Groq API, `llama-3.3-70b-versatile` |
| Schema validation | Zod |
| Queue | BullMQ, Upstash Redis |
| Database | MongoDB Atlas, Mongoose |
| Auth | JWT (jsonwebtoken) |

`backend/package.json` also lists `passport`, `passport-google-oauth20`, `express-session`, and `@google/generative-ai` as dependencies. A Google OAuth strategy exists at `backend/passport.js`, but `server.js` never calls `passport.initialize()`, never mounts a session, and has no `/api/auth/google` route — so this is unused, not a working sign-in option. `express-session` and `@google/generative-ai` are not imported anywhere in the codebase.

---

## 📁 Repository Structure

```
PrepSphere/
├── backend/
│   ├── server.js               # Express app: route mounting, CORS, error handling
│   ├── aiService.js            # 4 generation functions: roadmap, quiz, interview, buzzwords
│   ├── schemas.js              # Zod schemas: RoadmapSchema, QuizSchema, InterviewSchema, BuzzwordsSchema
│   ├── passport.js             # Google OAuth2 strategy — defined but not wired into server.js
│   ├── workers/
│   │   └── aiWorker.js         # BullMQ worker — consumes all four queues
│   ├── queues/
│   │   ├── index.js            # Queue definitions (attempts/backoff per queue)
│   │   └── redisConnection.js
│   ├── routes/
│   │   ├── auth.js             # POST /api/auth/register, /login
│   │   └── jobs.js             # GET /api/jobs/:jobId
│   ├── middleware/
│   │   ├── authMiddleware.js   # JWT verification — defined but not applied to any route
│   │   └── rateLimiter.js      # Redis-backed, per-route limits
│   ├── models/
│   │   ├── User.js
│   │   └── Job.js              # TTL index, 1-hour expiry
│   └── eval/
│       ├── runEval.js          # 120-run schema-conformance harness
│       └── results.json        # Latest run output
├── Frontend/
│   ├── api/
│   │   ├── groq.js             # Direct Groq proxy (Path A)
│   │   └── schemas.js          # Zod schemas (reference copy; not imported by groq.js)
│   ├── js/config.js            # API_BASE_URL (env-aware)
│   ├── index.html              # Landing page
│   ├── exp/, Phase1/, phase1_transition/, phase2/, phase2_transition/, phase3/, tq/
│   │                            # Static, linked "journey" pages that frame the guided
│   │                            # multi-step flow between modules — no API calls
│   ├── roadmap/                # tech.html, nontech.html, conventional.html (static), pathfinder.html (AI, Path B)
│   ├── mmi/                    # AI: job-description → topics + 10 Q&A (Path A)
│   ├── intervyu/                # Static interview-round intro page
│   ├── quiz/                   # AI: text → 10-question MCQ (Path A)
│   ├── mcqs/                   # Static MCQ-round intro page (precedes quiz/)
│   ├── MockIt/                 # Hub → round-specific prep pages
│   ├── gd/ hr/ technical/ aptitude/ Jam/   # Static round prep content
│   ├── hirehub/                # Static outreach guidance: coldmail, dm, afterrej
│   ├── prepmaster/             # Static company prep notes
│   ├── resume/ coverletter/    # AI generation + buzzword extractor (Path A)
│   ├── dashboard/               # localStorage-based completion tracker (client-only)
│   ├── css/, shared/            # Shared stylesheets
│   ├── login.html register.html
│   └── vercel.json
├── LICENSE
└── README.md
```

---

## 🚀 Local Setup

**Prerequisites:** Node.js 18+, MongoDB Atlas URI, Groq API key, Upstash Redis instance.

```bash
git clone https://github.com/yamini-nlp/PrepSphere.git
cd PrepSphere/backend && npm install
```

`backend/.env`:

```
MONGO_URI=your_mongodb_connection_string
GROQ_API_KEY=your_groq_api_key
JWT_SECRET=your_jwt_secret
REDIS_URL=rediss://default:your_password@your-host.upstash.io:6379
ADMIN_PASSWORD=your_bull_board_password
```

> ⚠️ Use `rediss://` (TLS), not `redis://` — Upstash rejects plain connections.

```bash
# Terminal 1 — API server
node server.js

# Terminal 2 — Queue worker
node workers/aiWorker.js
```

API: `http://localhost:5000` · Bull Board: `http://localhost:5000/admin/queues`

```bash
# Frontend
cd ../Frontend && python -m http.server 5000

# Run evaluation harness
cd backend && node eval/runEval.js
# Writes eval/results.json and prints pass-rate summary
```

---

## 🔒 Security

- `.env` excluded from version control via `backend/.gitignore`.
- The Express backend (Path B) restricts CORS to an explicit allow-list (`localhost`, `*.vercel.app`, `*.github.io`) — no wildcard. The Vercel serverless Groq proxy (Path A) sets `Access-Control-Allow-Origin: *`, since it holds no session state and only forwards a prompt payload to Groq — this is a deliberate difference between the two paths, not an oversight, but it is a wildcard and should be tightened if the proxy is ever extended to carry user-identifying data.
- Groq API key never reaches the browser: Path A's key lives in Vercel's serverless environment; Path B's lives in Render's — neither is shipped in frontend JavaScript.
- `authMiddleware.js` (JWT verification) is not currently applied to any route. The four generation endpoints (`/api/roadmap`, `/api/generate-buzzwords`, `/api/mock-interview`, `/api/generate-quiz`) are reachable by anyone within the Redis-backed per-IP rate limit; the only access control in front of them today is that rate limit.
- `/api/jobs/:jobId` performs an optional JWT check and compares the token's user ID against the job's `userId` field — but `server.js` creates every job without a `userId`, so this ownership check currently has no effect: anyone who knows a `jobId` can read that job's result.

---

## ⚠️ Limitations

- **Path B serves live generation only for one of four queues.** The Pathfinder custom-role roadmap generator runs end-to-end on the retry-backed, schema-validated queue. The buzzword, mock-interview, and quiz queues are implemented and independently verified, but no frontend page currently calls them — those three features still run on the unvalidated Path A proxy.
- **Error-swallowing in `aiService.js`.** All four generation functions return a typed fallback on failure rather than re-throwing. Provider errors, rate limits, and schema mismatches are indistinguishable to the caller. Identified through the evaluation harness.
- **Schema conformance only.** The evaluation harness does not measure semantic quality, relevance, or factual correctness of generated content.
- **HireHub and round prep pages are static.** Cold email, DM, after-rejection templates and the GD/HR/Technical/Aptitude/JAM pages are curated static content — not AI-generated.
- **PrepMaster company list is static.** Reference content for a curated set of companies; not dynamically maintained.
- **Plain-text input only.** No PDF parsing or document upload for resume or job description fields.
- **Progress tracking is local-only.** The dashboard's completion indicator is stored in `localStorage`; it does not sync across devices or survive a cleared browser, and there is no server-side record of a user's preparation progress.
- **Unused Google OAuth code.** `passport.js` and its dependencies are present in the repo but not wired into the running server (see Tech Stack).
- **English only.**

---

## 🔭 Future Work

- Re-throw structured error objects from `aiService.js` so evaluation runs can distinguish provider errors, rate limits, and schema mismatches.
- Extend the Path A → Path B migration to the remaining three generation features (buzzwords, mock interview, quiz); roadmap generation has already completed this migration via Pathfinder.
- Set a `userId` on job creation (or remove the dead ownership check) so `/api/jobs/:jobId` access control does what its code implies.
- Apply `authMiddleware.js` to the generation routes, or explicitly document them as intentionally public and rate-limited.
- Either wire up the Google OAuth strategy in `passport.js` or remove it and its unused dependencies.
- Extend evaluation beyond schema conformance to semantic quality assessment.
- Add PDF resume parsing with structured extraction.
- Replace `localStorage`-based dashboard tracking with server-side, cross-device progress persistence.

---

<div align="center">

*Built by [Yamini G](https://github.com/yamini-nlp)*

</div>
