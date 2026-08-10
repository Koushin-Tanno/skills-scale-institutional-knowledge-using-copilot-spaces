# OctoAcme Project Management Process Documentation

## Overview

OctoAcme uses a structured, iterative project management approach that emphasizes customer value, clear ownership, and data-informed decisions. All projects follow a consistent lifecycle from initiation through retrospective, enabling teams to deliver reliable, measurable outcomes while maintaining organizational alignment and psychological safety.

## Project Lifecycle

1. **Initiation**: Validate business need, confirm stakeholders, and create a lightweight one-pager
2. **Planning**: Break work into shippable increments, define acceptance criteria, and identify dependencies
3. **Execution**: Build, test, review, and iterate with daily standups and regular demos
4. **Release**: Deploy to production with pre-release checks, smoke tests, and rollback plans
5. **Close & Retrospective**: Capture learnings and convert them into continuous improvements

## Core Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named Project Manager and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## Project Management Processes Summary

OctoAcme operates a comprehensive, lifecycle-based project management framework designed to deliver customer value through clear ownership, iterative delivery, and data-informed decision-making. The organization follows five core phases: **Initiation** (validating business need and stakeholder alignment via a Project One-pager), **Planning** (breaking work into shippable increments with acceptance criteria and risk identification), **Execution** (daily standups, sprint iterations, and continuous quality checks), **Release** (standardized deployment with pre-release verification and rollback plans), and **Close & Retrospective** (capturing learnings and driving continuous improvement). This structured approach is supported by lightweight but rigorous artifact management, with key documents including project charters, risk registers, and release notes maintained as single sources of truth.

The organizational structure centers on three core roles with clear accountability: **Project Managers** coordinate delivery activities, manage schedules, risks, and cross-team dependencies; **Product Managers** define what should be built, prioritize the backlog, and measure outcomes against success metrics; and **Developers** implement features while contributing to design, estimation, and risk identification. QA/Testing validates acceptance criteria, and Stakeholders provide inputs and approvals. This role clarity ensures that decision-making and execution responsibilities are transparent, reducing ambiguity and bottlenecks.

Communication at OctoAcme follows a disciplined cadence with multiple tiers to match urgency and scale. The team conducts daily standups (15 minutes focused on progress and blockers), weekly syncs between PM and Product Manager, twice-weekly delivery standups, and monthly stakeholder updates. Risk escalation follows a three-level path: team-level triage in standups, PM escalation to Product Lead and dependent teams, and sponsor-level escalation for business-impacting issues. This multi-layered approach ensures that blockers surface quickly and that stakeholder confidence remains high through transparent, regular status reporting.

Quality and delivery excellence are embedded throughout OctoAcme's execution model. Teams maintain small PRs (≤400 lines when possible), require at least one approval before merging, and enforce automated CI testing and linting before review. Work items include clear acceptance criteria and a documented Definition of Done, with unit tests, integration tests, and end-to-end smoke tests for critical flows. Metrics—including velocity, burndown, and customer success signals—are tracked and reviewed regularly, while retrospectives after each sprint or milestone convert learnings into actionable improvements, fostering a culture of psychological safety and continuous iteration.

## Process Documentation Index

| Document | Purpose | When to Use |
|----------|---------|-------------|
| [Project Management Overview](./octoacme-project-management-overview.md) | Introduction to OctoAcme roles, principles, and lifecycle | Start here for an overview of the entire approach |
| [Project Initiation Guide](./octoacme-project-initiation.md) | Steps to validate and authorize new work | When a new project idea is ready to explore |
| [Project Planning](./octoacme-project-planning.md) | Turn an approved initiative into an actionable plan | After initiation approval, before execution |
| [Execution & Tracking](./octoacme-execution-and-tracking.md) | Day-to-day execution and progress tracking | During the delivery phase |
| [Risk Management & Communication](./octoacme-risks-and-communication.md) | Identify, manage, and communicate risks | Throughout the project lifecycle |
| [Release & Deployment Guide](./octoacme-release-and-deployment.md) | Standardize release and deployment processes | Before moving code to production |
| [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | Capture learnings and improve processes | After each sprint, release, or milestone |
| [Roles and Personas](./octoacme-roles-and-personas.md) | Definitions of core roles and responsibilities | When clarifying team member responsibilities |

## Quick Start

- **For new team members**: Read the Project Management Overview, then dive into documents relevant to your role
- **For project kick-off**: Use Project Initiation Guide and Project Planning
- **For ongoing delivery**: Reference Execution & Tracking and Risk Management & Communication
- **For release**: Use Release & Deployment Guide and prepare for Retrospective & Continuous Improvement

## How to Use These Docs

- Keep the Project Charter updated in your project repo
- Add process-specific docs to `.copilot/` if you want Copilot Spaces to use them as context
- Reference these guides during project kickoffs, planning sessions, and retrospectives
- Contribute improvements and updates through the [Process Doc Update issue template](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)
