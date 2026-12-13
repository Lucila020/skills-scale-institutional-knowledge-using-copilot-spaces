# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

Roles may be combined on smaller projects, but teams should assign clear ownership for each responsibility and handoff. Adding a persona does not automatically transfer accountability from existing roles; teams should agree on decision owners and escalation paths during planning.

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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or delivery facilitators help the team collaborate effectively, improve its delivery practices, and address impediments. This facilitation role supports, rather than replaces, the Project Manager's responsibility for overall plans, risks, and stakeholder coordination.

### Responsibilities
- Facilitate team ceremonies and keep them focused on their purpose
- Help surface and resolve team-level blockers, escalating cross-team impediments when needed
- Coach the team on agreed working practices and continuous improvement
- Make workflow issues visible and support sustainable delivery

### Goals
- Enable effective collaboration and predictable flow of work
- Resolve impediments promptly and strengthen the team's ability to improve

### Typical Communication
- Standups, planning sessions, reviews, and retrospectives
- Ongoing coordination with the Project Manager about blockers and dependencies
- Working agreements and improvement actions with the delivery team

### Interactions with Existing Roles
- **Project Manager:** share delivery risks and dependencies; coordinate facilitation without duplicating project planning or stakeholder reporting.
- **Developers:** help make blockers visible, support team problem-solving, and improve workflow.
- **Product Manager:** clarify backlog readiness and surface process issues affecting prioritization or delivery.

---

## UX Designers / User Experience Researchers

### Role Summary
UX designers and researchers represent user needs through research, interaction design, and usability evaluation, helping the team build useful and accessible experiences.

### Responsibilities
- Plan or conduct appropriate user research and synthesize findings
- Create and validate user flows, prototypes, and interaction designs
- Identify usability and accessibility considerations and capture design decisions
- Collaborate on acceptance criteria that reflect user needs

### Goals
- Help deliver an understandable, usable, and accessible product experience
- Reduce uncertainty about user needs before and during implementation

### Typical Communication
- Research readouts and design reviews
- Prototypes, design specifications, and usability findings
- Collaboration during discovery, backlog refinement, and acceptance reviews

### Interactions with Existing Roles
- **Product Manager:** use research and user needs to shape outcomes, scope, and priorities.
- **Developers:** review feasibility, clarify design behavior, and agree on implementation details.
- **QA/Testing:** identify usability and accessibility scenarios to include in validation.
- **Stakeholders:** gather relevant domain input and share findings while keeping user evidence visible.

---

## Technical Leads / Architects

### Role Summary
Technical Leads or Architects guide technical design and integration, helping the team make maintainable choices and identify technical risks and dependencies early.

### Responsibilities
- Guide architecture and technical design decisions, recording important rationale
- Identify integration points, technical dependencies, and maintainability risks
- Support Developers with design reviews and technical problem-solving
- Raise technical trade-offs and options for timely decisions

### Goals
- Enable a secure, reliable, and maintainable solution
- Reduce avoidable technical uncertainty and integration risk

### Typical Communication
- Design proposals and architecture decision records
- Technical planning, code reviews, and integration discussions
- Risk and dependency updates with project and product leads

### Interactions with Existing Roles
- **Developers:** provide technical guidance and enable shared understanding of designs and standards.
- **Product Manager:** explain technical options and trade-offs that affect outcomes, scope, or sequencing.
- **Project Manager:** communicate technical dependencies, risks, and estimates that affect plans and timelines.
- **QA/Testing:** align on testability, integration coverage, and technical quality expectations.

---

## Release Managers / Release Coordinators

### Role Summary
Release Managers or coordinators organize release readiness and execution, ensuring that owners, timing, verification, and communications are agreed before deployment.

### Responsibilities
- Coordinate release scope, readiness checks, and deployment timing
- Confirm that required approvals, release notes, smoke tests, and rollback or mitigation plans are prepared
- Coordinate deployment verification and communicate release status
- Track release issues and follow-ups to an owner

### Goals
- Deliver releases in a controlled and observable way
- Make release decisions, status, and next steps clear to the team and stakeholders

### Typical Communication
- Release checklists and readiness reviews
- Deployment schedules and status updates
- Release notes and post-deployment follow-up

### Interactions with Existing Roles
- **Project Manager:** align release timing, dependencies, risks, and stakeholder communications.
- **Developers:** coordinate deployment steps, technical readiness, and issue response.
- **QA/Testing:** confirm test completion, smoke-test coverage, and outstanding quality risks.
- **Stakeholders:** communicate release impact, timing, and verified status.

---

## Support / Operations / Reliability Leads

### Role Summary
Support, operations, or reliability leads prepare teams to operate and support delivered services, bringing production needs and feedback into project work.

### Responsibilities
- Identify operational readiness needs, including monitoring, alerting, runbooks, and support handoffs
- Contribute to reliability planning and incident response preparation
- Share relevant production issues and user feedback with the delivery team
- Coordinate operational follow-up and lessons learned after incidents or releases

### Goals
- Make services supportable and resilient in production
- Shorten detection, response, and recovery time when issues occur

### Typical Communication
- Operational readiness reviews and runbooks
- Incident and service-health updates
- Feedback and follow-up actions in planning and retrospectives

### Interactions with Existing Roles
- **Developers and Technical Leads:** agree on observability, reliability requirements, operational handoffs, and remediation.
- **QA/Testing:** include operational scenarios and failure recovery in validation where appropriate.
- **Project Manager:** surface operational dependencies and risks, and coordinate incident or readiness communications.
- **Stakeholders:** communicate service impact and status through agreed channels.

---

## Security / Compliance Leads

### Role Summary
Security or compliance leads help teams identify applicable obligations, assess risk, and validate that appropriate controls and evidence are addressed.

### Responsibilities
- Clarify relevant security, privacy, and compliance requirements with the team
- Support risk assessment and recommend proportionate controls or reviews
- Coordinate security validation, audit evidence, and remediation follow-up
- Escalate significant risks or incidents through the established process

### Goals
- Address security and compliance risks early and consistently
- Make required controls, approvals, and evidence clear to delivery teams

### Typical Communication
- Risk assessments and security or compliance reviews
- Requirements and control guidance during planning and design
- Findings, remediation tracking, and incident escalation

### Interactions with Existing Roles
- **Technical Leads and Developers:** incorporate security and compliance requirements into design, implementation, and remediation.
- **QA/Testing:** agree on relevant security checks and validation evidence.
- **Project Manager:** communicate review dependencies, risks, approvals, and escalation needs that affect the plan.
- **Product Manager and Stakeholders:** clarify user, business, and regulatory constraints and communicate material risks.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams may combine roles when appropriate, but should name an owner for each responsibility and preserve clear decision and escalation paths.
