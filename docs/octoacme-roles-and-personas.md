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

## Business Analysts

### Role Summary
Business Analysts clarify business needs and translate them into requirements the delivery team can understand and validate.

### Responsibilities
- Elicit and document business requirements, workflows, and constraints
- Break down stakeholder needs into clear requirements and acceptance criteria
- Validate that proposed solutions address the intended business need
- Identify requirement gaps, assumptions, and dependencies

### Goals
- Reduce ambiguity and prevent avoidable rework
- Keep requirements traceable to business outcomes
- Help stakeholders and delivery teams reach a shared understanding

### Typical Communication
- Work with Product Managers to refine requirements and align them to priorities and outcomes
- Work with Developers and QA/Testing to clarify feasibility, acceptance criteria, and expected behavior
- Coordinate with Project Managers on scope, dependencies, and requirement-related risks
- Confirm needs and decisions with stakeholders

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators help teams use agreed working practices, improve delivery flow, and resolve team-level impediments. They facilitate the team's process rather than own project scope or schedule.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help identify and remove impediments or raise them to the appropriate owner
- Support healthy team collaboration and adherence to working agreements
- Surface flow issues and continuous-improvement opportunities

### Goals
- Help the team deliver predictably and sustainably
- Make blockers and process issues visible early
- Encourage continuous improvement and shared ownership

### Typical Communication
- Coordinate with Project Managers on blockers, dependencies, and delivery risks while keeping ownership of project plans with the Project Manager
- Partner with Product Managers on backlog readiness and sprint or iteration goals
- Work with Developers and QA/Testing to improve collaboration and delivery flow
- Bring retrospective themes and process improvements to the team

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and the activities needed to deploy changes safely and communicate their impact.

### Responsibilities
- Coordinate release scope, readiness checks, approvals, and deployment timing
- Confirm rollback or mitigation plans and release notes are prepared
- Track release dependencies and readiness concerns through deployment
- Coordinate post-deployment verification and release communications

### Goals
- Make releases predictable, observable, and recoverable
- Ensure required quality and operational checks are complete before release
- Keep teams and stakeholders informed about release status and impact

### Typical Communication
- Coordinate with Developers and QA/Testing on acceptance criteria, CI results, smoke tests, and unresolved issues
- Align release timing, dependencies, and stakeholder updates with Project Managers and Product Managers
- Work with DevOps / Platform Engineers and Support / Customer Success Representatives on deployment readiness and customer impact
- Escalate readiness gaps to the accountable project or technical owner

---

## DevOps / Platform Engineers

### Role Summary
DevOps / Platform Engineers provide and operate the infrastructure, environments, and automation that support building, testing, deploying, and observing software.

### Responsibilities
- Maintain CI/CD pipelines, development and test environments, and deployment automation
- Provide infrastructure and operational tooling that supports reliable delivery
- Improve observability, availability, and recovery capabilities
- Apply platform guardrails and coordinate technical operational risks

### Goals
- Make delivery environments reliable and repeatable
- Reduce manual deployment effort and operational surprises
- Help teams detect and recover from service issues

### Typical Communication
- Partner with Developers on build, deployment, and observability needs
- Coordinate with QA/Testing on stable test environments and release verification
- Work with Release Managers on deployment plans and recovery procedures
- Collaborate with Security / Risk Owners on platform controls and security mitigations, and inform Project Managers of delivery dependencies or risks

---

## UX / Design Leads

### Role Summary
UX / Design Leads guide user research and experience design so that solutions are usable, accessible, and aligned with customer needs.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create and validate user journeys, interaction designs, and prototypes
- Incorporate usability and accessibility considerations into designs
- Define design guidance and support implementation review

### Goals
- Ensure solutions address user needs and are usable and accessible
- Identify experience risks before implementation is complete
- Help teams make evidence-informed design decisions

### Typical Communication
- Partner with Product Managers on problem definition, user outcomes, and success measures
- Collaborate with Business Analysts and stakeholders to understand workflows and requirements
- Work with Developers on feasibility and implementation details
- Coordinate with QA/Testing on usability and accessibility acceptance criteria

---

## Security / Risk Owners

### Role Summary
Security / Risk Owners provide focused security expertise and coordinate assessment and mitigation of security risks. They complement, rather than replace, the Project Manager's responsibility for maintaining the overall project risk register.

### Responsibilities
- Define security requirements and advise on applicable security controls
- Assess security threats and risks and recommend proportionate mitigations
- Review sensitive designs or changes and track security findings to resolution
- Support security incident triage and coordinate escalation to Security responders

### Goals
- Identify and address security risks early in the project lifecycle
- Make security responsibilities and mitigations visible and actionable
- Help teams meet security expectations without delaying discovery of concerns

### Typical Communication
- Advise Developers and DevOps / Platform Engineers on secure implementation and platform controls
- Coordinate with QA/Testing on security testing and verification of mitigations
- Share security risks, owners, and mitigation status with Project Managers for project tracking and escalation
- Work with Product Managers and stakeholders to clarify security requirements and communicate material trade-offs

---

## Support / Customer Success Representatives

### Role Summary
Support / Customer Success Representatives bring customer feedback and operational support needs into project planning, release, and follow-up.

### Responsibilities
- Share recurring customer feedback, support trends, and known customer needs
- Identify support readiness, training, and documentation requirements
- Prepare or coordinate customer-facing support guidance for releases
- Triage post-release customer reports and route issues to the appropriate team

### Goals
- Help teams account for customer and support impact before launch
- Improve customer adoption and time to resolution
- Ensure support teams have accurate, timely information about changes and known issues

### Typical Communication
- Provide customer insights to Product Managers and stakeholders to inform priorities and outcomes
- Coordinate with Project Managers on rollout communications, readiness, and customer-impacting risks
- Work with Release Managers on release notes, known issues, and launch timing
- Partner with QA/Testing on issue reproduction and with Developers on triage and resolution

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

