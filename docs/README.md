# OctoAcme Project Management Docs

## Overview

OctoAcme follows a structured, iterative project management approach focused on customer value, clear ownership, and data-informed decisions. Our processes enable teams to deliver reliable, high-quality software while maintaining transparency across all stakeholders.

## OctoAcme Project Management Approach

OctoAcme operates with a comprehensive five-phase project lifecycle that emphasizes customer value, iterative delivery, and clear ownership. Projects begin with **Initiation**, where a lightweight One-pager validates business need, identifies stakeholders, and establishes success metrics before moving forward. This decision gate ensures alignment and resource availability before committing to planning. Once approved, projects move into **Planning**, where work is broken into shippable increments, prioritized with acceptance criteria, and mapped to milestones with clear dependencies documented in a Risk Register. Throughout **Execution**, the team uses GitHub Projects for workflow tracking (Backlog → Ready → In Progress → In Review → QA → Done), maintains a daily standup rhythm, and conducts weekly delivery syncs. Finally, **Release & Deployment** follows a standardized checklist with smoke tests and rollback plans, followed by a **Retrospective** to capture learnings and drive continuous improvement.

Three primary personas drive OctoAcme projects: **Product Managers** own the vision, prioritize the backlog, and measure outcomes through data-driven decisions; **Project Managers** coordinate delivery, manage schedules, risks, and stakeholder communications; and **Developers** implement features, write tests, and collaborate on design and technical risk mitigation. Communication is intentional and layered—daily standups focus on progress and blockers, weekly PM-PdM syncs align strategy, twice-weekly team standups track delivery, and monthly stakeholder updates provide transparency. A three-level escalation path (team → PM/Product Lead → Sponsor) ensures risks and dependencies surface quickly, while role-specific communication templates (status updates, incident reports) keep everyone informed.

Quality is built into every phase through a comprehensive Definition of Done that includes unit tests, integration tests, end-to-end smoke tests, CI automation (tests, linting, security scanning), and manual QA when needed. The Risk Register—maintained with ID, Description, Impact, Likelihood, Owner, and Mitigation Plan—is reviewed weekly and escalated as needed. Small, focused PRs (≤400 lines when possible) with clear issue links and acceptance criteria reduce review friction and catch problems early. A blameless retrospective culture encourages teams to identify process gaps and convert action items into prioritized backlog work, ensuring that improvements compound over time.

## Core Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named PM and Product Lead
- **Data-informed**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## Project Lifecycle & Process Docs

### 1. Initiation Phase

📄 **[OctoAcme — Project Initiation Guide](./octoacme-project-initiation.md)**

Validate business need, align stakeholders, and create a lightweight plan. Use this when a new project idea is ready to explore.

### 2. Planning Phase

📄 **[OctoAcme — Project Planning](./octoacme-project-planning.md)**

Turn an approved initiative into an actionable plan and backlog for delivery.

### 3. Execution Phase

📄 **[OctoAcme — Execution & Tracking](./octoacme-execution-and-tracking.md)**

Manage day-to-day execution, track progress, and maintain quality standards.

### 4. Release Phase

📄 **[OctoAcme — Release & Deployment Guide](./octoacme-release-and-deployment.md)**

Standardize how features ship to production to reduce risk and improve observability.

### 5. Close-out Phase

📄 **[OctoAcme — Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)**

Capture learnings and convert them into actionable improvements.

## Cross-cutting Guidance

📄 **[OctoAcme Project Management Overview](./octoacme-project-management-overview.md)**

Concise introduction to OctoAcme's approach, roles, and key artifacts for all projects.

📄 **[OctoAcme — Risk Management & Communication](./octoacme-risks-and-communication.md)**

Identify, manage, and communicate risks and dependencies throughout the lifecycle.

📄 **[OctoAcme Personas](./octoacme-roles-and-personas.md)**

Defines typical roles (Product Managers, Project Managers, Developers) and their responsibilities.

## Quick Reference

| Phase | Document | When to Use |
|-------|----------|-------------|
| Initiation | Project Initiation | New project ideas ready to explore |
| Planning | Project Planning | After approval to move forward |
| Execution | Execution & Tracking | During active development |
| Release | Release & Deployment | When ready to ship to production |
| Close-out | Retrospective | After sprint, release, or milestone |
| Throughout | Risk & Communication | All phases - identify and manage risks |
| Reference | Roles & Personas | Understand team responsibilities |

## Using These Docs

- Keep project charters updated in your project repo
- Add process-specific docs to `.copilot/` if using Copilot Spaces
- Reference acceptance criteria and definitions of done from Planning phase
- Update risk registers during weekly syncs (per Risk Management guide)
- Use templates and checklists from each phase document to standardize project execution
