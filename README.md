# ITAI-4376_Capstone_generative-ai-classroom-support

# Short Summary
A generative AI–powered classroom support system designed to personalize learning for students on the autism spectrum. The system uses individualized student profiles, parent input, adaptive learning materials, AI-guided assistance, sensory accommodations, and teacher alerts to support a more accessible classroom.

# Synopsis
# Generative AI–Powered Personalized Learning and Classroom Support System

This project is a planned capstone application designed to explore how generative AI can support personalized learning for students on the autism spectrum and assist educators in managing diverse classroom needs.

The system will create individualized student profiles using information provided by parents, caregivers, and educators. These profiles may include learning preferences, communication methods, sensory sensitivities, potential triggers, preferred activities, and strategies that may help the student remain engaged and comfortable during learning activities.

The application will use these profiles to help adapt educational content to individual students. Depending on a student's documented preferences, the system may modify instructional language, visual presentation, colors, interaction methods, or incorporate music and other learning approaches.

The application will also provide students with AI-assisted help when they encounter difficulty. Instead of immediately providing an answer, the system can provide guided hints intended to encourage problem-solving and independent learning. Scheduled breaks and other predefined accommodations can also be incorporated into the student's learning experience.

A teacher-facing interface will allow educators to receive notifications when predefined indicators suggest that a student may need assistance, such as extended inactivity or an unanswered request for help. An optional external LED notification device may also be explored as a way to provide teachers with a quick visual indication that a student requires attention.

The goal of this project is not to replace teachers, parents, aides, or other professionals. Instead, the system is intended to serve as an assistive technology that helps educators personalize instruction and identify when additional human support may be needed.

This project will investigate the responsible use of generative AI in education, with an emphasis on personalization, accessibility, human oversight, privacy, and student-centered design.

---

# NeuroLearn AI – Generative AI-Powered Personalized Learning and Classroom Support System

**Authors:** Annette Bazan and Natalia
**Course:** ITAI-4376 Capstone

## About the App
NeuroLearn AI is an AI-powered app designed to support teachers and improve the learning experience of students on the autism spectrum. Personalized learning profiles are built from parent intake forms (learning preferences, communication methods, sensory sensitivities, triggers, and calming strategies), and the AI Learning Buddy gives guided hints instead of direct answers. A **human-in-the-loop** workflow keeps teachers in control: student work and AI-assisted outputs go to a teacher approval queue, and teachers are alerted when a student requests help or a break.

> All student data in this demo is fictional (5 seeded demo students).

## Live App
https://neurolearnai.abacusai.app

## Tech Stack
Next.js (App Router) · TypeScript · Tailwind CSS · Prisma + PostgreSQL · NextAuth · Abacus.AI LLM API

## Run Locally
1. Copy `.env.example` to `.env` and fill in your values (`DATABASE_URL`, `NEXTAUTH_SECRET`, `ABACUSAI_API_KEY`).
2. Install and start:
   ```bash
   npm install
   npm run dev
   ```
3. (First run) Set up the database and demo data:
   ```bash
   npx prisma db push
   npx prisma db seed
   ```
4. Open http://localhost:3000

## Portal Logins (demo accounts)
| Portal  | Name / Email           | Password / PIN |
|---------|------------------------|----------------|
| Teacher | teacher@neurolearn.com | teacher123     |
| Student | Maya                   | 1234           |
| Student | Amara                  | 2345           |
| Student | Liam                   | 3456           |
| Student | Zoe                    | 4567           |
| Student | Alex                   | 5678           |

## Project Structure
- `app/` – pages and API routes (teacher portal, student portal, parent intake, AI hint streaming)
- `components/` – UI components
- `lib/` – shared utilities (auth, database client)
- `prisma/` – database schema
- `scripts/` – database seed scripts
- `docs/` – project planning documents


---

# Update — December 1, 2026

## Build decision (Dec 1, 2026)

The **standalone build** (`standalone/index.html` — a single self-contained file) is now the
primary build for this project, superseding the hosted demo as the version under test.

Why: in the hosted build, generated hints could reach students **without teacher approval**,
which breaks the project's central safety rule — the teacher approves everything a student
sees. The standalone build's approval gate works: hints, activities, lesson plans, profile
changes, and avatar/name changes all wait in the teacher's approval queue, and feedback
wording (praise and encouragement) is pre-approved by the teacher in a wording bank before
any student sees it.

Known limits of the standalone build, stated plainly: lesson adaptations are generated
on-device from student-profile rules rather than by a live model call; separate copies do
not sync with each other; state clears when the tab closes.

## What was added in this update

- `standalone/index.html` — the primary build (teacher view with approval queue, parent /
  teacher intake with questionnaire-or-essay paths, student stations, lesson planner with
  teacher-selectable subjects, feedback wording bank with per-student sensory guard, and a
  check-in alert after 3 wrong tries on a step).
- `documents/` — the Milestone 4 resubmission and the Milestone 5 Integration and Test
  Review (PDF + Word).
- `test-logs/` — the team's own scenario test logs from December 1, 2026 (the acceptance
  baseline for Milestones 4–5; 11 recorded runs, all run and timed by the team).

## Raspberry Pi status

The team's Raspberry Pi is the planned second compute layer. Pi verification (test plan
PI01–PI07) is **blocked, not completed**: the device is with a teammate who could not be
reached on Dec 1, 2026. No Pi results are claimed anywhere in the documents. A signed
safety review is required before any hardware is operated, and none exists yet.

## Thresholds

The 90-second inactivity warning, 180-second inactivity alert, and 3-wrong-tries check-in
threshold are **proposed** — they have not yet been confirmed by an educator.

---

# Setup and operation — the standalone proof of concept

The proof of concept evaluated for Milestone 6 is `standalone/index.html`. It is
reproducible from this repository alone:

1. Clone or download this repository.
2. Open `standalone/index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).
   No installation, no server, no database, no accounts, and no internet connection are
   required. Everything runs on-device in the browser.

## The three views

- **Parent view** — the intake. Choose the questionnaire or "Write an essay instead."
  Either path lands in the teacher's pending queue; nothing becomes a student profile
  until a teacher approves it. The teacher can read the parent's original words on the
  approval screen.
- **Teacher view** — the control surface:
  - *Intake / Add a student* — review pending intakes, edit the carried-over fields, then
    "Approve & create profile" to make a student active.
  - *Approval queue* — hints, activities, lesson plans, profile changes, and avatar/name
    changes wait here. Edit any item before approving; the edited text is what the
    student receives, marked "Edited by your teacher." Reject sends nothing.
  - *Lesson planner* — pick a student and a subject (7 elementary subjects, 3 steps
    each), preview the draft, edit any step, approve to switch that student's station.
  - *Feedback wording bank* — the praise and encouragement wording students see is
    edited and pre-approved here. A per-student sensory rule keeps loud-celebration
    imagery away from sound-sensitive students.
  - *Teacher monitor* — help requests and inactivity alerts (90-second warning,
    180-second alert, both proposed thresholds), plus the check-in alert after 3 wrong
    tries on a step. Each alert resolves independently.
  - *Test log* — record scenario runs in the app and download the log.
- **Student view** — pick a station (profile). Work the steps, answer in six modes
  (tap/point, draw, say/type, AAC, show with objects, lesson options), request help,
  take a break (breaks auto-pause the inactivity timer). Right answers get praise from
  the teacher-approved bank; wrong answers get gentle encouragement; answers that
  cannot be auto-judged (drawings, objects, AAC words) get a neutral acknowledgement
  and never count toward the check-in alert.

## One complete path (the demonstrated route)

Parent intake (either path) → teacher reviews and approves → active student profile →
student works a lesson at their station → help request and inactivity alerts reach the
teacher monitor → teacher drafts/edits/approves a hint → the approved hint, and only
that hint, reaches the student.

## State and limits

State is held in memory for the session: closing the tab clears it, and separate copies
of the file do not sync with each other. Adaptations are generated on-device from
student-profile rules, not by a live model call. All student data is fictional.

## Reproducing the December 1, 2026 test session

The team's own scenario runs (SC1–SC8 plus the feedback/check-in acceptance run) are in
`test-logs/`. Each log records the scenario, the result, and the elapsed time measured
by the team. The full results, including the criteria not met at full blueprint trial
counts, are in the Milestone 5 and Milestone 6 documents under `documents/`.
