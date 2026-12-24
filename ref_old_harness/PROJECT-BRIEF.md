# Project Brief: AI-Assisted Content Generation

> Prepared from the PROJECT-BRIEF.md template (v1.1).
> Version: 1.0. Approved by the human project owner on 2026-08-05.
> Status: final for protected handoff.
> Purpose: Provide the minimum business context needed to start Business Discovery and AI-friendly project scaffolding.
>
> This document is an external input. It is not a Product Specification, User Story backlog, Acceptance Criteria set, Domain Model, service design, or implementation plan.

---

## Document Information

| Field | Value |
|---|---|
| Project name | AI-Assisted Content Generation |
| Client / organization | Unknown |
| Prepared by | To be supplied by the human owner |
| Date | 2026-08-05 |
| Version | 1.0 |
| Handoff status | final for protected handoff |
| Primary contact | Unknown |

---

## 1. Background and Trigger

**Current input**

> The client request to build an AI-Assisted Content Generation assistant with extensibility and operational excellence at its core. The project is framed by the "Full-Stack Builder" paradigm introduced by Microsoft's Developer Division, in which engineers architect systems that AI agents can understand and operate on, bridging business domain experts and technical implementation. The evaluation criteria are intentionally not included in the assignment document. No additional business-process documentation, prior project history, or client context beyond the assignment was provided.
>
> Source: This brief is self-contained; the supporting client statements are quoted in Section 7.1 (EX-001, EX-021).

---

## 2. Problem or Opportunity Statement

**Current input**

> The client's original requirements describe a product opportunity: an AI-Assisted Content Generation assistant with a public Survey Page and an authenticated Management Interface, aimed at generating stylistically diverse business reviews with a single click (EX-001). The stated requirements emphasize extensibility (plugin-based review styles), multi-provider LLM support, observability, prompt experimentation, CI/CD, and a justified deployment architecture (EX-003–EX-008).
>
> The underlying business problem or pain point that the product addresses — for example, how reviews are currently created and why that is slow, inconsistent, or costly — is not stated in the client's original requirements and must be confirmed through Business Discovery. The feature and capability list below is an original requirement (KF-002 onward); the user pain and value hypothesis remain assumptions or unknowns until confirmed (AS-004, AS-005, UN-002, DQ-002).

---

## 3. Initial Objective or Requested Outcome

**Current input**

> The requested outcome is a working AI-Assisted Content Generation assistant per the client's original requirements: a public Survey Page, an authenticated Management Interface, two backend services with a BFF layer, multi-provider LLM support, a plugin-based review style system, built-in observability, prompt versioning and A/B testing, CI/CD, and a justified deployment architecture (EX-001–EX-009, EX-016). Delivery includes SPEC.md, AI-agent configuration files, AI-CODING-PRACTICE.md, REVIEW.md, local startup with `pnpm install && pnpm dev`, live URLs for review, and a single Git monorepo tracked with Git AI (EX-012–EX-014, EX-017, EX-018).
>
> For this drafting stage, the immediate objective is a confirmed Project Brief that can seed Business Discovery and the protected scaffold workflow. It is not yet an approved product specification, architecture, or implementation plan.

---

## 4. Why Now / Business Motivation

**Current input**

> The client's original requirements motivate the project as part of a Senior Full-Stack Builder evaluation and cite the industry shift toward Full-Stack Builder and AI-first development as the relevant context (EX-021, EX-010, EX-011). Timing, deadline, budget, and the business impact of delay are not stated in the client's original requirements and remain open items (UN-016, DQ-016). No market-window, regulatory, customer-escalation, or strategic-priority drivers beyond the client requirements are documented.

---

## 5. Known Facts and Existing Context

| ID | Known fact or context | Source / evidence | Confidence |
|---|---|---|---|
| KF-001 | The project name is "AI-Assisted Content Generation", as clarified by the human project owner on 2026-08-05 (superseding the original name "AI-Assisted Review Generation Assistant" used in the client excerpt). | Owner clarification (2026-08-05); EX-001 (Section 7.1) | confirmed |
| KF-002 | Public Survey Page: end users select multiple keywords, input content, and generate stylistically diverse business reviews with a single click. | EX-001 (Section 7.1) | confirmed (original requirement) |
| KF-003 | Management Interface (authenticated): administrators configure keywords and business contexts, manage review styles/plugins, preview surveys, test review generation, and view analytics. | EX-001 (Section 7.1) | confirmed (original requirement) |
| KF-004 | Architecture requirement: two backend services — Keywords & Context Service and Content Generation Service — plus a BFF layer that orchestrates frontend-backend communication. Detailed responsibilities, data ownership, interfaces, and transaction boundaries are not specified. | EX-002 (Section 7.1); owner clarification (2026-08-05) | confirmed (original requirement) |
| KF-005 | Multi-provider LLM support is required (OpenAI, Anthropic Claude, Google Gemini, and similar) behind an abstracted interface in the Content Generation Service. | EX-003, EX-009 (Section 7.1); owner clarification (2026-08-05) | confirmed (original requirement) |
| KF-006 | Review styles must be extensible via a Plugin system using dynamic module loading, not hardcoded; Google Maps, Facebook, and Yelp are named as example platforms. The exact initial style set is unspecified. | EX-004, EX-009 (Section 7.1) | confirmed (original requirement) |
| KF-007 | Built-in observability is required, including generation metrics: latency, cost per generation, and style popularity. | EX-005, EX-009 (Section 7.1) | confirmed (original requirement) |
| KF-008 | Prompt versioning and A/B testing of different prompt strategies are required. Evaluation and promotion mechanics are unspecified. | EX-006 (Section 7.1) | confirmed (original requirement) |
| KF-009 | A CI/CD pipeline automating testing, building, and deployment is required; the design must cover automated testing (unit, integration, E2E), automated building and artifact management, a deployment strategy (e.g., blue-green, canary, rolling), and environment management (dev, staging, production). The CI/CD platform itself is left to choice. | EX-007, EX-009, EX-016 (Section 7.1) | confirmed (original requirement) |
| KF-010 | A deployment architecture decision between serverless and/or containerized deployment, based on service characteristics, is required with justification. The decision itself is not made in the client requirements. | EX-008, EX-016 (Section 7.1) | confirmed (original requirement) |
| KF-011 | Delivery requirements: local start with `pnpm install && pnpm dev`; live URLs for review (Vercel + Supabase); a single Git repository (monorepo) with well-structured commits tracked by Git AI. | EX-017 (Section 7.1) | confirmed (original requirement) |
| KF-012 | Required deliverables: SPEC.md (project overview, business context, user stories and acceptance criteria, architecture with layer separation, AI-agent contextual documentation, UI/UX design specification); agent configuration files (AGENTS.md, CLAUDE.md, .cursor/rules/, .opencode/ as applicable); AI-CODING-PRACTICE.md; and REVIEW.md. | EX-012, EX-013, EX-014, EX-018 (Section 7.1) | confirmed (original requirement) |
| KF-013 | Git AI (https://usegitai.com/) is required to be installed and used throughout the assignment; it records AI-generated lines via git hooks with agent/model/prompt context and preserves attribution through Git Notes. | EX-010 (Section 7.1) | confirmed (original requirement) |
| KF-014 | AI-first development is required: code should be generated primarily through AI coding agents, with manual typing minimal and reserved for trivial adjustments. AI-CODING-PRACTICE.md must include a self-declared approximate percentage of AI-generated versus manually written code. | EX-011 (Section 7.1) | confirmed (original requirement) |
| KF-015 | Execution requirements: structure development in logical phases; commit incrementally with meaningful messages; apply software engineering principles (layered architecture, Clean Code, DRY, SRP); use TDD for core domain logic. | EX-015 (Section 7.1) | confirmed (original requirement) |
| KF-016 | Evaluation focus areas are stated: architecture; extended architecture (multi-provider LLM abstraction, plugin system, observability, prompt versioning); CI/CD and deployment; engineering principles; AI-agent compatibility; AI coding mastery; execution quality. The evaluation criteria themselves are intentionally excluded from the client requirements. | EX-019, EX-021 (Section 7.1) | confirmed |
| KF-017 | The client requirements explicitly state that it cares less about which deployment approach is chosen and more about whether the rationale serves the system's needs. | EX-016 (Section 7.1) | confirmed |
| KF-018 | Role context: the project is built around the "Full-Stack Builder" paradigm introduced by Microsoft's Developer Division — systems AI agents can understand and operate on, allowing business domain experts to describe changes in natural language. | EX-021 (Section 7.1) | confirmed |
| KF-019 | Resources named in the client requirements: Git AI, NX, Supabase, and Vercel documentation links; Figma MCP is recommended (not required) for an AI-integrated design workflow; two background articles on the Full-Stack Builder paradigm are listed. | EX-020 (Section 7.1) | confirmed |
| KF-020 | At revision time, the working directory contains PROJECT-BRIEF.md and AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md. The full text of the client's original assignment was supplied by the human owner in-conversation on 2026-08-05; the owner decided not to store the original document in the repository. No code, tests, repository scaffold, CI/CD configuration, deployment, live URL, Git AI installation, or AI-attribution evidence exists. | Local read-only inspection and owner-confirmed client requirements (2026-08-05) | high (point-in-time) |
| KF-021 | No client materials other than the assignment document were provided; the client requirements invite clarifying questions and state that genuine inquiry is valued over assumption. | EX-021 (Section 7.1) | confirmed |

---

## 6. Known Constraints

| ID | Constraint | Reason / source | Fixed or negotiable |
|---|---|---|---|
| KC-001 | Runtime: Node.js 24 LTS. | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-002 | Package manager: pnpm. | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-003 | Language: TypeScript. | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-004 | Monorepo: NX. | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-005 | Frontend + BFF: Next.js; Survey page: HTML + Tailwind CSS; Admin interface: Ant Design. | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-006 | Backend services: Hono, Prisma, PostgreSQL (Supabase), RESTful API, multi-LLM SDK supporting OpenAI, Anthropic, Google Gemini, and similar. | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-007 | Plugin system: dynamic module loading for review styles. | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-008 | Observability: built-in metrics tracking (latency, cost, usage statistics). | EX-009 (Section 7.1) | fixed (original technical requirement) |
| KC-009 | Git AI must be installed and used throughout the assignment. Installation/usage is a later implementation-phase activity; no installation is claimed in this brief. | EX-010 (Section 7.1) | fixed (delivery constraint) |
| KC-010 | AI-first development: code must be generated primarily through AI coding agents; manual typing minimal. | EX-011 (Section 7.1) | fixed (delivery constraint) |
| KC-011 | Local delivery: the project must start with `pnpm install && pnpm dev`. | EX-017 (Section 7.1) | fixed (delivery requirement) |
| KC-012 | Repository delivery: single Git repository (monorepo) with well-structured commits and Git AI tracking. | EX-017 (Section 7.1) | fixed (delivery requirement) |
| KC-013 | A CI/CD pipeline automating testing, building, and deployment is required; the platform (GitHub Actions, GitLab CI, or equivalent) is left to choice and is not selected here. | EX-009, EX-016 (Section 7.1) | fixed requirement; platform negotiable |
| KC-014 | TDD for core domain logic. | EX-015 (Section 7.1) | fixed (delivery requirement) |
| KC-015 | Live URLs are required for review. The client requirements name Vercel (frontend), Supabase (database + APIs), and/or container hosting without fixing the boundary between them. | EX-009, EX-017 (Section 7.1) | fixed delivery requirement; topology negotiable |
| KC-016 | Docker applies only if a containerized deployment option is chosen. | EX-009 (Section 7.1) | negotiable / conditional |
| KC-017 | PROJECT-BRIEF.md and AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md are protected, immutable project inputs; project Coding Agents must never edit, rewrite, reformat, rename, move, delete, replace, or overwrite them, and must not modify the scaffold prompt. | PROJECT-BRIEF.md "Protected Handoff Rule"; AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md section 1.1 | fixed (governance rule) |

---

## 7. Available Source Materials

| ID | Source material | Location / owner | Notes or access limits |
|---|---|---|---|
| SM-001 | Client's original request (primary source; full text supplied by the human owner in-conversation on 2026-08-05) | Not stored in the repository (owner decision) | Key requirements are excerpted verbatim in Section 7.1 (EX-001–EX-021), making this brief self-contained; the source contains installation and start commands that must not be executed by drafting or coding agents. |
| SM-002 | PROJECT-BRIEF.md — Project Brief template and protected handoff rule | Same directory | Template used to produce this brief; this document is now final for protected handoff. |
| SM-003 | AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md — scaffold and collaboration governance prompt | Same directory | Protected input for the later scaffold phase; defines the mandatory lifecycle, loop protocol, and document ownership. |
| SM-004 | Git AI documentation | https://usegitai.com/ | Required-tool external reference; network availability and account access not verified at drafting time. |
| SM-005 | NX documentation | https://nx.dev/ | External documentation reference for the NX monorepo stack. |
| SM-006 | Supabase documentation | https://supabase.com/docs | External documentation reference for the Supabase stack. |
| SM-007 | Vercel documentation | https://vercel.com/docs | External documentation reference for the Vercel deployment target. |
| SM-008 | Figma MCP plugins and skills | https://www.figma.com/community/plugins ; https://www.figma.com/community/skills | Recommended (not mandatory) AI-integrated design workflow reference. |
| SM-009 | Background articles on the Full-Stack Builder paradigm | https://thenewstack.io/microsoft-and-the-rise-of-the-full-stack-builder/ ; https://devops.com/microsoft-morphs-fusion-developers-to-full-stack-builders/ | External context resources on the Full-Stack Builder paradigm. |

### 7.1 Excerpted Client Requirements

The following excerpts are quoted from the client's original request. The full text was supplied by the human owner in-conversation on 2026-08-05 and confirmed as the original document; the original document is not stored in the repository. These excerpts make this brief self-contained. IDs EX-001–EX-021 are used as source references throughout this document. Where the human owner clarified terminology on 2026-08-05 (project name; backend service name), the clarified term is used and the original client wording is recorded in the attached note.

**EX-001 — Project name and core capabilities**

> "The Project: AI-Assisted Review Generation Assistant.
> Business Context: Build an AI-assisted review generation assistant with extensibility and operational excellence at its core:
> - Survey Page (public): End users select multiple keywords, input content, and generate stylistically diverse business reviews with a single click.
> - Management Interface (authenticated): Administrators configure keywords and business contexts, manage review styles/plugins, preview surveys, test review generation, and view analytics."

**EX-002 — Two backend services and BFF layer**

> "Two Backend Services: Keywords & Context Service, Content Generation Service.
> A BFF Layer: Orchestrates frontend-backend communication."

> *Owner clarification (2026-08-05): the second backend service was renamed from "Review Generation Service" to "Content Generation Service"; original client wording: "Review Generation Service".*

**EX-003 — Multi-provider LLM support**

> "Multi-Provider LLM Support: The content generation service must support multiple LLM providers (OpenAI, Anthropic Claude, Google Gemini, etc.) with an abstracted interface."

> *Owner clarification (2026-08-05): service name updated per the renaming recorded in EX-002; original client wording: "the review generation service".*

**EX-004 — Plugin architecture**

> "Plugin Architecture: New review styles (e.g., new platform styles beyond Google Maps, Facebook, Yelp) must be addable via a Plugin system — not hardcoded."

**EX-005 — Built-in observability**

> "Built-in Observability: The system must track generation metrics (latency, cost per generation, style popularity) to enable data-driven optimization."

**EX-006 — Prompt versioning and A/B testing**

> "Prompt Versioning & A/B Testing: Support versioning of prompts and the ability to test different prompt strategies against each other."

**EX-007 — CI/CD pipeline**

> "CI/CD Pipeline: Design and implement a continuous delivery pipeline that automates testing, building, and deployment."

**EX-008 — Deployment architecture decision**

> "Deployment Architecture: Choose between Serverless and/or containerized deployment based on service characteristics. Explain your decisions."

**EX-009 — Technical stack**

> "Runtime: Node.js 24 LTS
> Package Manager: pnpm
> Language: TypeScript
> Monorepo: NX
> Frontend + BFF: Next.js, HTML + Tailwind CSS (survey), Ant Design (admin)
> Backend Services: Hono, Prisma, PostgreSQL (Supabase), RESTful API, Multi-LLM SDK (supporting OpenAI, Anthropic, Google Gemini, etc.)
> Plugin System: Dynamic module loading for review styles
> Observability: Built-in metrics tracking (latency, cost, usage stats)
> CI/CD: GitHub Actions, GitLab CI, or equivalent (your choice)
> Containerization: Docker (if using containerized deployment)
> Infrastructure: Vercel (frontend), Supabase (database + APIs), and/or container hosting (your choice)"

**EX-010 — Git AI: AI code tracking**

> "You are required to install and use Git AI (https://usegitai.com/) throughout this assignment. Git AI tracks every line of AI-generated code through git hooks, recording which AI agent and model generated it, along with the prompt context. AI Attribution: Each line of code is linked to the AI agent, model, and prompt that generated it. AI Blame: View the 'why' behind any line of code — which agent, what prompt. Persistent History: Attribution survives rebases, merges, and cherry-picks through Git Notes."

**EX-011 — AI-first development**

> "You are expected to generate code primarily through AI coding agents. While you may use any interaction method (voice, keyboard, mouse) with your chosen AI agent(s), manually typing code should be minimal and reserved only for trivial adjustments. Your AI-CODING-PRACTICE.md should include a declaration stating approximately what percentage of your code was AI-generated versus manually written, with honest self-assessment."

**EX-012 — Specification document**

> "Deliver a comprehensive SPEC.md that defines:
> - Project overview and business context
> - User stories and acceptance criteria
> - Architecture design with clear layer separation
> - AI-agent contextual documentation (intent, decisions, constraints)
> - UI/UX design specification (Figma MCP recommended for AI-integrated design workflow)"

**EX-013 — Agent configuration files**

> "Depending on which AI coding agent(s) you use, deliver the corresponding configuration files that optimize the project for AI-agent operations: General / Cross-agent — AGENTS.md; Claude Code — CLAUDE.md; Cursor — .cursor/rules/ or CLAUDE.md; OpenCode — AGENTS.md or .opencode/."

**EX-014 — AI coding practice document**

> "Deliver an AI-CODING-PRACTICE.md documenting your experience with AI-first development:
> - How you structured prompts for different layers (UI, BFF, domain, data)
> - What worked well / what didn't in collaborating with AI agents
> - How you ensured AI-generated code met architectural standards
> - Examples of AI agents misunderstanding intent and how you corrected
> - Your AI usage metrics (Git AI will provide these)"

**EX-015 — Execution**

> "Structure development in logical phases. Commit work incrementally with meaningful messages (Git AI will track AI attribution). Apply software engineering principles (layered architecture, Clean Code, DRY, SRP). Use TDD for core domain logic. Demonstrate understanding of each layer's responsibility."

**EX-016 — CI/CD and deployment architecture**

> "Design your deployment architecture and CI/CD pipeline. Your SPEC.md must include a section documenting:
> CI/CD Pipeline: Automated testing (unit, integration, E2E); Automated building and artifact management; Deployment strategy (blue-green, canary, rolling, etc.); Environment management (dev, staging, production).
> Deployment Architecture Decision: You must justify your deployment choices. Why Serverless? For which services? What characteristics (traffic patterns, cost, cold start tolerance) make it suitable? Why Containers? For which services? What characteristics (statefulness, resource needs, scaling patterns) require containerization? Hybrid Approach? If using both, explain the boundary and why each approach fits its context. Monitoring & Observability: How do you monitor deployed services? What metrics, logs, traces are collected? Rollback Strategy: How do you handle deployment failures?
> Evaluation: We care less about which approach you choose and more about whether you can articulate why your choices serve the system's needs."

**EX-017 — Delivery**

> "Local: The project must start with simple commands (pnpm install && pnpm dev). Deployment: Provide live URLs for review (Vercel + Supabase). Repository: Single Git repo (Monorepo), well-structured commits with Git AI tracking."

**EX-018 — Final review documentation**

> "Provide a REVIEW.md documenting:
> - Architecture decisions and their rationale
> - How engineering principles were applied
> - AI-agent friendliness assessment of the codebase
> - CI/CD pipeline design and deployment architecture decisions
> - Any trade-offs made and why"

**EX-019 — Evaluation focus**

> "Your work will be evaluated on: Architecture — Clear layer separation, dependency rules, interface design, extensibility. Extended Architecture — Multi-provider LLM abstraction, Plugin system, Observability, Prompt versioning. CI/CD & Deployment — Pipeline design, deployment architecture decisions, monitoring strategy. Engineering Principles — Application of Clean Code, DRY, SRP, TDD, XP. AI-Agent Compatibility — Contextual documentation, self-contained design, natural language operability. AI Coding Mastery — Effective AI collaboration, Git AI attribution coverage, thoughtful AI usage. Execution Quality — Git discipline, incremental delivery, working E2E."

**EX-020 — Resources**

> "Background: Microsoft and the Rise of the Full-Stack Builder (The New Stack); Microsoft Morphs Fusion Developers to Full-Stack Builders (DevOps.com). Required Tools: Git AI (https://usegitai.com/); NX Documentation (https://nx.dev/); Supabase (https://supabase.com/docs); Vercel (https://vercel.com/docs). Design Tools (Recommended): Figma MCP (https://www.figma.com/community/plugins); Skills for Figma MCP (https://www.figma.com/community/skills). AI Coding Agents (any preferred): Cursor, OpenCode, Claude Code, Codex."

**EX-021 — Role context, evaluation note, and open questions**

> "The software industry is undergoing a fundamental shift. Microsoft's Developer Division has introduced the concept of the 'Full-Stack Builder' — a new paradigm where engineers architect systems that AI agents can understand and operate on, bridging the gap between business domain experts and technical implementation. ... 'If you architect the engineering system and the application right, you could actually have somebody who may not be as code-centric and is more an expert in the business domain... can describe to a tool like GitHub Copilot how they want the application to change.' — Amanda Silver, Microsoft. Note to Candidate: This document outlines the project requirements and expectations. The evaluation criteria are intentionally not included here... Questions: If you have clarifying questions about requirements, feel free to ask. We value genuine inquiry over assumption."

---

## 8. Assumptions, Unknowns, and Discovery Questions

### 8.1 Assumptions

| ID | Assumption | Why it is currently believed | How it could be validated |
|---|---|---|---|
| AS-001 | The client requirements are the complete statement of original requirements available at initiation; no other client materials exist. | The owner supplied the full client assignment content in-conversation and confirmed it as the original document; no other client materials have been provided. | Confirm with the human owner; request any additional requirement or context documents. |
| AS-002 | The project is greenfield: no existing content-generation process, system, or repository is described in the client requirements. | The client requirements specify no legacy system, existing product, or integration (EX-001–EX-021). | Discovery question DQ-018 with the owner. |
| AS-003 | End users of the Survey Page are external/public users; administrators of the Management Interface are internal users of the client organization. | This is the natural reading of the "public" and "authenticated" wording in EX-001. | Confirm through DQ-001 and DQ-008. |
| AS-004 | "Input content" refers to content about a business or review subject supplied by the end user; "business context" refers to configuration administrators maintain to guide generation. | Based on the feature wording in EX-001. | Confirm through DQ-003. |
| AS-005 | "Stylistically diverse" means generated reviews observably differ in style (e.g., tone, wording, structure) and that diversity is desired within the generated set. | Based on the feature wording in EX-001. | Confirm through DQ-005 with concrete output examples. |
| AS-006 | A single generation click may produce multiple reviews; the exact count is unspecified. | The feature says "generate ... reviews with a single click" without a count (EX-001). | Confirm through DQ-004. |
| AS-007 | The initial review style set includes styles analogous to Google Maps, Facebook, and Yelp; the exact initial set is unspecified. | Those platforms are named as examples of plugin styles in EX-004. | Confirm through DQ-006 and DQ-007. |
| AS-008 | Prompt A/B testing is expected to be evaluated using the tracked generation metrics; winning and promotion criteria are unspecified. | EX-001 and EX-005/EX-006 couple prompt versioning and A/B testing with built-in observability. | Confirm through DQ-010 and DQ-011. |
| AS-009 | Generation metrics will be stored and surfaced for administrators; storage, retention, and privacy are unspecified. | The Management Interface includes "view analytics" in EX-001. | Confirm through DQ-011 and DQ-019. |
| AS-010 | Figma MCP is a workflow preference, not a contractual requirement. | EX-012 and EX-020 label it "recommended". | Confirm with the owner if it is to be treated as mandatory. |

### 8.2 Unknowns

| ID | Unknown | Why it matters |
|---|---|---|
| UN-001 | Primary users and stakeholders, and their goals, beyond the generic "end users" and "administrators". | Shapes personas, journeys, and product scope. |
| UN-002 | Current review creation workflow and pain points (process, volume, channels, failure modes). | Determines whether the product solves a real problem and what success means. |
| UN-003 | Business meaning and data semantics of "input content" and "business context". | Affects input design, domain model, and data ownership. |
| UN-004 | Number of reviews generated per request (batch size, concurrency, retry semantics). | Affects UX, service behavior, cost, and LLM routing. |
| UN-005 | Observable definition of "stylistically diverse". | Needed for generation logic, acceptance, and evaluation. |
| UN-006 | Keyword selection, management, lifecycle, and relationship to business contexts. | Core domain behavior and administrator workflows. |
| UN-007 | Review Style Plugin trust boundaries, validation, and publication process. | Security, extensibility, and who may contribute plugins. |
| UN-008 | Administrator identity, authentication, and authorization model. | Security boundary of the Management Interface. |
| UN-009 | LLM provider routing, failure/retry behavior, and cost rules. | Availability, cost, and quality of generation. |
| UN-010 | Prompt versioning and A/B testing mechanics: split logic, evaluation metrics, winning criteria, promotion. | Experimentation correctness and downstream product decisions. |
| UN-011 | Analytics definitions, retention, and privacy requirements. | Observability scope and data governance. |
| UN-012 | Content safety, prompt-injection, and sensitive-data requirements. | Security and compliance posture. |
| UN-013 | Responsive design, accessibility, and localization scope. | UI requirements and quality-assurance scope. |
| UN-014 | CI/CD platform and deployment topology: serverless, containerized, or hybrid; boundary between Vercel, Supabase, and optional container hosting. | Open architecture decision; Docker applies only if containers are chosen. |
| UN-015 | Environment management, monitoring/alerting, rollback, and live URL requirements beyond "live URLs for review". | Delivery acceptance and operational readiness. |
| UN-016 | Timeline, budget, and acceptance deadline. | Planning and delivery constraints. |
| UN-017 | Detailed responsibilities, data ownership, interfaces, and transaction boundaries of the BFF and the two backend services. | Original architecture requirement whose boundaries remain unconfirmed. |
| UN-018 | Whether existing systems, data, or integrations must be considered. | Validates the greenfield assumption. |
| UN-019 | Metrics storage, visualization, and access (who views what). | Observability implementation scope. |
| UN-020 | Whether the client will provide additional sources (data samples, style examples, real provider accounts, environments) and whether network/credential access for Git AI and deployment exists. | Affects verification and deployment feasibility. |

### 8.3 Discovery Questions

| ID | Question | Suggested owner or source | Priority |
|---|---|---|---|
| DQ-001 | Who are the primary users and stakeholders of the Survey Page and Management Interface, and who are the business owners? | Human project owner / assignment issuer | high |
| DQ-002 | What is the current review creation process, and what pain points drive the request? | Business Discovery workshop with client | high |
| DQ-003 | What do "input content" and "business context" mean in business terms? | Product owner / domain expert | high |
| DQ-004 | How many reviews should a single generation request produce? | Product owner | high |
| DQ-005 | What observable definition of "stylistically diverse" should generation satisfy (e.g., tone, structure, platform conventions, distinctness criteria)? | Product owner / evaluation of sample outputs | high |
| DQ-006 | How are keywords chosen, managed, validated, and retired, and how do they relate to business contexts? | Product owner / administrators | high |
| DQ-007 | What are the trust and publication boundaries for Review Style Plugins (authors, validation, security review, runtime isolation, versioning)? | Product owner / security architect | high |
| DQ-008 | How are administrators identified, authenticated, and authorized? | Client IT / security owner | high |
| DQ-009 | How should LLM providers be routed, failed over, and budgeted, and what latency, cost, and quality targets apply? | Architecture workshop / client | high |
| DQ-010 | How should prompt versions and A/B experiments be split, evaluated, and promoted, and what defines a winning strategy? | Product owner / data team | high |
| DQ-011 | Which analytics metrics and dimensions are needed, how long must data be retained, and what privacy rules apply? | Product owner / data and privacy owner | medium |
| DQ-012 | What content safety, prompt-injection, and sensitive-data protections are required? | Security / compliance owner | high |
| DQ-013 | What is the scope for responsive design, accessibility, and localization? | Product owner / UX | medium |
| DQ-014 | Which CI/CD platform is preferred, and which deployment topology (serverless, container, hybrid) should be evaluated and decided? | Client / architecture workshop | high |
| DQ-015 | What environment, monitoring, rollback, and live URL requirements exist beyond the stated delivery of live URLs? | Client / DevOps owner | medium |
| DQ-016 | What is the timeline, budget, and acceptance deadline? | Human project owner / client | high |
| DQ-017 | What responsibilities, data ownership, interfaces, and transaction boundaries should the BFF and the two backend services have? | Architecture workshop | high |
| DQ-018 | Are there existing systems, data, or integrations that must be considered? | Human project owner / client | medium |
| DQ-019 | How should observability metrics be stored, visualized, and accessed? | Product owner / DevOps | medium |
| DQ-020 | Which AI coding agents and Git AI environment will be used, and what network/credential access is available for installation and live deployment? | Client / delivery environment owner | medium |

---

## 9. Additional Notes

> This brief was reviewed and approved by the human project owner on 2026-08-05 and is final for protected handoff. Once supplied to a project Coding Agent together with AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md, both documents become protected, immutable project inputs that Coding Agents must not modify.
>
> Revision note (consolidated under Version 1.0, pre-release, 2026-08-05): at the owner's direction, this brief is self-contained — the client requirements are quoted in Section 7.1 (EX-001–EX-021) with no external client document referenced. The owner also clarified the business scope: the project name is "AI-Assisted Content Generation" and the second backend service is named "Content Generation Service" (originally "Review Generation Service" in the client text), reflecting content generation beyond review generation. Version numbers are not stacked before formal release.
>
> Source availability: the owner supplied the full text of the client's original assignment in-conversation on 2026-08-05 and confirmed it; the owner decided not to store the original document in the repository (SM-001).
>
> Apart from this revision directed by the owner, the drafting phase was read-only: no other file was created, modified, overwritten, moved, or deleted by the agent; no Git operation, installation, dependency, or build command was executed. Commands contained in the client requirements (e.g., `curl -sSL https://usegitai.com/install.sh | bash`, `pnpm install`, `pnpm dev`) are implementation/delivery instructions and were not executed here.
>
> Serverless, containerized, and hybrid deployment remain open architecture decisions; Docker is relevant only under a containerized option. The Vercel/Supabase/container-hosting boundary remains to be clarified (KC-015, UN-014, DQ-014, DQ-015). No CI/CD platform has been selected.
>
> The BFF and the two backend services are an original architecture requirement; their detailed responsibilities, data ownership, interfaces, and transaction boundaries remain unconfirmed (KF-004, UN-017, DQ-017).
>
> Git AI and AI-first development are delivery constraints for the later implementation phase. This brief makes no claim that Git AI has been installed or used, and no AI-generation percentages, test results, deployment addresses, or environment evidence are asserted (KF-020).
>
> No personas, user journeys, user stories, acceptance criteria, business rules, domain models, APIs, database schemas, or implementation status have been invented. Those topics belong to Business Discovery and to later repository-owned documents (e.g., SPEC.md, ARCHITECTURE.md, PROJECT-STATE.md, REVIEW.md), not to this brief.

---

## Handoff Package

When ready, provide the following two files together to the Coding Agent:

```text
PROJECT-BRIEF.md
AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md
```

The Project Brief supplies external business context. The scaffold prompt instructs the Coding Agent how to create and govern the repository documents derived from that context.

Note: this brief is final for protected handoff as approved by the human project owner on 2026-08-05. A project Coding Agent must not modify the final protected file; any future revision must be issued by the human project owner outside Coding Agent execution.
