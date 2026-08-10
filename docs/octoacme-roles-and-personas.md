# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Additional Personas (proposed additions)

These roles commonly participate in delivery for cross-team work, releases, and operational needs. Adding them clarifies ownership and reduces handoff friction.

- Technical Program Manager (TPM)
  - Responsibilities: Coordinate cross-team timelines, manage complex dependencies, maintain program-level risk register, facilitate cross-functional runbooks for integrations.
  - Interactions: Works closely with PM (scheduling, dependency resolution), Product (alignment on priorities), Engineering Managers (capacity and delivery trade-offs), and Release Engineer (release coordination).

- Engineering Manager (EM)
  - Responsibilities: People management, capacity planning, technical debt prioritization, maintain engineering quality standards.
  - Interactions: Partners with PM for sprint commitments, supports Developers on delivery and reviews, escalates staffing or technical-blocker concerns to TPM/PM.

- UX Researcher / Designer
  - Responsibilities: Lead user research, produce design artifacts, validate assumptions with users, ensure usability acceptance criteria.
  - Interactions: Partners with Product Manager to define measurable outcomes, hands off designs to Developers, participates in acceptance reviews.

- Release Engineer / Platform Engineer
  - Responsibilities: Maintain CI/CD pipelines, author and verify release playbooks, automate rollout and rollback procedures, monitor deployments.
  - Interactions: Coordinates with PM for deployment windows, supports Developers and QA during release, notifies Support on post-release monitoring.

- Support Lead / Customer Operations
  - Responsibilities: Triage customer-facing issues, maintain runbooks for common incidents, surface patterns to the product team.
  - Interactions: Works with PM/Product and Engineering on incident triage, provides customer impact context for prioritization.

- Data Analyst / Insights Partner
  - Responsibilities: Define event instrumentation needs, produce dashboards for success metrics, validate experiments and outcomes.
  - Interactions: Works with Product to define measurable success criteria, with Developers on instrumentation, and with PM on reporting cadence.

Include short examples of responsibilities and a one-line interaction map for each persona to make the roles actionable.
