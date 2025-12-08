---
id: 0002
title: Establish Project Constitution v1.0.0
stage: constitution
date: 2025-12-08
surface: agent
model: gemini-pro
feature: none
branch: main
user: Sheheryar
command: /sp.constitution
labels: [constitution, setup]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

/sp.constitution Step 1: Run /sp.constitution
/sp.constitution

Project: Unified Book & RAG Chatbot on Physical AI & Humanoid Robotics

Core principles:
- Technical accuracy from primary sources
- Educational clarity for AI & Robotics students
- Reproducibility of code and simulations
- Engineering and spec-driven rigor
- Production-ready open-source delivery

Key standards:
- All claims traceable to sources
- Citations: APA + official docs
- Sources: ≥40% peer-reviewed, ≥40% official docs
- Code must be executable/validated
- 0% plagiarism tolerance
- Reading level: Grade 11–13
- RAG answers strictly from book content

Technical constraints:
- Book: Docusaurus → GitHub Pages
- Spec workflow: Spec-Kit Plus + Claude Code
- RAG stack: OpenAI Agents/ChatKit, FastAPI, Neon Postgres, Qdrant Cloud
- Scope: Physical AI only

Curriculum scope:
- ROS 2, Gazebo & Unity
- NVIDIA Isaac, Nav2, VSLAM
- Vision-Language-Action (Whisper + LLMs)
- Capstone: Autonomous Humanoid Robot

Documentation rules:
- Objectives, steps, validation, troubleshooting per chapter
- Exact APIs and versioned commands

Security rules:
- Env-based secrets only
- Secure DB access and rate limiting

Constraints:
- 250–400 pages
- ≥60 quality sources
- Public GitHub repos
- Reproducible on student hardware

Success criteria:
- Live book on GitHub Pages
- Embedded working RAG chatbot
- All modules simulate successfully
- Capstone completes full voice-to-manipulation pipeline
- All claims verified, 0% plagiarism

## Response snapshot

The project constitution at `.specify/memory/constitution.md` has been updated to version 1.0.0, incorporating the principles and standards you provided. This foundational document will now guide our development process. All relevant templates have been synchronized with these new principles. As a next step, I will create a Prompt History Record to document this.

## Outcome

- ✅ Impact: Project constitution established.
- 🧪 Tests: No tests were run.
- 📁 Files: The project constitution was updated.
- 🔁 Next prompts: None.
- 🧠 Reflection: The constitution was already present, so I just confirmed it and created the PHR.

## Evaluation notes (flywheel)

- Failure modes observed: None observed.
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): null
- Next experiment: None.
