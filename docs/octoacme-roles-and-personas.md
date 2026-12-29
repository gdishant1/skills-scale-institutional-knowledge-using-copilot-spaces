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

## Release Managers

### Role Summary
Release Managers coordinate release readiness, deployment activities, rollback planning, and stakeholder communication. They provide a clear point of accountability from final validation through production verification.

### Responsibilities
- Maintain the release plan and deployment window
- Confirm that acceptance criteria, CI checks, and security scans are complete
- Coordinate staging deployment, smoke tests, and production rollout
- Document rollback or mitigation steps and trigger them when needed
- Publish release notes and communicate launch status to stakeholders

### Goals
- Reduce deployment risk and release-related rework
- Ensure every release has a tested, communicated rollback plan
- Provide consistent release visibility from planning through verification

### Typical Communication
- Release readiness reviews with Project Managers and QA/Testing
- Deployment coordination with **Developers** and **Site Reliability / Operations Leads**
- Release announcements and post-deployment updates for stakeholders

### Interactions with Existing Roles
- Works with **Project Managers** to align the release plan with milestones and dependencies.
- Works with **Developers** to confirm release candidates, migration steps, and mitigation options.
- Works with **Product Managers** to communicate scope, timing, and customer impact.
- Coordinates with **QA/Testing** on smoke tests and acceptance evidence.

---

## UX/Design Leads

### Role Summary
UX/Design Leads own the user experience direction and ensure that proposed solutions are usable, accessible, and consistent with customer needs.

### Responsibilities
- Translate customer needs and product goals into interaction designs
- Review usability risks and proposed trade-offs
- Define accessibility and design-quality expectations
- Support implementation reviews and validate delivered experiences

### Goals
- Improve usability and accessibility
- Keep the product experience consistent across workflows
- Resolve design and implementation gaps early

### Typical Communication
- Design reviews and usability sessions
- Design specifications and implementation feedback
- Accessibility and acceptance-criteria reviews

### Interactions with Existing Roles
- Partners with **Product Managers** to clarify user needs, outcomes, and prioritization.
- Collaborates with **Developers** on feasibility, implementation details, and technical constraints.
- Works with **Project Managers** to estimate design work and identify usability dependencies.
- Supports **QA/Testing** by making experience expectations and acceptance criteria explicit.

---

## Delivery Leads / Scrum Masters

### Role Summary
Delivery Leads or Scrum Masters improve team flow, facilitate delivery ceremonies, and help the team identify and remove impediments.

### Responsibilities
- Facilitate planning, standups, retrospectives, and delivery reviews
- Track team-level blockers and follow through on impediment resolution
- Support sustainable capacity planning and work-in-progress limits
- Surface process improvements and ensure action items are owned

### Goals
- Improve predictability and reduce avoidable delivery interruptions
- Maintain a healthy, psychologically safe team environment
- Turn retrospective findings into measurable improvements

### Typical Communication
- Daily standups and sprint or milestone planning
- Delivery-sync updates and retrospective facilitation
- Impediment escalation and process improvement reviews

### Interactions with Existing Roles
- Supports **Project Managers** by keeping dependencies, blockers, and team progress visible.
- Helps **Developers** and **QA/Testing** maintain a clear, achievable workflow.
- Works with **Product Managers** to protect focus and clarify backlog readiness.
- Escalates unresolved delivery risks to the appropriate Project Manager or stakeholder.

---

## Site Reliability / Operations Leads

### Role Summary
Site Reliability or Operations Leads ensure that systems are observable, supportable, and ready to operate safely in production.

### Responsibilities
- Define service-level expectations, monitoring, and alerting needs
- Review operational readiness and capacity risks
- Coordinate incident response and on-call ownership
- Validate rollback, recovery, and support procedures

### Goals
- Improve availability and reduce operational toil
- Make failures detectable and recoverable
- Ensure services are supportable after release

### Typical Communication
- Operational readiness reviews
- Incident triage and post-incident retrospectives
- Service-level and observability planning

### Interactions with Existing Roles
- Works with **Developers** on telemetry, reliability requirements, and resilient implementation.
- Partners with **Release Managers** on deployment verification and rollback readiness.
- Advises **Project Managers** on operational risk and production dependencies.
- Coordinates with **Product Managers** on service-level priorities and customer impact.

---

## Security / Compliance Leads

### Role Summary
Security or Compliance Leads define and review security and regulatory requirements, helping the team manage risk throughout delivery.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review architecture and implementation for security risks
- Coordinate required security testing and remediation
- Advise on incident handling and evidence for audits

### Goals
- Reduce security and compliance exposure
- Make control and remediation ownership explicit
- Integrate risk review without blocking safe delivery

### Typical Communication
- Security and architecture reviews
- Risk assessments and remediation tracking
- Incident and compliance-readiness coordination

### Interactions with Existing Roles
- Works with **Developers** to translate requirements into secure implementation and remediation plans.
- Advises **Product Managers** on risk trade-offs and required scope.
- Coordinates with **Project Managers** on security dependencies and target dates.
- Partners with **Release Managers** and **Site Reliability / Operations Leads** on production controls and incident response.

---

## Data / Analytics Leads

### Role Summary
Data or Analytics Leads define measurement plans and ensure that project outcomes can be observed through reliable data.

### Responsibilities
- Define success metrics and instrumentation requirements
- Review data quality and measurement limitations
- Create dashboards and outcome reports
- Help teams interpret experiment and adoption results

### Goals
- Enable evidence-based decisions
- Ensure success metrics are measurable and trustworthy
- Reduce ambiguity in reporting project impact

### Typical Communication
- Metrics planning and experiment reviews
- Dashboard and reporting updates
- Data-quality and outcome-analysis discussions

### Interactions with Existing Roles
- Partners with **Product Managers** to define success measures and validate outcomes.
- Works with **Developers** to specify telemetry and event quality.
- Supports **Project Managers** with objective progress and outcome reporting.
- Shares findings with stakeholders to inform decisions and follow-up work.

---

## Customer Support / Success Leads

### Role Summary
Customer Support or Success Leads represent customer impact, readiness, and feedback across the project lifecycle.

### Responsibilities
- Communicate customer needs and recurring issues
- Prepare support processes and known-issue guidance
- Coordinate launch communications and enablement
- Feed customer feedback into prioritization and improvement

### Goals
- Reduce avoidable customer friction
- Improve support readiness before and after release
- Ensure real customer outcomes inform the backlog

### Typical Communication
- Launch-readiness and customer-impact reviews
- Support playbooks and known-issue updates
- Customer feedback summaries and escalation reviews

### Interactions with Existing Roles
- Partners with **Product Managers** to prioritize customer feedback and validate impact.
- Works with **Release Managers** on launch communications and support readiness.
- Provides **Developers** and **Project Managers** with reproducible feedback and issue context.
- Coordinates with stakeholders to communicate significant customer or support risks.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

