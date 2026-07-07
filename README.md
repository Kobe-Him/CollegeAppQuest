# Colleg eAppQuest: The Gamified AI College Counselor

Track: Agents for Good
1. Problem Statement
For underrepresented and first-generation high school students, finding the perfect college fit is incredibly daunting. Diversity "Fly-In" programs (like Amherst A2A) exist to bridge this gap, but their application processes are often just as convoluted and hidden behind complex portals as actual college applications. Because these students often lack access to expensive private counselors, they are easily overwhelmed by the arbitrary deadlines and unstructured essay prompts required to even visit these campuses.

They need an Agent for Good—an accessible, intelligent tool that democratizes college access by automatically ingesting these complex requirements, breaking them down into manageable milestones, and gamifying the experience to reduce stress and sustain motivation.

2. Solution & Architecture
College AppQuest is an intelligent, gamified task manager for college applications built with Next.js and Google's Gemini AI.

It utilizes a Multi-Agent System architecture within its backend:

Extraction Agent (/api/extract): Takes a college URL or raw portal text and extracts the core metadata (deadlines, materials).
Planning Agent (/api/replan): Analyzes the extracted materials and generates a logically paced task list. It dynamically regenerates tasks if the user adds new context (like hidden essay prompts), explicitly filtering out trivial micro-tasks to prevent overwhelm.
Counselor Agent (/api/chat): Lives in the Task Workspace, constantly reading the user's specific application context and current essay drafts to provide tailored, step-by-step feedback.
RPG Gamification Engine: Students earn XP for extracting applications (+50 XP), completing tasks (+100 XP), and dismissing trivial tasks (+50 XP). They level up through 25 ranks, moving from "High School Freshman" to "Ivy League Scholar".

3. Setup Instructions (Deployability)
To run this project locally:

Clone the repository.
Install dependencies:
bash

npm install
Set up your environment variables: Create a .env.local file in the root directory and add your Gemini API key:
GEMINI_API_KEY=your_google_gemini_api_key_here
Run the development server:
bash

npm run dev
Open http://localhost:3000 in your browser.
4. Key Concepts Demonstrated
Agent / Multi-agent system: Implemented via Next.js route handlers orchestrating specialized Gemini agents (Extractor, Planner, Counselor).
Antigravity: The entire application was "vibecoded" using the Google Antigravity (AGY) agent, iterating rapidly from a simple scraper to a complex React state machine.
Agent Skills: A custom SKILL.md (nextjs-gamification-architect) was developed to guide the AGY agent in correctly implementing RPG math and localStorage syncing in Next.js.
