# Self-Learning Activity: Agile & DevOps Practices, Project Management Tools, and Requirement Engineering in Software Development

*A self-learning exploration of Agile-DevOps synergy, project management tooling, and requirement traceability practices.*

---

## 1. What is DevOps

According to AWS, DevOps combines cultural philosophies, practices, and tools that increase an organization's ability to deliver applications and services at high velocity, letting them evolve products faster than teams using traditional development and infrastructure processes. Under this model, development and operations teams stop working in silos — sometimes merging into one team whose engineers work across the full application lifecycle rather than a single function. When security is folded into that same integrated team, it's typically called **DevSecOps**.

AWS lists the core benefits as:

- **Speed** — innovate and adapt faster
- **Rapid Delivery** — more frequent releases
- **Reliability** — consistent, tested updates
- **Scale** — manage infrastructure and processes efficiently
- **Improved Collaboration** — shared ownership between teams
- **Security** — compliance built in via automation, not bolted on

These are achieved through practices like continuous integration, continuous delivery, microservices, infrastructure as code, and monitoring/logging.

---

## 2. Agile vs DevOps

| Dimension | Agile | DevOps |
|---|---|---|
| Primary focus | Iterative software development (sprints, backlog, user stories) | End-to-end delivery pipeline — CI/CD, automation, operations |
| Goal | Deliver working software quickly, adapt to change | Frequent, reliable deployments with stability |
| Team | Devs, product owner, Scrum master | Dev + Ops + QA + Security, shared ownership |
| Feedback loop | End of sprint (days–weeks) | Real-time via automated tests/monitoring (minutes–hours) |
| Cadence | Sprint-based (1–4 weeks) | Continuous (multiple releases/day possible) |
| Key practices | Sprint planning, stand-ups, retrospectives | CI/CD, IaC, automated testing, monitoring |
| Typical tools | Jira, Trello, Asana, Confluence | Jenkins, GitHub Actions, Docker, Kubernetes, Ansible, Prometheus |

**Relationship:** DevOps doesn't replace Agile — it operationalizes it. Agile answers "how do we build software iteratively?" while DevOps answers "how do we deliver and run it reliably at scale?" Mature teams typically use Agile for backlog/sprint management and layer DevOps practices (CI/CD, monitoring) on top for continuous delivery.

---

## 3. Case Study: JIRA vs Asana in Real Projects

### Jira — Capgemini

Capgemini adopted Jira and Confluence to improve transparency across distributed product teams. Jira is used to plan roadmaps and prioritize requests from pre-sales/account teams, while Confluence stores requirements and onboarding docs. The rollout scaled rapidly across additional teams — a good example of Jira anchoring large-scale, development-oriented coordination.

### Asana — New Relic

New Relic standardized on Asana to replace a patchwork of spreadsheets, email, and chat that made project status hard to track. Using templates and standardized processes, they centralized work management and reportedly saved **282 workdays a year** by cutting coordination overhead.

### Takeaway

Jira wins for software/Agile teams needing sprint boards, burndown charts, and dev-tool integrations (GitHub, Jenkins). Asana wins for cross-functional teams (marketing, design, ops) that value Gantt/timeline views and an easier learning curve. Many organizations run both and sync via Zapier/Unito.

---

## 4. DevOps Lifecycle & JIRA Workflow

### DevOps Lifecycle

The DevOps lifecycle is a continuous loop rather than a one-way sequence, allowing teams to repeatedly develop, deliver, monitor, and improve software:

**Plan → Code → Build → Test → Release → Deploy → Operate → Monitor**, with continuous feedback flowing back into Plan.

- **Plan** — identify requirements, prioritize, and organize work.
- **Code** — write and manage the source code.
- **Build** — compile and package for testing/deployment.
- **Test** — run automated/manual tests to catch defects.
- **Release** — approve the tested build for deployment.
- **Deploy** — push the application to the target environment.
- **Operate** — maintain the application in production.
- **Monitor** — track performance, logs, and errors, feeding insights back into the next Plan phase.

### JIRA Workflow

A JIRA workflow defines the sequence of statuses an issue moves through from creation to completion. A typical software team workflow looks like:

**Backlog → To Do → In Progress → In Review → Testing → Done**

- **Backlog** — identified but not yet selected for work.
- **To Do** — planned and ready to start.
- **In Progress** — actively being worked on.
- **In Review** — completed work under review.
- **Testing** — verified against acceptance criteria.
- **Done** — completed and accepted.

Workflows are customizable per project, but this structure gives teams visibility into where work stands and helps surface bottlenecks early.

---

## 5. Writing Effective User Stories & Acceptance Criteria

**Template:**
`As a [user], I want [goal], so that [benefit].`

**Example:**
*As a logged-in attendee, I want to save sessions to my personal agenda so that I can plan which talks to attend.*

### INVEST Principles

Good user stories should be:

- **I**ndependent
- **N**egotiable
- **V**aluable
- **E**stimable
- **S**mall
- **T**estable

### Acceptance Criteria (AC)

AC should be testable, unambiguous, and cover one condition each.

**Checklist style:**
- AC1: A logged-in attendee can add a session to their agenda.
- AC2: A saved session shows as marked.
- AC3: The attendee can remove a saved session.
- AC4: Overlapping saved sessions trigger a conflict warning.

**Given/When/Then (BDD) style** — better for complex logic:

```
Given an item is in my cart
When I add the same item again
Then the quantity increases by one
```

---

## 6. Advanced Requirement Elicitation: Interviews & Ethnography

### Interviews

Structured, semi-structured, or unstructured conversations with stakeholders.

- **Strength:** direct access to stated needs and immediate clarification.
- **Weakness:** relies on what people *say* they do, which can be incomplete or biased.

### Ethnography

Observing users in their real working environment (shadowing, contextual interviews, field notes).

- **Strength:** surfaces implicit requirements users can't articulate — workarounds, actual workflows, informal tools (e.g., a hidden Excel macro encoding real business logic).
- **Weakness:** time-intensive, observer presence can alter behavior, interpretation is subjective.

### Best Practice

Combine both — interview first to capture stated expectations, then observe to check those against real-world practice.

---

## 7. Requirement Traceability Matrix (RTM)

An RTM links each requirement to its source, design, implementation, and test case, so nothing falls through the cracks.

### Sample RTM

| Req ID | Requirement | Source | Design Ref | Test Case | Status |
|---|---|---|---|---|---|
| REQ-01 | User can register an account | Customer | User Mgmt Module | TC-01 | Tested |
| REQ-02 | User can log in securely | Customer | Auth Module | TC-02 | Tested |
| REQ-03 | User can search products | Customer | Search Module | TC-03 | Tested |
| REQ-04 | User can add items to cart | Customer | Cart Module | TC-04 | Implemented |
| REQ-05 | User can place an order | Business | Order Module | TC-05 | Implemented |
| REQ-06 | System sends order confirmation | Business | Notification Module | TC-06 | Planned |

### Steps to Build an RTM

1. Gather requirements from the backlog/SRS.
2. Assign unique IDs.
3. Link to design specs.
4. Map to test cases.
5. Track results per sprint.
6. Validate that no requirement is orphaned.

### Why It Matters

Enables impact analysis (what breaks if a requirement changes), supports compliance in regulated industries, and catches gaps in test coverage.

---

## 8. Requirement Management Tools (IBM DOORS & Alternatives)

### IBM DOORS

Enterprise-grade tool for requirements capture and traceability.

- **Strengths:** hierarchical module structure, bidirectional traceability, coverage reports, formal change/version management, integrates with Office and PLM systems.
- **Weaknesses:** steep learning curve, dated UI, expensive licensing, overkill for fast-moving Agile teams — best suited to regulated domains (aerospace, defense, medical) where standards like ISO 26262 or DO-178C demand formal traceability.

### Alternatives

| Tool | Best For | Trade-off |
|---|---|---|
| Jama Connect | Cloud-based traceability/compliance | Configuration complexity |
| Helix ALM | Aerospace/defense | Needs deep configuration |
| Siemens Polarion | Siemens/PLM shops | PLM-heavy orientation |
| Strictdoc | Lightweight, open-source | Limited enterprise features |
| Jira + Confluence | Agile software teams | Traceability needs plugins |

For most software teams, Jira + Confluence (or GitHub Projects + wikis) gives enough traceability without DOORS' overhead — DOORS earns its complexity only under strict regulatory requirements.

---

## References

1. Amazon Web Services (AWS), "What is DevOps?" https://aws.amazon.com/devops/what-is-devops/
2. Atlassian, "Introduction to Jira." https://www.atlassian.com/software/jira/guides
3. Atlassian, "Jira Software Documentation." https://confluence.atlassian.com/jirasoftware
4. Asana, "Get Started with Asana." https://asana.com/resources/collections/getting-started-with-asana
5. Asana, "Quick-start Guide to Asana." https://help.asana.com/s/article/quick-start-guide-to-asana
6. IBM, "Engineering Requirements Management DOORS Next Documentation." https://www.ibm.com/docs/en/engineering-lifecycle-management-suite/doors-next
