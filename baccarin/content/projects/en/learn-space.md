---
title: "LearnSpace"
category: "AI EdTech "
date: "2022 - 2024 (Capstone) · Updated in 2026"
image: "/Portfolio/images/projects/learnspacelogo.png"
tech:
  [
    "Next.js",
    "Express",
    "MySQL",
    "OpenAI",
    "ElevenLabs",
    "OAuth",
    "JWT",
    "Sequelize",
    "RBAC",
    "Tailwind CSS",
    "Shadcn UI",
    "Framer Motion",
    "TypeScript",
    "Tauri v2",
    "Rust",
    "SQLite (FTS5)",
    "React",
    "Vite",
    "Excalidraw",
    "KaTeX",
  ]
description: "Educational platform using generative AI for personalized learning — a 2024 capstone rebuilt in 2026 as a Tauri/Rust desktop app focused on the UNIVESP entrance exam."
---

> **Project Lead & Full-stack Developer**
> _Capstone Project (TCC) — 2024_

**LearnSpace** is a complete educational platform that uses generative AI to personalize learning. The system was designed to serve both students and teachers, offering everything from automated essay grading to real-time English pronunciation training.

---

### 🚀 Key Features

- **AI for Essay Correction:** Instant analysis based on official criteria using the OpenAI API.
- **English Conversation:** Training for pronunciation and fluency with AI feedback and voice synthesis.
- **Automated Study Plans:** Schedules generated dynamically according to the student's objective.
- **Profile Management (RBAC):** Distinct permission system for Teachers and Students, with support for Free and Premium plans.
- **Study Ecosystem:** Bank of entrance exam questions, progress Dashboards, interactive Periodic Table, and article Blog.

---

### 🛠️ Technical Stack

| Layer          | Technologies                                                |
| -------------- | ----------------------------------------------------------- |
| **Frontend**   | Next.js, TypeScript, Shadcn UI, Tailwind CSS, Framer Motion |
| **Backend**    | Express.js, MySQL (Prisma/Sequelize), JWT                   |
| **IA & Audio** | Vercel AI SDK, OpenAI API (GPT-4), ElevenLabs               |
| **Auth**       | Next Auth, OAuth (Google/GitHub), RBAC                      |
| **Deployment** | Vercel                                                      |

---

### 💡 Technical Challenges & Leadership

As **Project Lead**, I managed a team of 5 people, being responsible for System Design, Database modeling, and Full-stack architecture. The main challenges overcome were:

1. **Performance Optimization:** I reduced the initial loading time from **2 minutes to just 40 seconds**, applying Server-Side Rendering (SSR) techniques and optimizing native Next.js images and fonts.
2. **API Cost Management:** I implemented caching strategies and prompt refinement to minimize the consumption of OpenAI and ElevenLabs APIs, ensuring the project's financial viability.
3. **Team Leadership:** Coordination of sprints, code review, and alignment between the design and development areas to ensure delivery within the deadline.

---

---

### 🔄 2026 Update — Rebuilt as a desktop app

In **2026**, LearnSpace was rebuilt from scratch as a **native desktop app (Tauri v2 + Rust)**, keeping the original capstone's pedagogical proposal — personalized study with spaced repetition, question practice and essay writing — now focused on preparation for the **UNIVESP 2026 entrance exam**:

- **Local SQLite database with FTS5:** instant full-text search over the question bank with no server dependency — the seed data already includes the UNIVESP 2026 exam (56 questions across 8 subjects, mapped topics and cropped figure excerpts).
- **Rust PDF extractor:** parses two-column exam booklets (Vunesp/ENEM), extracts the official answer key and automatically crops question images.
- **Smart planner:** schedule driven by gaps diagnosed in mock exams, gentle week rescheduling and Piazzi-method spaced repetition (D+1, D+7 and D+30 reviews) — no punishment for a missed day.
- **Official mock exam:** full 5-hour exam with countdown timer, transactional auto-save, hidden answer key until submission and an analytical report that recalibrates the study plan.
- **Study room:** infinite canvas with Excalidraw, KaTeX-rendered formulas, per-topic video lesson suggestions and step-by-step active elaboration.
- **Essay lab and local tutor:** essay sheet on a 33-line grid (UNIVESP 2022–2026 topics) scored by official criteria with a student-confirmation lock, plus a contextual Socratic tutor — all running locally, with zero API cost.
- **Design & testing:** Swiss/Washi art direction with **50 configurable study palettes** and an E2E + Rust integration test suite (163 checks).

![LearnSpace 2026 - Study schedule with spaced repetition](/Portfolio/images/projects/learnspacedemo1.png)

![LearnSpace 2026 - Study room and digital notebook](/Portfolio/images/projects/learnspacedemo2.png)

![LearnSpace 2026 - Official UNIVESP mock exam](/Portfolio/images/projects/learnspacedemo3.png)

![LearnSpace 2026 - Essay sheet](/Portfolio/images/projects/learnspacedemo4.png)

---

### 📺 Project Demo

_For a better view, you can access the [GitHub Repository](https://github.com/JPBaccarin) or test the [Live Demo (2026 interface)](/Portfolio/learnspace/). In the web demo, only the interface runs on GitHub Pages — the local database, PDF import and full mock exam work in the desktop app._
