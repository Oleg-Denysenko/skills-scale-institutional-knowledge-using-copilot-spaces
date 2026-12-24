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

## Release Manager

### Role Summary
Release Managers coordinate release readiness, deployment activities, rollback planning, and release communications. They provide a clear owner for the final stages of delivery.

### Responsibilities
- Confirm that acceptance criteria, tests, release notes, and rollback plans are complete
- Coordinate deployment windows, staged rollout, and post-deployment verification
- Facilitate go/no-go decisions and communicate release status
- Track release dependencies and operational risks

### Goals
- Deliver releases predictably with minimal disruption
- Ensure rollback and mitigation plans are available before deployment
- Keep delivery, operations, and stakeholders aligned on release readiness

### Typical Communication
- Pre-release readiness reviews
- Deployment plans and go/no-go updates
- Release announcements and post-deployment summaries

### Interactions with Existing Roles
- Works with Developers and QA/Test Leads on verification and defect readiness.
- Coordinates schedules and risks with Project Managers.
- Shares release plans and outcomes with Product Managers and Support/Customer Success Representatives.

---

## QA/Test Lead

### Role Summary
QA/Test Leads define and coordinate the quality strategy used to verify that solutions meet acceptance criteria and release quality gates.

### Responsibilities
- Define test scope, methods, environments, and entry and exit criteria
- Coordinate unit, integration, end-to-end, and manual test coverage
- Prioritize defects and assess quality risk
- Confirm that acceptance criteria and the definition of done are testable

### Goals
- Prevent defects from reaching production
- Provide clear, repeatable evidence of quality
- Reduce rework through early test and acceptance planning

### Typical Communication
- Test planning and defect triage
- Quality-readiness reports
- Sprint reviews and release go/no-go discussions

### Interactions with Existing Roles
- Partners with Developers on testability and defect resolution.
- Clarifies acceptance criteria with Product Managers.
- Communicates test schedules and blockers to Project Managers.
- Coordinates release verification with Release Managers.

---

## Operations/On-call Owner

### Role Summary
Operations/On-call Owners represent operational readiness, production monitoring, incident response, and support after a release.

### Responsibilities
- Confirm monitoring, alerting, logging, and capacity are ready
- Provide incident response and coordinate operational mitigations
- Maintain runbooks and post-incident follow-up actions
- Assess operational risk and availability requirements

### Goals
- Detect and resolve production issues quickly
- Maintain reliable and observable services
- Turn incidents into durable improvements

### Typical Communication
- Operational readiness reviews
- Incident channels and status updates
- Post-incident retrospectives and runbook updates

### Interactions with Existing Roles
- Works with Developers and Technical Leads on observability and diagnostics.
- Coordinates rollback and deployment readiness with Release Managers.
- Raises operational dependencies and escalations to Project Managers.
- Provides production impact information to Product Managers and stakeholders.

---

## Security Lead

### Role Summary
Security Leads provide security direction and confirm that relevant security requirements, reviews, and controls are addressed.

### Responsibilities
- Identify security requirements and potential threats
- Coordinate security reviews and remediation
- Confirm required security scans and evidence are complete
- Advise on risk acceptance and escalation

### Goals
- Reduce security exposure across the delivery lifecycle
- Make security decisions and responsibilities explicit
- Resolve security findings before they affect release quality

### Typical Communication
- Threat and security risk reviews
- Security findings and remediation plans
- Release readiness and incident escalations

### Interactions with Existing Roles
- Works with Technical Leads and Developers on secure design and implementation.
- Coordinates security validation with QA/Test Leads.
- Raises unresolved risk and release dependencies to Project Managers and Release Managers.
- Provides security context to Product Managers for trade-off decisions.

---

## Technical Lead/Architect

### Role Summary
Technical Leads or Architects establish technical direction, identify integration and maintainability risks, and help the team make consistent implementation decisions.

### Responsibilities
- Review architecture and cross-component dependencies
- Identify technical risks and propose mitigations
- Promote standards for maintainability, testability, and operability
- Support estimates and technical trade-off decisions

### Goals
- Deliver technically coherent and maintainable solutions
- Resolve cross-team dependencies early
- Balance delivery speed with long-term sustainability

### Typical Communication
- Technical design and architecture reviews
- Dependency and estimation discussions
- Developer guidance and cross-team coordination

### Interactions with Existing Roles
- Collaborates with Developers on design and implementation.
- Advises Product Managers on feasibility and technical trade-offs.
- Communicates technical dependencies and risk to Project Managers.
- Partners with Security Leads, QA/Test Leads, and Operations/On-call Owners on non-functional requirements.

---

## Support/Customer Success Representative

### Role Summary
Support and Customer Success Representatives represent customer impact, readiness for customer-facing changes, and feedback from support channels.

### Responsibilities
- Document customer impact, known issues, and support readiness needs
- Review proposed messaging and release documentation
- Route recurring customer feedback to Product Managers
- Help coordinate customer communications and issue triage

### Goals
- Reduce customer disruption from releases
- Ensure support teams can assist customers effectively
- Improve prioritization with direct customer insight

### Typical Communication
- Readiness reviews and customer-impact summaries
- Release and incident updates
- Customer feedback and support trend reports

### Interactions with Existing Roles
- Advises Product Managers on customer needs and prioritization.
- Provides issue context to Developers and Technical Leads.
- Works with Release Managers on announcements and known-issue communication.
- Shares stakeholder and customer updates with Project Managers.

---

## Data/Analytics Lead

### Role Summary
Data and Analytics Leads define measurement approaches, validate success metrics, and assess whether delivered outcomes match expectations.

### Responsibilities
- Define metrics and measurement plans for project outcomes
- Verify that required instrumentation and data quality are available
- Analyze adoption, performance, and business impact
- Recommend metric-based follow-up actions

### Goals
- Make project outcomes measurable and evidence-based
- Improve decisions through reliable data
- Identify follow-up opportunities after delivery

### Typical Communication
- Metric and instrumentation reviews
- Outcome dashboards and analysis summaries
- Retrospective and roadmap updates

### Interactions with Existing Roles
- Works with Product Managers to translate goals into measurable hypotheses.
- Coordinates event and telemetry implementation with Developers.
- Helps Project Managers track outcome milestones and reporting.
- Shares findings with stakeholders and Support/Customer Success Representatives.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

