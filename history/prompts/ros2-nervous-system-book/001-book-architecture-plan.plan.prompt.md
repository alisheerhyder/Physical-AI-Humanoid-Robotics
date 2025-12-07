---
id: 001
title: Book Architecture Plan
stage: plan
date: 2025-12-06
surface: agent
model: claude-sonnet-4-5-20251101
feature: ros2-nervous-system-book
branch: 001-ros2-nervous-system
user: User
command: /sp.plan
labels: ["architecture", "plan"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - C:\Users\Ali\.claude\plans\generic-drifting-yeti.md
tests:
  - Overall AI-native book architecture created
  - 4-module structure defined
  - RAG chatbot integration architecture planned
  - User auth, personalization, and Urdu translation pipeline designed
  - Deployment workflow defined
---

## Prompt

/sp.plan

Create:
- Overall AI-native book architecture (Docusaurus + Spec-Kit + Claude)
- 4-module structure (ROS 2, Digital Twin, Isaac, VLA)
- RAG chatbot integration architecture
- User auth, personalization, and Urdu translation pipeline
- Deployment workflow (GitHub Pages / Vercel)

Decisions needing documentation:
- Simulation-first vs Physical-robot-first learning approach
- Cloud GPU vs Local RTX workstation strategy
- Full-book RAG indexing vs Per-chapter RAG indexing
- Literal Urdu translation vs adaptive localized translation
- Sequential learning path vs independent module access

Testing strategy:
- All CLI commands validated on Ubuntu 22.04 or Cloud GPU
- Each chapter must pass:
  - Build test (Docusaurus)
  - Runtime test (ROS/Gazebo/Isaac)
- RAG chatbot must pass:
  - Whole-book query test
  - Selected-text-only query test
- Personalization must change content depth based on user profile
- Urdu toggle must sync with personalized content

Technical details:
- Use spec-driven development approach (spec → plan → task → implementation)
- Use Claude Code with Subagents for content + code generation
- Organize by phases:
  Foundation → Core Modules → AI Integration → Personalization → Translation → Capstone → Deployment

## Response snapshot

The architectural plan for the AI-native book, including its structure, RAG chatbot integration, personalization, translation, and deployment, has been created and written to `C:\Users\Ali\.claude\plans\generic-drifting-yeti.md`. Several architectural decisions requiring ADR documentation have been identified.

## Outcome

- ✅ Impact: Architectural plan for the AI-native book has been created.
- 🧪 Tests: Plan includes testing strategy details for CLI commands, chapter builds/runtimes, RAG chatbot, personalization, and Urdu toggle.
- 📁 Files: `C:\Users\Ali\.claude\plans\generic-drifting-yeti.md` created.
- 🔁 Next prompts: User to initiate implementation phase or ADR creation.
- 🧠 Reflection: The planning phase successfully captured all user requirements and proposed concrete architectural decisions.

## Evaluation notes (flywheel)

- Failure modes observed: None.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
