# Application Copilot AI

Application Copilot is an AI agent for analyzing job postings, comparing them against a professional profile, and preparing application material. It is the AI-focused project in the CareerOps portfolio suite.

## Product Vision

Application Copilot helps candidates understand whether a role is worth applying to, what strengths to emphasize, which risks to consider, and how to prepare better application answers. It should behave like a structured workflow, not a generic chatbot.

## Planned Features

- Agent workflow with explicit stages
- Job input from URL or pasted text
- Structured job-post extraction
- Candidate profile loaded from JSON or Markdown
- Match scoring with justification
- Strengths, gaps, and application strategy
- Cover letter draft generation
- Suggested answers for common application questions
- Checklist of next steps
- Tool calling for parsing, scoring, retrieval, and formatting
- RAG over profile documents, resumes, and portfolio notes
- Session memory for a short application workflow
- Execution logs for agent transparency
- Small evaluation suite for output quality
- CLI or local API interface

## Portfolio Goals

This repository is designed to demonstrate:

- AI agents applied to a real workflow
- LangChain or LangGraph orchestration
- Retrieval-augmented generation
- Structured outputs
- Evaluation-aware development
- Practical prompt and tool design

## MVP Scope

The first version should accept a job post and a profile file, extract structured requirements, calculate a match score, generate application guidance, and include a small eval suite.

## CareerOps Suite

This project belongs to the CareerOps portfolio suite:

- CareerOS Rails: SaaS job-search tracker
- JobIntel API: Node/Express job intelligence service
- Career Portal: Next.js public dashboard and candidate experience
- Recruiter Lens: Vue opportunity comparison tool
- Application Copilot: AI agent for job analysis and application support
- Job Data Lab: Python data and analytics service
