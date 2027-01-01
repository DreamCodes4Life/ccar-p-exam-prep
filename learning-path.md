# Learning path: steps, lessons and links

The *Claude Certified Architect – Professional (CCAR-P) — Exam Prep* path in [Hubmonium](https://app.hubmonium.com), lesson by lesson: 26 steps, 105 lessons, 78 hours. Hubmonium is where I tick lessons off; this file is kept in step with it. Lessons are numbered `step.lesson` (2.1 is step 2, lesson 1).

*Planned* comes from my Hubmonium timetable. *Work in* names the repo that holds the work of a step several paths share. Statuses and dates as of 1 Jan 2027.

## Overview

| # | Step | Domains | Hours | Lessons | Planned | Work in | Status |
|---:|---|---|---:|---:|---|---|---|
| 1 | [Claude Certified Architect – Professional: Exam Guide](#1-claude-certified-architect--professional-exam-guide) | all | 1.25 | 1 | 22 Jan 2027 | here |  |
| 2 | [Claude Certified Architect – Foundations: Exam Guide](#2-claude-certified-architect--foundations-exam-guide) | background | 1.5 | 1 |  | [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep) | done |
| 3 | [Claude 101 — Anthropic Academy](#3-claude-101--anthropic-academy) | background | 2.5 | 4 | 3 Jan 2027 | [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep) |  |
| 4 | [Claude Code in Action — Anthropic Academy](#4-claude-code-in-action--anthropic-academy) | 7 | 4 | 5 | 2–3 Jan 2027 | [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep) |  |
| 5 | [AI Fluency: Framework & Foundations — Anthropic Academy](#5-ai-fluency-framework--foundations--anthropic-academy) | background | 4 | 6 |  | [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep) | done |
| 6 | [Building with the Claude API — Anthropic Academy](#6-building-with-the-claude-api--anthropic-academy) | 2, 3 | 10 | 12 | 2 Jan 2027 | [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep) | in progress |
| 7 | [Introduction to Model Context Protocol — Anthropic Academy](#7-introduction-to-model-context-protocol--anthropic-academy) | 3 | 3 | 4 | 3–4 Jan 2027 | [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep) |  |
| 8 | [AI Capabilities and Limitations — Anthropic Academy](#8-ai-capabilities-and-limitations--anthropic-academy) | background | 3.5 | 6 | 14–15 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 9 | [Model Context Protocol: Advanced Topics — Anthropic Academy](#9-model-context-protocol-advanced-topics--anthropic-academy) | 3 | 1.5 | 2 | 14 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 10 | [CCAR-P prep 1 — Claude Platform & Solution Design](#10-ccar-p-prep-1--claude-platform--solution-design) | 1, 2 | 4 | 3 | 22 Jan 2027 | here |  |
| 11 | [CCAR-P prep 2 — Enterprise Integration & Production](#11-ccar-p-prep-2--enterprise-integration--production) | 3, 4 | 2.75 | 2 | 23 Jan 2027 | here |  |
| 12 | [CCAR-P prep 3 — Responsible AI, Safety & Risk for Architects](#12-ccar-p-prep-3--responsible-ai-safety--risk-for-architects) | 5 | 2 | 1 | 23 Jan 2027 | here |  |
| 13 | [CCAR-P prep 4 — Stakeholder Engagement, Lifecycle & GTM](#13-ccar-p-prep-4--stakeholder-engagement-lifecycle--gtm) | 6 | 3 | 2 | 23–24 Jan 2027 | here |  |
| 14 | [CCAR-P prep 5 — Team Enablement & Operational Productivity](#14-ccar-p-prep-5--team-enablement--operational-productivity) | 7 | 0.75 | 1 | 24 Jan 2027 | here |  |
| 15 | [Deployment surfaces and agent runtimes](#15-deployment-surfaces-and-agent-runtimes) | 1 | 2.25 | 5 | 20 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 16 | [Messages API mechanics and resilience](#16-messages-api-mechanics-and-resilience) | 3 | 3 | 6 | 17 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 17 | [Retrieval and grounding — RAG, citations and search results](#17-retrieval-and-grounding--rag-citations-and-search-results) | 3 | 3.75 | 5 | 18 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 18 | [Models, effort, caching and cost](#18-models-effort-caching-and-cost) | 2 | 3 | 6 | 18–19 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 19 | [Introduction to evals — Claude Academy](#19-introduction-to-evals--claude-academy) | 4 | 1 | 3 | 19 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 20 | [Evaluating Claude systems — evals, judges and model upgrades](#20-evaluating-claude-systems--evals-judges-and-model-upgrades) | 4 | 2.5 | 4 | 19 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 21 | [Securing Claude applications and agents](#21-securing-claude-applications-and-agents) | 5 | 2.25 | 5 | 19–20 Jan 2027 | [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep) |  |
| 22 | [Compliance controls for Claude deployments (CCAR-P Domain 5)](#22-compliance-controls-for-claude-deployments-ccar-p-domain-5) | 5 | 1.5 | 4 | 24 Jan 2027 | here |  |
| 23 | [Claude Code across an organisation](#23-claude-code-across-an-organisation) | 7 | 2.5 | 6 | 24–25 Jan 2027 | here |  |
| 24 | [Hands-on — design and deliver one Claude solution (Architect – Professional)](#24-hands-on--design-and-deliver-one-claude-solution-architect--professional) | all | 10.5 | 8 | 25–26 Jan 2027 | here |  |
| 25 | [CCAR-P final review — sample questions and weak domains](#25-ccar-p-final-review--sample-questions-and-weak-domains) | all | 2 | 3 | 26–27 Jan 2027 | here |  |
| 26 | [Claude Certified Architect – Professional (CCAR-P)](#26-claude-certified-architect--professional-ccar-p) | all |  |  |  | here |  |

## 1. Claude Certified Architect – Professional: Exam Guide

[cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf) · 1.25 h · every exam domain

Read the official guide first (v1.1, 7 December 2026, exam code CCAR-P). Seven domains: Integration 21%, Solution Design and Architecture 18%, Evaluation, Testing and Optimization 17%, Governance, Safety and Risk Management 16%, Claude Models, Prompting and Context Engineering 13%, Developer Productivity and Operational Enablement 8%, Stakeholder Communication and Lifecycle Management 7%. Questions show you designs, logs and configuration to judge.

- [ ] 1.1 The whole step is one lesson · 1.25 h

## 2. Claude Certified Architect – Foundations: Exam Guide

[anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) · 1.5 h · background, no exam domain of its own · work in [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep)

Read the official exam guide first (v1.2, December 2026, exam code CCAR-F): five domains — Agentic Architecture & Orchestration 27%, Claude Code Configuration & Workflows 20%, Prompt Engineering & Structured Output 20%, Tool Design & MCP Integration 18%, Context Management & Reliability 15% — the six scenarios (four are picked at random for your exam), every task statement, and the out-of-scope list (no fine-tuning, vision, computer use, streaming, cloud-provider setup or MCP hosting). The PDF is linked from the certification page under "Exam Guide". v1.2 added to Domain 3: permission rules in settings versus hooks versus CLAUDE.md, --max-turns / --max-budget-usd / --system-prompt / --append-system-prompt for CI runs, and REVIEW.md; to Domain 5: sliding windows and the context tool definitions use. Items are now scenario-based multiple choice.

- [x] 2.1 The whole step is one lesson · 1.5 h

## 3. Claude 101 — Anthropic Academy

[anthropic-partners.skilljar.com/claude-101](https://anthropic-partners.skilljar.com/claude-101) · 2.5 h · background, no exam domain of its own · work in [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep)

Claude for everyday work: first conversations and better results, projects, artifacts, skills, connectors, enterprise search and Research, and use cases by role. On Anthropic's prep list for this exam; a quick beginner pass. About 2.5 h, free, ends in a certificate.

- [ ] 3.1 [Meet Claude — first conversation and better results](https://anthropic-partners.skilljar.com/claude-101/383389) · 30 min
- [ ] 3.2 [Organizing work — projects, artifacts and skills](https://anthropic-partners.skilljar.com/claude-101/383393) · 30 min
- [ ] 3.3 [Expanding Claude's reach — connectors, enterprise search, Research](https://anthropic-partners.skilljar.com/claude-101/383397) · 30 min
- [ ] 3.4 [Putting it together — use cases by role, what's next, certificate](https://anthropic-partners.skilljar.com/claude-101/383401) · 1 h

## 4. Claude Code in Action — Anthropic Academy

[anthropic-partners.skilljar.com/claude-code-in-action](https://anthropic-partners.skilljar.com/claude-code-in-action) · 4 h · exam domain 7 · work in [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep)

Long, hands-off Claude Code sessions: steering, configuration, automation and verification. Free.

- [ ] 4.1 [Steer the Work — steering long sessions](https://anthropic-partners.skilljar.com/claude-code-in-action/486901) · 30 min
- [ ] 4.2 [Configure Claude — a CLAUDE.md that follows and verification skills](https://anthropic-partners.skilljar.com/claude-code-in-action/486929) · 1 h
- [ ] 4.3 [Configure Claude — permission modes and hooks](https://anthropic-partners.skilljar.com/claude-code-in-action/486932) · 1 h
- [ ] 4.4 [Automate Repeat Work — routines, headless and GitHub Actions](https://anthropic-partners.skilljar.com/claude-code-in-action/486935) · 1 h
- [ ] 4.5 [Verify and Share — verifying unsupervised runs, plugins and quiz](https://anthropic-partners.skilljar.com/claude-code-in-action/486938) · 30 min

## 5. AI Fluency: Framework & Foundations — Anthropic Academy

[anthropic-partners.skilljar.com/ai-fluency-framework-foundations](https://anthropic-partners.skilljar.com/ai-fluency-framework-foundations) · 4 h · background, no exam domain of its own · work in [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep)

Anthropic's AI Fluency course with Prof. Joseph Feller and Prof. Rick Dakan: the 4D framework (Delegation, Description, Discernment, Diligence), how generative AI works and where it fails, and effective prompting. About 3-4 h, free, ends in an assessment and a certificate.

- [x] 5.1 [Introduction and the 4D framework](https://anthropic-partners.skilljar.com/ai-fluency-framework-foundations/291863) · 30 min
- [x] 5.2 [Deep dive 1 — what generative AI is, capabilities and limits](https://anthropic-partners.skilljar.com/ai-fluency-framework-foundations/291879) · 30 min
- [x] 5.3 [Delegation — what to hand to AI, project planning](https://anthropic-partners.skilljar.com/ai-fluency-framework-foundations/291883) · 30 min
- [x] 5.4 [Description and deep dive 2 — effective prompting](https://anthropic-partners.skilljar.com/ai-fluency-framework-foundations/291891) · 1 h
- [x] 5.5 [Discernment and the Description-Discernment loop](https://anthropic-partners.skilljar.com/ai-fluency-framework-foundations/291898) · 30 min
- [x] 5.6 [Diligence, conclusion and the certificate assessment](https://anthropic-partners.skilljar.com/ai-fluency-framework-foundations/291904) · 1 h

## 6. Building with the Claude API — Anthropic Academy

[anthropic-partners.skilljar.com/claude-with-the-anthropic-api](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api) · 10 h · exam domains 2, 3 · work in [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep)

Anthropic's own API course: requests and system prompts, prompt evaluation, prompt engineering, tool use and structured data, RAG, Model Context Protocol, and agents and workflows. Do the tool-use and agents sections hands-on. Free with an Anthropic Academy account.

- [x] 6.1 [Intro and API basics — requests, multi-turn chat, system prompts](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287818) · 1 h
- [x] 6.2 [Streaming, structured data and the API quiz](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287734) · 30 min
- [x] 6.3 [Prompt evaluation — test datasets, running evals, grading](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287731) · 1 h
- [x] 6.4 [Prompt engineering — clear, specific, XML tags, examples](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287745) · 1 h
- [x] 6.5 [Tool use — tool functions, schemas, message blocks, tool results](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287747) · 1 h
- [ ] 6.6 [Tool use — multi-turn tool loops, multiple tools, built-in tools](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287750) · 1.5 h · in progress
- [ ] 6.7 [RAG and agentic search — chunking, embeddings, BM25](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287763) · 30 min
- [ ] 6.8 [Features of Claude — thinking, images, PDFs, citations, caching](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287773) · 30 min
- [ ] 6.9 [Model Context Protocol — servers, tools, resources, prompts, client](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287780) · 1 h
- [ ] 6.10 [Anthropic apps — Claude Code setup and MCP enhancements](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287787) · 30 min
- [ ] 6.11 [Agents and workflows — parallelization, chaining, routing, agents](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/287796) · 1 h
- [ ] 6.12 [Final assessment and wrap-up](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api/290899) · 30 min

## 7. Introduction to Model Context Protocol — Anthropic Academy

[anthropic-partners.skilljar.com/introduction-to-model-context-protocol](https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol) · 3 h · exam domain 3 · work in [ccar-f-exam-prep](https://github.com/DreamCodes4Life/ccar-f-exam-prep)

Build an MCP server and client in Python with the three primitives: tools for actions, resources for content, prompts for templates. Free.

- [ ] 7.1 [Introduction — what MCP is and how clients work](https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol/303756) · 30 min
- [ ] 7.2 [Hands-on servers — project setup, tools and the inspector](https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol/296694) · 1 h
- [ ] 7.3 [Clients and resources — implementing a client, defining and reading resources](https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol/296696) · 1 h
- [ ] 7.4 [Prompts, final assessment and review](https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol/296698) · 30 min

## 8. AI Capabilities and Limitations — Anthropic Academy

[anthropic-partners.skilljar.com/ai-capabilities-and-limitations](https://anthropic-partners.skilljar.com/ai-capabilities-and-limitations) · 3.5 h · background, no exam domain of its own · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

How generative AI behaves and why: next-token prediction, knowledge, working memory and steerability, and which fix suits each kind of unexpected output. The companion to the 4D framework, and one of the courses Anthropic recommends before the Associate, Developer – Foundations and Architect – Professional prep courses. About 3.5 h, free.

- [ ] 8.1 [Getting started — what AI is and how it gets its character](https://anthropic-partners.skilljar.com/ai-capabilities-and-limitations/456128) · 45 min
- [ ] 8.2 [Next token prediction](https://anthropic-partners.skilljar.com/ai-capabilities-and-limitations/456447) · 30 min
- [ ] 8.3 [Knowledge](https://anthropic-partners.skilljar.com/ai-capabilities-and-limitations/456452) · 30 min
- [ ] 8.4 [Working memory](https://anthropic-partners.skilljar.com/ai-capabilities-and-limitations/456455) · 30 min
- [ ] 8.5 [Steerability](https://anthropic-partners.skilljar.com/ai-capabilities-and-limitations/456457) · 30 min
- [ ] 8.6 [When properties collide, next steps and quiz](https://anthropic-partners.skilljar.com/ai-capabilities-and-limitations/456459) · 45 min

## 9. Model Context Protocol: Advanced Topics — Anthropic Academy

[anthropic-partners.skilljar.com/model-context-protocol-advanced-topics](https://anthropic-partners.skilljar.com/model-context-protocol-advanced-topics) · 1.5 h · exam domain 3 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

MCP for production servers: sampling, progress and log notifications, roots, the message format, and the stdio and Streamable HTTP transports, including stateless servers behind a load balancer. About 1.5 h, free.

- [ ] 9.1 [Sampling, notifications and roots](https://anthropic-partners.skilljar.com/model-context-protocol-advanced-topics/296349) · 45 min
- [ ] 9.2 [Messages and transports — stdio and Streamable HTTP](https://anthropic-partners.skilljar.com/model-context-protocol-advanced-topics/296290) · 45 min

## 10. CCAR-P prep 1 — Claude Platform & Solution Design

[anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design) · 4 h · exam domains 1, 2

Module 1 of Anthropic's prep course for this exam: turn an unclear business problem into an architecture you can defend. 238 min, free with a Partner Academy account. Split here by the module's learning objectives; its own lesson list appears after you sign in.

- [ ] 10.1 [Part 1 — what Claude does, and in which form](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design) · 1.5 h
- [ ] 10.2 [Part 2 — reference architectures, models and context](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design) · 1.25 h
- [ ] 10.3 [Part 3 — entry points and governance limits](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design) · 1.25 h

## 11. CCAR-P prep 2 — Enterprise Integration & Production

[anthropic-partners.skilljar.com/path/claude-certified-architect-professional/enterprise-integration-production](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/enterprise-integration-production) · 2.75 h · exam domains 3, 4

Module 2 of Anthropic's prep course: from proof of concept to production. 158 min. Split here by the module's learning objectives.

- [ ] 11.1 [Part 1 — evals, reliability and cost](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/enterprise-integration-production) · 1.5 h
- [ ] 11.2 [Part 2 — enterprise integration and A/B tests](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/enterprise-integration-production) · 1.25 h

## 12. CCAR-P prep 3 — Responsible AI, Safety & Risk for Architects

[anthropic-partners.skilljar.com/path/claude-certified-architect-professional/responsible-ai-safety-risk-for-architects](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/responsible-ai-safety-risk-for-architects) · 2 h · exam domain 5

Module 3 of Anthropic's prep course: place input screening, output screening and tool-call authorisation so the system fails closed, route decisions to the right reviewer, and give each compliance duty a control, an owner and evidence. 114 min.

- [ ] 12.1 The whole step is one lesson · 2 h

## 13. CCAR-P prep 4 — Stakeholder Engagement, Lifecycle & GTM

[anthropic-partners.skilljar.com/path/claude-certified-architect-professional/stakeholder-engagement-lifecycle-gtm](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/stakeholder-engagement-lifecycle-gtm) · 3 h · exam domain 6

Module 4 of Anthropic's prep course: discovery, trade-offs a sponsor can act on, feedback loops and handoff. 178 min. This is only 7% of the exam since December, so do not spend more time on it than the module needs.

- [ ] 13.1 [Part 1 — discovery, trade-offs and feedback loops](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/stakeholder-engagement-lifecycle-gtm) · 1.75 h
- [ ] 13.2 [Part 2 — go-to-market and platform choice](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/stakeholder-engagement-lifecycle-gtm) · 1.25 h

## 14. CCAR-P prep 5 — Team Enablement & Operational Productivity

[anthropic-partners.skilljar.com/path/claude-certified-architect-professional/developer-productivity-enablement](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/developer-productivity-enablement) · 45 min · exam domain 7

Module 5 of Anthropic's prep course: shared configuration, sharing Skills, spend controls, review of AI-written work, and a team that can run the system without you. 45 min.

- [ ] 14.1 The whole step is one lesson · 45 min

## 15. Deployment surfaces and agent runtimes

[platform.claude.com/docs/en/managed-agents/overview](https://platform.claude.com/docs/en/managed-agents/overview) · 2.25 h · exam domain 1 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

Where Claude runs and who runs the agent loop: the Claude API, AWS, Google Cloud and Microsoft Foundry, and a self-hosted Agent SDK compared with Claude Managed Agents. Covers the platform differences the exams test, without a full cloud course. Official docs.

- [ ] 15.1 [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock) · 30 min
- [ ] 15.2 [Claude on Google Cloud](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview) · 30 min
- [ ] 15.3 [Claude in Microsoft Foundry](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry) · 15 min
- [ ] 15.4 [Claude Managed Agents — overview](https://platform.claude.com/docs/en/managed-agents/overview) · 30 min
- [ ] 15.5 [Hosting the Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting) · 30 min

## 16. Messages API mechanics and resilience

[platform.claude.com/docs/en/build-with-claude/working-with-messages](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) · 3 h · exam domain 3 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

The API behaviour the Developer and Architect exams ask you to reason about: message structure, stop reasons, streaming events, error classes, files, and pinning model versions. Official docs.

- [ ] 16.1 [Working with messages](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) · 30 min
- [ ] 16.2 [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) · 30 min
- [ ] 16.3 [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming) · 45 min
- [ ] 16.4 [API errors and retries](https://platform.claude.com/docs/en/api/errors) · 30 min
- [ ] 16.5 [Files, PDFs and images](https://platform.claude.com/docs/en/build-with-claude/files) · 30 min
- [ ] 16.6 [Model IDs, versions and pinning](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions) · 15 min

## 17. Retrieval and grounding — RAG, citations and search results

[anthropic.com/research/contextual-retrieval](https://www.anthropic.com/research/contextual-retrieval) · 3.75 h · exam domain 3 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

Ground answers in your own documents: when to load everything and when to retrieve, contextual retrieval, chunking and reranking, and answers that cite their source or say "not found". Official docs, articles and cookbooks.

- [ ] 17.1 [Contextual retrieval](https://www.anthropic.com/research/contextual-retrieval) · 45 min
- [ ] 17.2 [Cookbook — retrieval augmented generation](https://platform.claude.com/cookbook/capabilities-retrieval-augmented-generation-guide) · 1 h
- [ ] 17.3 [Cookbook — contextual embeddings](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide) · 1 h
- [ ] 17.4 [Citations](https://platform.claude.com/docs/en/build-with-claude/citations) · 30 min
- [ ] 17.5 [Search results as content blocks](https://platform.claude.com/docs/en/build-with-claude/search-results) · 30 min

## 18. Models, effort, caching and cost

[platform.claude.com/docs/en/about-claude/models/choosing-a-model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) · 3 h · exam domain 2 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

Choose the model tier, effort level and caching layout for a workload, and find what is driving the bill. Official docs.

- [ ] 18.1 [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) · 15 min
- [ ] 18.2 [Effort and adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/effort) · 30 min
- [ ] 18.3 [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 1 h
- [ ] 18.4 [Tool use with prompt caching](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-use-with-prompt-caching) · 30 min
- [ ] 18.5 [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting) · 15 min
- [ ] 18.6 [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) · 30 min

## 19. Introduction to evals — Claude Academy

[academy.claude.com/courses/introduction-to-evals](https://academy.claude.com/courses/introduction-to-evals) · 1 h · exam domain 4 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

Test Claude on your own cases to choose a model and prompt: an accuracy floor, code and LLM-judge grading, fixing the prompt before upgrading the model, and evals in CI with drift checks. About 1 h, free, on the public Claude Academy.

- [ ] 19.1 [When to use what model, and a minimum viable eval](https://academy.claude.com/courses/introduction-to-evals/when-to-use-what-model) · 30 min
- [ ] 19.2 [Iterate the prompt before you upgrade the model](https://academy.claude.com/courses/introduction-to-evals/iterate-the-prompt-before-you-upgrade-the-model) · 15 min
- [ ] 19.3 [Evals in production — CI, batch, drift and quiz](https://academy.claude.com/courses/introduction-to-evals/evals-in-production) · 15 min

## 20. Evaluating Claude systems — evals, judges and model upgrades

[platform.claude.com/docs/en/test-and-evaluate/develop-tests](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) · 2.5 h · exam domain 4 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

From a success criterion to a release gate: defining and building evals, grading agents whose runs vary, calibrating an LLM judge against human labels, and moving to a new model version. Official docs and articles.

- [ ] 20.1 [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) · 45 min
- [ ] 20.2 [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · 1 h
- [ ] 20.3 [Increase output consistency](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency) · 15 min
- [ ] 20.4 [Upgrade between model versions](https://platform.claude.com/docs/en/about-claude/models/migration-guide) · 30 min

## 21. Securing Claude applications and agents

[platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) · 2.25 h · exam domain 5 · work in [ccdv-f-exam-prep](https://github.com/DreamCodes4Life/ccdv-f-exam-prep)

Prompt injection, least privilege, enforcement outside the model, and API keys. The exams prefer a control the model cannot talk its way around over a stronger prompt. Official docs.

- [ ] 21.1 [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) · 30 min
- [ ] 21.2 [Securely deploying AI agents](https://code.claude.com/docs/en/agent-sdk/secure-deployment) · 45 min
- [ ] 21.3 [Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide) · 30 min
- [ ] 21.4 [Authentication and API keys](https://platform.claude.com/docs/en/manage-claude/authentication) · 15 min
- [ ] 21.5 [Workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces) · 15 min

## 22. Compliance controls for Claude deployments (CCAR-P Domain 5)

[platform.claude.com/docs/en/manage-claude/data-residency](https://platform.claude.com/docs/en/manage-claude/data-residency) · 1.5 h · exam domain 5

The guide asks you to match a duty (GDPR, HIPAA and similar) to controls you can show evidence for: residency, retention, audit logs and tenant isolation. Zero data retention limits how long data is kept, not where it is processed. Official docs.

- [ ] 22.1 [Data residency](https://platform.claude.com/docs/en/manage-claude/data-residency) · 15 min
- [ ] 22.2 [API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) · 30 min
- [ ] 22.3 [Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api) · 15 min
- [ ] 22.4 [Trace requests with OpenTelemetry](https://platform.claude.com/docs/en/manage-claude/opentelemetry) · 30 min

## 23. Claude Code across an organisation

[code.claude.com/docs/en/admin-setup](https://code.claude.com/docs/en/admin-setup) · 2.5 h · exam domain 7

Take a workflow that works for one team to all of them, with central control: permission modes, plugins and marketplaces, managed settings, MCP allowlists and gateways. Official docs.

- [ ] 23.1 [Permission modes](https://code.claude.com/docs/en/permission-modes) · 30 min
- [ ] 23.2 [Plugins — overview](https://code.claude.com/docs/en/plugins/overview) · 30 min
- [ ] 23.3 [Create a plugin marketplace](https://code.claude.com/docs/en/plugins/create-marketplace) · 30 min
- [ ] 23.4 [Managed settings](https://code.claude.com/docs/en/managed-settings) · 30 min
- [ ] 23.5 [Managed MCP — allowlists](https://code.claude.com/docs/en/managed-mcp) · 15 min
- [ ] 23.6 [Gateways](https://code.claude.com/docs/en/gateways) · 15 min

## 24. Hands-on — design and deliver one Claude solution (Architect – Professional)

[cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=10](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=10) · 10.5 h · every exam domain

The guide expects at least one end-to-end solution in production, and practice at judging other people's designs, logs and configuration (pages 10–11). Take one realistic case through all eight tasks.

- [ ] 24.1 [Architecture and a decision record](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=10) · 2 h
- [ ] 24.2 [Integration with least privilege](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=10) · 1.5 h
- [ ] 24.3 [Retrieval or tools — choose and measure](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=10) · 1.5 h
- [ ] 24.4 [Eval suite and judge calibration](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11) · 2 h
- [ ] 24.5 [Human approval where it counts](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11) · 45 min
- [ ] 24.6 [Controls for one compliance duty](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11) · 45 min
- [ ] 24.7 [Handoff package](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11) · 1 h
- [ ] 24.8 [Review a design you did not write](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11) · 1 h

## 25. CCAR-P final review — sample questions and weak domains

[cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11) · 2 h · every exam domain

Answer the guide's sample questions without looking at the key, then reread your two weakest domains. Look for the hard constraint first: it usually removes two options. Doubt any answer that claims there is no trade-off.

- [ ] 25.1 [Sample questions 1–3 without the answers](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=11) · 30 min
- [ ] 25.2 [Check the answers and study the explanations](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=13) · 15 min
- [ ] 25.3 [Two weakest domains — reread the objectives](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf#page=4) · 1.25 h

## 26. Claude Certified Architect – Professional (CCAR-P)

[anthropic-partners.skilljar.com/claude-certified-architect-professional-certification](https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification)

- [ ] 26.1 The exam
