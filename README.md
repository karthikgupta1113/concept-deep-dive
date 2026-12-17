[README.md]
(https://github.com/user-attachments/files/36503433/README.md)
# Concept Deep-Dive: AI Learning Agent for Trees & Binary Search Trees

![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow)
![Supabase](https://img.shields.io/badge/Backend-Supabase-3ecf8e)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285f4)
![Hosted on Vercel](https://img.shields.io/badge/Hosted%20on-Vercel-black)

**Live website:** [concept-deep-dive.vercel.app](https://concept-deep-dive.vercel.app)

Concept Deep-Dive is an AI tutor for Trees and Binary Search Trees (BSTs). It shows **one step at a time**, builds a personal learning path from the student's level, and adapts **what** it teaches (from quiz results) and **how** it teaches (from the student's behaviour and quick check-ins). Rules make the decisions, so they can be explained. Google Gemini only writes the words. The app never labels or diagnoses students.

Trees and BSTs are the first topic on the platform. More topics are planned (see [More Topics Coming](#more-topics-coming)).

Built as a Tinkering Lab project (brief: *AI-Agent for Education*) at Vignan's Institute of Information Technology, Visakhapatnam.

## Key Features

- **One step at a time:** every step, reflection and wrap-up is its own page. Future steps stay hidden. Students see only a Preparation percentage and stamps.
- **Personal learning path:** choose Beginner, Intermediate or Revision, then take a 3-question placement check. The check wins over the chosen level.
- **Adaptive path:** after each quiz or assignment, the app skips easy items, adds helper items, or lets the student retry (with a safe limit so nobody gets stuck).
- **Structured assignments:** six assignments in seven stages (brief, attempt, hints, self-assessment, feedback, reflection, revision) with rubrics and a three-level hint ladder.
- **Mindset Engine:** a rule-based engine detects eight temporary learner states from check-ins, time, retries and hints, and sets the tutor's tone, step size and pacing.
- **Socratic AI tutor:** guides with questions instead of giving answers, and follows the current support style.
- **Explainable and humane:** every suggestion has a "Why am I seeing this?" link. Students never see emotional labels.
- **Journey page:** progress, confidence versus results, and a timeline of how the app adapted.
- **Demo mode:** a clearly labelled simulation with eight sample learners.
- **Accounts and cloud saving:** email login, per-user data, local-first saving with background sync.
- **Learning content:** original theory with custom diagrams, three narrated animations, curated lectures, books and research papers.

## How It Works

1. Sign in, give an optional check-in (mood, confidence, goal).
2. Choose a level and answer 3 placement questions.
3. The path engine builds a path (Beginner 36 items, Intermediate about 21, Revision about 7 by default).
4. Work through one step per page, with a one-tap reflection after each.
5. Quizzes and assignments are graded against rubrics (Solid, Partial, Needs Review) and the path adapts.
6. The Mindset Engine picks a support style and the tutor follows it.
7. Progress is saved to the cloud and explained on the Journey page.

## The Eight Learner States

| State | Example support |
|---|---|
| Low confidence | Gentle tone, small steps, early hints |
| Overconfident | Predict-first prompts, confidence-versus-result comparison |
| Frustrated | A break or a short animation |
| Disengaged | Harder question, link to the student's goal |
| Perfectionist | "Good enough" nudge |
| Low energy | Short break, an easy win |
| Returning | Warm-up questions from earlier topics |
| In flow | Stays out of the way, optional challenges |

## Technology Stack

- **Front end:** HTML5, CSS3, vanilla JavaScript with hash-based page routing
- **Backend:** Supabase (email login, Postgres database, row-level security)
- **AI:** Google Gemini (Flash-Lite), called through a Supabase Edge Function that keeps the API key on the server
- **Rules:** path engine and Mindset Engine written in JavaScript
- **Animations:** Manim with narration
- **Hosting:** Vercel (auto-deploys from GitHub)
- **Local server:** a small Node.js server that also streams the videos

## Project Structure

```
concept-deep-dive/
├── index.html              # App shell
├── privacy.html            # Privacy policy
├── server.js               # Local server (supports video streaming)
├── css/                    # Styles
├── js/
│   ├── router.js           # Page routing and route guards
│   ├── routes.js           # All page templates
│   ├── pathEngine.js       # Builds and adapts the learning path
│   ├── pathStore.js        # Progress storage
│   ├── mindsetEngine.js    # Rule-based learner-state engine
│   ├── signals.js          # Check-ins and behaviour signals
│   ├── ai.js               # One AI layer (calls the Edge Function)
│   ├── tutor-chat.js       # Socratic tutor and grading prompts
│   ├── cloudStore.js       # Cloud sync with Supabase
│   ├── auth.js             # Sign up, login, password reset
│   ├── journey.js          # Journey report page
│   ├── demo.js             # Demo mode
│   └── ...                 # onboarding, roadmap, synthesis, state, etc.
├── data/catalog.js         # All learning items and assignments
├── assets/                 # Diagrams and videos
├── supabase/
│   ├── schema.sql          # Database tables and security rules
│   └── functions/gemini-proxy/index.ts   # Edge Function
├── docs/                   # Notes and screenshots
├── test_*.js               # Automated test suites
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (any recent version)
- Git

### Installation

```bash
git clone https://github.com/karthikgupta1113/concept-deep-dive.git
cd concept-deep-dive
node server.js
```

Open `http://localhost:3000` in your browser. `js/config.js` contains only public Supabase values, so the app works straight away and uses the project's hosted backend.

### Use your own backend (optional)

1. Create a project at [supabase.com](https://supabase.com).
2. Run `supabase/schema.sql` in the SQL Editor.
3. Deploy `supabase/functions/gemini-proxy/index.ts` as an Edge Function named `gemini-proxy`.
4. Add a secret named `GEMINI_API_KEY` with your own Gemini key.
5. Put your Supabase URL and publishable key in `js/config.js`.

Never put a Gemini key in `js/config.js` or in any file in the repo.

## Deployment

The site is deployed on Vercel from this repository. Every push to `main` redeploys it in about a minute. For email links to work, add the live address under **Authentication, URL Configuration** in Supabase.

## Testing

```bash
node test_mindset.js
node test_prompt6_adaptive.js
node test_prompt7_journey.js
node test_prompt8_demo.js
node test_ai_refactor.js
```

## Privacy and Ethics

- Consent checkbox at sign-up and a privacy page.
- Only learning signals and optional check-ins are stored. No free-text mood journal.
- Each learner can read and change only their own rows (row-level security).
- A **Delete my learning data** button removes signals, check-ins and chat messages.
- The Gemini key stays on the server. Students are never shown emotional or diagnostic labels.

## Screenshots

| Login | Learning step |
|---|---|
| ![Login](docs/screenshots/login.png) | ![Step page](docs/screenshots/step.png) |

| Journey page | Demo mode |
|---|---|
| ![Journey](docs/screenshots/journey.png) | ![Demo mode](docs/screenshots/demo.png) |

## More Topics Coming

Concept Deep-Dive is designed to grow into a full platform for data structures and algorithms. Trees and BSTs are the first complete topic. The same approach (personal path, structured assignments, mindset-aware tutor) will be reused for new topics.

**Planned topics (not built yet):**

- Graphs and graph traversals
- Heaps and priority queues
- Hashing
- Sorting and searching algorithms
- Dynamic programming

**How a new topic is added:**

1. Add its theory, videos, lectures, books and quizzes to `data/catalog.js`.
2. Add three placement questions, one for each topic group.
3. Write its structured assignments with rubrics and hints.
4. Add the topic to the path engine's topic order.

The path engine, Mindset Engine, tutor, cloud saving and Journey page are shared, so they do not need to change.

## Limitations and Future Improvements

- [ ] Add more topics (see the list above)
- [ ] Teacher dashboard
- [ ] Tune the Mindset Engine thresholds with real learner data and run a pilot study
- [ ] Custom email sender for large groups
- [ ] Stronger database design and backups
- [ ] Accessibility checks and mobile polish

The thresholds are reasonable starting values and have not been validated with a large group of students.

## Team

Built by [team names] for the Tinkering Lab. Lead and integration: Karthik Gupta.

## License

MIT License. See the `LICENSE` file.

