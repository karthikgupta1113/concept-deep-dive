[README.md](https://github.com/user-attachments/files/36503797/README.2.md)


# Concept Deep-Dive: AI Learning Agent for Trees & Binary Search Trees

![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow)
![Supabase](https://img.shields.io/badge/Backend-Supabase-3ecf8e)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285f4)
![Hosted on Vercel](https://img.shields.io/badge/Hosted%20on-Vercel-black)

**Live website:** [concept-deep-dive.vercel.app](https://concept-deep-dive.vercel.app)

Currently, only one demo user account has been created for testing purposes. The Supabase database and user-specific data storage are not yet configured. Database integration and support for multiple users are planned for future updates.
to sign-in use
GMAIL    : k94811132@gmail.com
PASSWORD : karthik123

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
- **Demo login:** one demo user account has been created for testing. Multi-user support and cloud data storage are not ready yet.
- **Learning content:** original theory with custom diagrams, three narrated animations, curated lectures, books and research papers.

## How It Works

1. Sign in, give an optional check-in (mood, confidence, goal).
2. Choose a level and answer 3 placement questions.
3. The path engine builds a path (Beginner 36 items, Intermediate about 21, Revision about 7 by default).
4. Work through one step per page, with a one-tap reflection after each.
5. Quizzes and assignments are graded against rubrics (Solid, Partial, Needs Review) and the path adapts.
6. The Mindset Engine picks a support style and the tutor follows it.
7. The Journey page explains the learner’s progress. Supabase database-backed cloud saving is planned for a future update.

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
- **Backend (planned):** Supabase database tables, per-user data storage and row-level security are not configured yet. The repository includes a schema file for future setup.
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

Open `http://localhost:3000` in your browser. The project currently has one demo user account. The Supabase database and cloud data storage are not configured yet, so database-backed multi-user functionality is not available.

#### Demo account

A single demo account is available for testing.

- **Email:** `k94811132@gmail.com`
- **Password:** Shared separately for security. Do not publish passwords or other login secrets in this repository.

## Supabase database (planned setup)

The Supabase database has not been created/configured for this project yet. Database integration is planned for a future update. When setting it up:

1. Create or select a project at [supabase.com](https://supabase.com).
2. Run `supabase/schema.sql` in the SQL Editor to create the required tables and security rules.
3. Configure the Supabase URL and publishable key in `js/config.js`.
4. Deploy `supabase/functions/gemini-proxy/index.ts` as an Edge Function named `gemini-proxy` if you are enabling the Gemini server-side integration.
5. Add a secret named `GEMINI_API_KEY` if that Edge Function is used.

Never put a Gemini key in `js/config.js` or in any file in the repo.

## Deployment

The site is deployed on Vercel from this repository. Every push to `main` triggers a deployment. Supabase database-backed features and cloud saving will require the database setup described above.

## Testing

```bash
node test_mindset.js
node test_prompt6_adaptive.js
node test_prompt7_journey.js
node test_prompt8_demo.js
node test_ai_refactor.js
```

## Privacy and Ethics

- A privacy page is included in the project.
- One demo user account has been created for testing.
- The Supabase database and row-level security policies are not configured yet, so do not treat cloud storage or per-user database isolation as available.
- Database-backed privacy controls and multi-user data management are planned for a future update.
- Students are never shown emotional or diagnostic labels.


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

- [ ] Create/configure the Supabase database and run `supabase/schema.sql`
- [ ] Implement and test database-backed cloud saving and multi-user support
- [ ] Add more topics (see the list above)
- [ ] Teacher dashboard
- [ ] Tune the Mindset Engine thresholds with real learner data and run a pilot study
- [ ] Custom email sender for large groups
- [ ] Stronger database design and backups
- [ ] Accessibility checks and mobile polish

The thresholds are reasonable starting values and have not been validated with a large group of students.

## Team

Built by team of 5 members:
- [ ] K.Divya
- [ ] K.Jahnavi
- [ ] Karthik Gupta
- [ ] N.Hemanth
- [ ] K.Sireesha Reddy
for the Tinkering Lab.

Lead and integration: Karthik Gupta.

## License

MIT License. See the `LICENSE` file.
