🚀 AI Career Pivot — Cycle 1 Master Plan (FINAL)

Version: 1.0 (Frozen)
Duration: 8 Weeks (2 Months)
Daily Commitment: 2–3 hours
Owner: Ashish Arora
Status: Execution Pending

📍 Purpose of This Document

This document defines Cycle 1 of my transition from a hardcore software developer to an Applied AI / GenAI / Agentic AI Engineer.

This file will act as:

✅ Single source of truth

✅ Reference point for all future discussions

✅ Execution checklist

✅ Interview & job-switch alignment document

✅ Shared context between me and my AI coach (ChatGPT)

This document will be stored in a public GitHub repository and referred to in every session to avoid drift.

🎯 Cycle-1 Goal (Non-Negotiable)

By the end of 2 months, I will be able to:

Design real, production-style AI systems

Build LLM-based, RAG-based, and Agentic AI services

Deploy them on Azure

Operate them using CI/CD, logging, monitoring, and cost controls

Explain design decisions, trade-offs, and failures confidently

Start job hunting immediately while continuing deeper learning (Cycle-2)

🚫 This cycle is NOT about research or model training
✅ This cycle IS about becoming an employable AI / GenAI Engineer

⏱️ Time Commitment

Duration: 8 weeks

Daily effort: 2–3 focused hours

Mode: Isolated, distraction-free execution

Parallel activity: Light interview prep every week

🧠 Learning Philosophy

No fake/demo projects

No tutorial-only repos

No blind copy-paste

Every concept must map to:

Code

System design

Deployment

Interview explanation

Every project must:

Be built end-to-end by me

Break at least once

Be debugged by me

Be deployed by me

Be explainable without slides

🔁 Cycle-1 High-Level Structure

Cycle-1 is divided into 4 phases, executed strictly in order.

🧩 PHASE 1 — Core AI Foundations

Duration: Weeks 1–2

🎯 Objective

Build correct mental models of AI, LLMs, and probabilistic systems.

Topics (Depth: High-level → Mid-deep)

AI vs ML vs Deep Learning

Neural Networks (intuition, no heavy math)

Training vs inference

What transformers are (conceptually)

Attention (why it matters)

Tokens, embeddings, context windows

Why hallucinations happen

Deterministic vs probabilistic systems

Deliverables

Personal notes (in own words)

Ability to explain:

Why prompts matter

Why LLMs fail

Why outputs vary

No project in this phase (foundation only)

🧩 PHASE 2 — LLMs, GenAI & Controlled Agentic AI

Duration: Weeks 3–4

🎯 Objective

Move from chatbots → actionable AI systems

Core Topics

LLM APIs (sync & streaming)

Prompt engineering for structure (JSON, schemas)

Error handling & retries

Handling long responses

Embeddings & semantic search

Vector databases (Chroma / FAISS)

Agentic AI (Explicit & Controlled)

Tool calling (functions)

Single-agent execution loops:

Think → Act → Observe → Respond

Planning vs execution separation

Deterministic tool execution

Guardrails & refusal logic

Failure handling in agents

Why agents fail in production

🚫 No multi-agent swarms
🚫 No autonomous chaos
✅ Controlled, auditable agents only

✅ Project 1 — LLM Service with Tools (Agentic Core)

What I will build

FastAPI-based AI service

Supports:

Streaming & non-streaming responses

Structured JSON output

Tool calling (functions)

Example tools:

File reader

API caller

Code analyzer

Validator

Ops

Dockerized

Environment-based configuration

Structured logging

Outcome

First real Agentic AI service

Interview-ready explanations:

Tool calling

Streaming

Failure recovery

Prompt vs logic separation

🧩 PHASE 3 — RAG + Task-Oriented Agent

Duration: Weeks 5–6

🎯 Objective

Build enterprise-grade, grounded AI that can act safely

Topics

RAG architecture:

Ingest → Chunk → Embed → Retrieve → Generate

Chunking strategies

Metadata filtering

Hallucination mitigation

Confidence scoring

Human-in-the-loop checkpoints

Tool-selection logic in agents

When agents should stop

✅ Project 2 — RAG-Powered Task Agent

What it will do

Use RAG over:

Codebase OR documents

Answer questions with sources

Perform limited actions via tools

Explain reasoning & actions

Refuse unsafe requests

Ops

Background ingestion jobs

Configurable chunking

Evaluation hooks

Outcome

Strong enterprise AI story

Interview topics:

Why RAG

Accuracy vs recall

Trust & safety

Agent boundaries

🧩 PHASE 4 — AgentOps, LLMOps, CI/CD & Cloud

Duration: Weeks 7–8

🎯 Objective

Operate AI & agents like real production systems

Topics

CI/CD for AI systems

Prompt & policy versioning

Tool versioning

Secrets management

Environment separation (dev/stage/prod)

Cost monitoring & caps

Rate limiting

Rollbacks & kill-switches

Observability per agent step

✅ Project 3 — Production Agent Platform (Capstone)

What it includes

Agent service

Tool registry

RAG integration

CI/CD pipeline (GitHub Actions)

Azure deployment

Logs per agent step

Replayable executions

Outcome

Signature project

Clear AI-platform engineering profile

Strong system-design interview confidence

☁️ Cloud & Tooling Standards

Cloud: Azure

Backend: FastAPI

Containers: Docker

CI/CD: GitHub Actions

Vector DB: Chroma / FAISS

AI APIs: Paid usage allowed

Repository: Public GitHub

🎤 Interview Preparation (Parallel Track)

Every week:

AI fundamentals Q&A

System design questions

Failure & debugging scenarios

Verbal explanation of one project (no slides)

End of Cycle-1:

Resume updated

Portfolio ready

Job applications start

🔁 After Cycle-1

Interviews + feedback

Identify gaps

Begin Cycle-2 (deep learning & specialization) in parallel

✅ Definition of Success

Cycle-1 is successful if:

I can explain every design decision

I deployed at least 2 real AI systems

I can answer agent-safety questions confidently

I start getting interview callbacks

📌 Agreement

This document is:

The single source of truth

Referred to in every future discussion

Updated only with explicit agreement
