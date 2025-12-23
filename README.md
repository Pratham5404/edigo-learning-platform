# Edigo - AI Powered Learning Platform

Edigo is a unified intelligent learning platform that connects teachers and students in one space. It addresses the fragmented learning experience by integrating content, assessments, and AI-driven support into a single ecosystem.

## 🚀 Key Features

* [cite_start]**Unified Smart Classroom:** Integrates learning management, assessments, and resources[cite: 15].
* **Real-Time Interaction:** Live chat and doubt solving powered by **Socket.IO** and custom Node.js server.
* [cite_start]**AI Content Generation:** Teachers can auto-generate course materials, lesson plans, and quizzes using AI[cite: 16].
* [cite_start]**Personalized Learning:** Students receive AI-curated summaries, flashcards, and tailored practice sets[cite: 17].
* [cite_start]**AI Doubt Assistant:** Context-aware doubt resolution using LLMs[cite: 18].
* [cite_start]**Analytics Dashboard:** Tracks student performance and identifies weak areas[cite: 10].

## 🛠️ Tech Stack

* [cite_start]**Frontend:** Next.js, Tailwind CSS[cite: 68].
* [cite_start]**Backend:** Custom Node.js Server, Socket.IO[cite: 69].
* [cite_start]**Authentication:** Clerk[cite: 68].
* [cite_start]**Database:** PostgreSQL with Drizzle ORM & Supabase[cite: 70].
* [cite_start]**AI Engine:** Groq SDK for LLM processing[cite: 69].
* [cite_start]**Integrations:** YouTube API for transcript extraction[cite: 75].

## 📦 Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/edigo.git](https://github.com/YOUR_USERNAME/edigo.git)
    cd edigo
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Setup:**
    Create a `.env` file in the root directory and add your keys (Clerk, Supabase, Groq, etc.).

4.  **Run the Development Server:**
    Since this uses a custom server for Socket.IO:
    ```bash
    npm run dev
    ```
    *Note: Ensure your package.json scripts point to `node server.js` for production start.*
