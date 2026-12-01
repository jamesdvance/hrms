# Agentic onboarding and employee development plan

Status: proposed product and implementation plan. These capabilities are not yet implemented in this fork.

Build an onboarding experience that helps employees understand the business, become operationally ready, and make useful contributions. Agents should execute eligible work continuously and surface the specific information, approval, or judgment needed to move blocked work forward. Employee management and development begin on day one and continue beyond onboarding.

This plan preserves the full onboarding scope discussed for Agentic HCM. The first release is a delivery slice; later phases retain the remaining capabilities. The broader AI-aware hiring and HR data science roadmap remains in the [README](../README.md).

## Product outcomes

- Employees understand company language, products, customers, history, market position, and how their role contributes.
- New hires have the equipment, accounts, information, and relationships needed to work.
- Employees and managers establish a shared, evidence-backed view of background, strengths, role readiness, development needs, goals, and expectations from day one.
- Agents coordinate work across HR, IT, Finance, managers, and employees, with explicit ownership and verifiable completion.
- Human interfaces emphasize missing inputs, decisions, exceptions, and unresolved blockers.
- Companies can adapt the knowledge model, workflows, roles, integrations, and development practices to their own business.

## Employee and manager experience

The employee has a company guide and a personal onboarding workspace showing what to learn, what to do, what is waiting on someone else, and what useful contribution to work toward. Employees can move directly from an explanation to an authorized action: understand a system, request access, see the blocker, and receive confirmation that access works.

The manager sees proposed goals, readiness gaps, unresolved decisions, upcoming milestones, and evidence of progress. HR and operational owners see the work requiring their intervention. Routine tasks proceed under configured policy without repeatedly requesting the same approval.

Private questions used for learning stay separate from the employee's evaluation record. A designated development interview or explicitly shared work artifact can contribute to that record; asking a basic question in the guide does not create a weakness assessment.

## Company knowledge and ontology

### Knowledge model

Define a company-extensible ontology of concepts and relationship types. Populate it with sourced company facts, linked documents, and effective dates. The ontology supplies structure, the populated graph records the relationships, and retrieved documents provide detail and evidence.

| Area | Concepts and relationships | Example questions |
| --- | --- | --- |
| Jargon | Terms, acronyms, aliases, definitions, team-specific meanings | What does ARR mean here, and do different teams define it differently? |
| Products and systems | Products, capabilities, dependencies, owners, former names | Is Atlas a product or an internal platform? What replaced Mercury? |
| Organization | Teams, responsibilities, decision owners, collaboration relationships | Who owns pricing? When should I involve Finance? |
| Company history | Milestones, launches, reorganizations, decisions, documented rationale | Why did we change customer segments? What was known at the time? |
| Customers and market | Segments, customer problems, competitors, positioning, research | Why do customers choose us? What evidence supports our positioning? |
| Processes | Steps, prerequisites, systems, policies, exceptions, owners | How does a customer request become a roadmap item? |
| Role context | Responsibilities, competencies, tools, expected outcomes, learning prerequisites | Which parts of this matter for my role and first assignment? |

Example relationship: Atlas serves enterprise customers, is owned by Platform, and replaced Mercury following a documented decision. The guide should explain each connection and link to its evidence.

Each knowledge item or assertion needs its source, owner, audience, effective dates, review status, and last verification date. Support ambiguous acronyms, renamed teams and systems, superseded policies, conflicting accounts, and relationships that change over time. Missing evidence should remain an explicit unknown.

### Guide capabilities

- **Explain this:** Accept pasted text or an authorized document reference and explain terminology, context, and links between concepts.
- **Teach me the business:** Provide guided learning about customers, products, business economics, competitors, strategy, and company history.
- **Explain the history:** Build a dated timeline and distinguish documented events from attributed explanations and interpretations.
- **Help me understand my role:** Connect responsibilities to team goals, relevant systems, collaborators, and business outcomes.
- **Help me do this:** Offer an authorized action such as starting an access request, creating a task, or arranging an introduction.
- **Adjust the explanation:** Adapt detail and pace to the employee's stated background, preferences, and questions; offer optional practice and examples.

A response about market position must distinguish internal positioning from current external evidence and identify the dates of material claims. A statement about why a decision happened should identify the documented rationale or its author. The agent should retrieve additional evidence or route a question to a knowledge owner when the answer is unresolved.

### Knowledge maintenance agent

Ingest approved documents and structured records, propose new terms and relationships, identify stale ownership and contradictions, and route uncertain assertions to an owner. Suggest corrections when onboarding instructions fail. Track repeated unanswered questions and use them to prioritize knowledge improvements without exposing private employee conversations.

Start with a limited, useful set of linked Frappe records and document retrieval. Evaluate a dedicated graph store when relationship traversal or scale warrants it. A complete company ontology is not a prerequisite for the first release.

## Day-one employee profile and development

### Purpose and profile contents

Start assessing the employee's background and readiness for the actual role on day one. Build a living profile that supports useful work assignments, coaching, goals, and management expectations. Assess fit against explicit role requirements and work evidence, rather than an opaque overall fit score.

| Profile component | Contents |
| --- | --- |
| Background | Relevant roles, projects, domain exposure, responsibilities, and accomplishments |
| Skills and evidence | Skill claims, examples, work samples, source references, recency, and demonstrated scope |
| Role readiness | Required competencies and responsibilities compared with the available evidence |
| Strengths and contributions | Capabilities the employee can apply immediately and proposed contribution opportunities |
| Potential weaknesses and development gaps | Specific role-relevant gaps, supporting evidence, uncertainty, impact, and a way to validate or address them |
| Unknowns | Areas not explored during hiring or onboarding; absence of evidence is not evidence of a weakness |
| Goals and expectations | Agreed outcomes, success criteria, owners, dates, dependencies, and check-in cadence |
| Development support | Learning activities, mentoring, practice assignments, and resources |
| Employee perspective | Corrections, aspirations, stated working preferences, and areas where the employee requests support |

Keep employee self-report, imported hiring information, observed work evidence, and agent hypotheses distinct. Store who supplied or reviewed an assertion, when it was made, and its current status. Hiring notes remain attributed source material rather than becoming verified facts through import.

### Supplemental employee interview

The system can conduct a transparent development interview to learn about background and skills not explored during hiring. It should:

1. Explain the interview's purpose, what will enter the profile, who can see it, and how the employee can correct it.
2. Review authorized hiring information and the role's competency requirements to avoid unnecessary repetition.
3. Ask targeted questions about relevant projects, the employee's contribution, constraints, outcomes, tools, domain experience, and skills they want to develop.
4. Follow up on useful examples and offer optional work samples or practical exercises where they help clarify a role requirement.
5. Produce a source-linked summary separating demonstrated evidence, self-reported experience, and unanswered questions.
6. Let the employee review and correct the summary before shared profile entries are finalized; retain material disagreements visibly.
7. Ask the manager to validate role expectations, proposed development priorities, and contribution opportunities.

Example prompts: Describe a project relevant to this responsibility. What did you own personally? What was difficult? What evidence or outcome can you share? What similar work would you feel ready to take on here? Where would support help?

An unanswered question or declined optional exercise remains unknown. Assess job-relevant knowledge and work evidence; do not infer personality, health, protected characteristics, or competence from appearance, accent, or emotional cues.

### Goals and expectations workflow

The agent drafts a 30/60/90-day plan from role expectations, employee background, manager priorities, and onboarding dependencies. Each goal needs an outcome, success criteria, target date, review owner, dependencies, expected evidence, and available support. Distinguish contribution goals from learning goals.

Example: By day 30, produce a reviewed analysis of implementation delays for one customer segment. Success means the analysis uses the agreed source data, identifies supported causes, and proposes actions accepted for review by the implementation lead. Prerequisites include access, domain orientation, and an agreed reviewer.

The employee and manager agree on the plan. Agents then arrange eligible support tasks, track evidence and blockers, propose adjustments, and prepare check-ins. Managers make evaluative decisions. Goal changes retain their rationale and version history, including changes caused by company priorities or unavailable resources.

Continue the profile beyond onboarding through reviewed work outcomes, employee corrections, development activities, and agreed goal updates. Track whether a gap has been addressed instead of preserving an early hypothesis as a permanent label. Do not make automatic compensation, promotion, disciplinary, or termination decisions from the profile.

## Operational onboarding flows

### Pre-start readiness

An accepted offer initiates an onboarding plan with the correct start date, role, location, and company policy. Reuse authorized information across forms and ask the employee to verify it. Identify missing documents and attestations. Request equipment and accounts, coordinate orientation, and track fulfillment across owners.

Produce a readiness view before arrival using actual fulfillment status. Surface specific decisions such as approval of nonstandard equipment. Keep approved, requested, provisioned, and verified states distinct. Pre-start information can prepare the day-one profile; the shared development assessment begins with employee participation.

### First-week orientation

Create a paced learning path based on the role and employee's stated background. Explain company concepts in context, introduce the relevant teams, sequence required training, and offer optional practice. Adapt the path when the employee already knows a topic or needs more depth. Manager and employee calendars, time zones, and stated preferences guide scheduling.

### First useful contribution

Use a manager-approved outcome to select a bounded first assignment. Gather background, identify dependencies, request required access, arrange support, and track the resulting work artifact. Completion means an observable reviewed outcome, such as a completed customer handoff or accepted analysis, alongside any required onboarding tasks.

### Blocker resolution

An employee can report a problem in natural language. The agent checks known requests and system status, identifies the missing approval or failed step, routes work to the responsible owner, and follows up under configured policy. If there is no integration, retain an explicit manual handoff. Verify the requested outcome before closing the blocker and allow it to be reopened.

### Relationships and introductions

Identify responsible teams, subject-matter experts, a buddy or mentor, and useful collaborators. Explain why an introduction matters. Coordinate meetings within configured communication permissions and participant availability. Track the introduction as a task without treating social interaction as employee performance evidence.

### Administration and employee questions

Guide employees through payroll setup, benefits enrollment information, expense policies, required documents, and other onboarding administration. Reuse verified data where appropriate, show outstanding requirements and deadlines, and route exceptions to HR or Finance. Employee attestations and personal choices remain explicit employee actions.

### Continuous improvement

Analyze operational delays, repeated failed instructions, unanswered topics, and handoff failures using aggregated or appropriately scoped records. Propose updates to templates, documentation, provisioning rules, and training sequences. Owners review changes before they become authoritative. Private learning conversations do not silently become evaluation inputs.

## Human decision interface

Each decision item should show the affected employee and workflow, the exact missing input or decision, why it is needed, supporting evidence, responsible owner, urgency, available choices, and what happens next. Group related requests and avoid asking for an approval already granted for the same scope.

Support distinct queues for employee input, manager decisions, HR exceptions, IT fulfillment, and knowledge-owner review. Users can inspect the underlying records, revise a proposal, supply information, delegate ownership, or reject an action with a reason. The workflow resumes from the appropriate point when the blocker is resolved.

## Proposed implementation architecture

Keep Frappe HR and ERPNext as the systems of record for employees, onboarding templates and activities, projects, tasks, goals, appraisals, and related transactions. Evaluate existing Flow, Automation Flow, MCP, REST APIs, and exposed business methods before adding overlapping infrastructure. Framework capabilities must be validated against the versions we install.

Add a cohesive onboarding experience and reusable service operations, with a small fork change surface where feasible. Evaluate a companion Frappe app for reusable capabilities; use fork changes for integration points that require them. This packaging decision remains open until the technical spike.

Candidate new records below are proposed concepts, not assertions that existing DocTypes have these names. Map them to existing records or extensions before creating duplicates.

| Concern | Candidate records or extensions |
| --- | --- |
| Company knowledge | Company Concept, Concept Relationship, Knowledge Assertion, Source Reference, Knowledge Review |
| Employee development | Role Competency, Employee Evidence, Development Interview, Profile Assertion, Development Gap, Expectation Agreement |
| Execution | Workflow Run, Workflow Step, Blocker, Decision Request, Integration Action Receipt |
| Existing goal integration | Extend or link Goal and appraisal records with acceptance criteria, dependencies, supporting evidence, and agreed revisions |

Expose business actions such as starting onboarding, requesting access, proposing goals, recording a decision, and verifying readiness. Apply permissions and business validation on the server for every interface. External agents should be able to discover schemas, inspect state, propose or make permitted changes, and resume workflows through the same service operations as the UI.

Persist execution state, actor identity, authorization, input and output references, attempts, errors, and external action receipts. Support event-driven resumption, retry limits, duplicate-event protection, and reconciliation when an external outcome is uncertain. Separate proposed, approved, executing, awaiting input, blocked, failed, completed, and cancelled states as appropriate. Completion must follow evidence of the business outcome.

Use language models for explanation, synthesis, interviews, and proposals. Use explicit rules and validated operations for permissions, required approvals, state changes, and transactional execution.

## Knowledge and profile access

Define audiences separately for general company knowledge, team-specific information, employee-private learning context, shared development profiles, and restricted HR records. Enforce access before retrieval and action execution, including linked records and attachments. Source content is evidence, not authority to change permissions or execute instructions.

Frappe Flow's current knowledge documentation states that an agent's users can access its attached knowledge bases regardless of their individual record permissions. Therefore, employee-facing knowledge requires appropriately scoped collections or a retrieval layer that enforces the employee's access. Do not assume normal document permissions automatically carry into indexed knowledge.

Provide employee access and correction mechanisms for the shared development profile, explicit sharing controls for private learning content, and auditable changes. Configure retention, export, deletion, and access revocation for imported sources and derived records; removed permissions must also affect retrieval and cached results.

## Delivery phases and acceptance criteria

### Phase 0 Foundation and feasibility

- Run a compatible Frappe, ERPNext, and HRMS environment and map existing onboarding, task, goal, skill, and appraisal records.
- Validate Flow, Automation Flow, API and MCP capabilities, including permissions, pause/resume, and execution logs.
- Choose one pilot role, an approved knowledge corpus, one access system, and a role competency rubric with the relevant owners.
- Decide extension packaging, retrieval approach, and integration boundaries.

Exit criteria: a representative onboarding template works; intended service operations and access controls are demonstrated; the pilot's knowledge, role expectations, and decision owners are agreed.

### Phase 1 Complete first release

- Company guide covering jargon, role-relevant products, ownership, core processes, and an initial sourced history and market overview.
- Personalized onboarding plan and employee workspace linked to existing tasks.
- One executable access-request flow with request tracking, a human decision item, and verified completion.
- Day-one development interview, employee-reviewable evidence profile, and manager/employee-agreed initial goals and expectations.
- Initial visibility into blockers, agent actions, and readiness.

Exit criteria: a pilot employee can understand a system, request access, see and resolve its blocker, and verify access; correct a profile assertion; and agree on goals with explicit success criteria. Unauthorized retrieval is denied. Unknown background information stays unknown. A restart or repeated event does not duplicate the access request or lose the pending decision.

### Phase 2 Broader operational coordination

- Equipment, document collection, orientation, introductions, and additional account provisioning integrations.
- Dependency-aware readiness checks, paced learning, and the first useful contribution workflow.
- Check-ins and reviewed profile updates based on actual work, with gap-resolution tracking.
- Richer company relationships, history, role-specific explanations, and knowledge-owner review.

Exit criteria: HR, IT, employee, and manager handoffs are visible and resumable; failures retain owners and recovery actions; first contribution completion has a reviewed artifact; private guide conversations do not enter management assessments by default.

### Phase 3 Continuous development and reusable company platform

- Ongoing development profiles, goal revisions, mentoring, and integration into performance cycles.
- Knowledge maintenance and aggregated onboarding improvement workflows.
- Company-configurable ontology extensions, workflow templates, role rubrics, and agent integrations.
- Operational datasets that support later workload forecasting and scheduling research in the broader roadmap.

Exit criteria: a second company or materially different role can configure its own process without rewriting the core; historical assertions and goals retain provenance; recurring bottlenecks produce inspectable improvement proposals.

## Validation and success measures

Use scenario-based integration tests and pilot observation for the workflows above. Test stale and conflicting sources, ambiguous terms, changed team ownership, unauthorized documents, unanswered interview questions, incorrect imported hiring claims, withdrawn access, duplicate events, failed integrations, agent restarts, and changed goals.

For the development workflow, use role-owner-reviewed examples to evaluate whether proposed gaps and goals follow from the evidence. Test that missing information, learning questions, and unrelated personal attributes do not become negative assessments. Employees must be able to correct evidence and retain a visible disagreement.

Track operational outcomes before setting numeric targets:

- Time from start date to verified readiness for the agreed required resources.
- Time from start date to the first manager-reviewed useful contribution.
- Time spent waiting for information or decisions, broken down by responsible workflow step.
- Agent-completed eligible steps with verified outcomes, including rework and failure rates.
- Guide answer accuracy, source support, freshness, and employee-rated usefulness on representative questions.
- Time to agreed initial goals and the proportion with explicit success criteria and dependencies.
- Profile assertion correction rates and resolution time; evaluated accuracy of provisional gap assessments.
- Employee-reported clarity of expectations, confidence finding help, and onboarding experience.

Do not use private question volume, chatbot usage, or a composite onboarding score as a proxy for employee performance. Compare outcomes within relevant role and process contexts, including resources the employee was waiting to receive.

## Open implementation decisions

- Pilot role, company knowledge sources, and the first access integration.
- Owners and review process for role competency definitions and company knowledge.
- Companion app versus fork-specific implementation boundaries.
- Whether upstream Flow and Automation Flow meet the required execution and access model.
- Retrieval architecture, document synchronization, and when a dedicated graph store is justified.
- Approved communication and provisioning actions, and which exceptions require human decisions.
- Profile visibility, review cadence, and company-specific retention rules.

These decisions guide implementation; they do not remove any capability from the plan.

## References and existing code

- [Project vision and broader roadmap](../README.md)
- [Existing onboarding controller](../hrms/hr/doctype/employee_onboarding/employee_onboarding.py)
- [Existing onboarding and separation task creation](../hrms/controllers/employee_boarding_controller.py)
- [Existing HR records](../hrms/hr/doctype/)
- [Existing API operations](../hrms/api/)
- [Frappe Flow overview](https://docs.frappe.io/framework/flow/introduction)
- [Frappe Flow knowledge and access limitation](https://docs.frappe.io/framework/flow/knowledge)
- [Frappe automation flows](https://docs.frappe.io/framework/automations)
- [Frappe external agent connections](https://docs.frappe.io/framework/guides-integration/mcp)
- [Graph retrieval as an architectural option](https://learn.microsoft.com/en-us/agent-framework/integrations/neo4j-graphrag)
