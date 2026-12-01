# Agentic HCM

Open-source human capital management software that companies can use to build and operate their own HCM systems, with agents at the center of how work gets done.

This project is a fork of [Frappe HR](https://github.com/frappe/hrms). It builds on an existing HR and payroll foundation with a new direction: agent-first workflows, an interface organized around human decisions, AI-aware hiring, and data science for workforce planning and operations.

**Status:** This fork currently contains the inherited Frappe HR application. The agent-first experience, AI-aware hiring capabilities, interview proctor, and data science capabilities described below are the roadmap, not implemented features of this fork yet.

## Why this fork exists

Companies should be able to own, customize, and extend the software that runs their people operations. Our goal is to provide an open-source HCM foundation they can adapt to their own policies, processes, integrations, and agents.

The operating principle is to accelerate HR workflows as fast as possible. Agents should move work forward continuously, and people should have a clear view of the work that needs their input or judgment.

## Agent-first workflows

Every workflow should be executable and modifiable by agents. Agent access is a core product requirement across recruiting, onboarding, employee administration, leave, attendance, scheduling, payroll, and other HCM workflows.

The planned workflow model lets agents:

- Discover available actions, required inputs, permissions, and the current state of work.
- Create, inspect, update, and execute workflows through programmatic interfaces.
- Coordinate dependent tasks and carry work across systems and departments.
- Identify missing information, request human input or decisions, and resume when the blocker is resolved.
- Operate within company-defined permissions and approval policies, with a record of actions and outcomes.

For example, an onboarding agent should be able to start an onboarding workflow, collect required information, coordinate tasks, surface an approval that is blocking progress, and continue once the decision is recorded.

### An interface built around human decisions

The interface will prioritize work blocked by human input or requiring a human decision. It should make clear what is waiting, why it is blocked, who can resolve it, and what happens next.

People should be able to review the relevant context, provide missing information, approve or change a proposed action, and return the workflow to the agent. The aim is to reduce waiting, handoffs, and repetitive administrative work throughout the employee lifecycle.

## Onboarding and employee development plan

The [onboarding implementation plan](docs/onboarding-plan.md) covers a company knowledge guide built around company concepts and relationships, agent-executed onboarding tasks, and an interface for resolving human blockers. It also starts employee development on day one: a supplemental background and skills interview, an evidence-backed role readiness profile, potential development gaps, and goals and expectations agreed by the employee and manager. The plan preserves the full scope, delivery phases, and acceptance criteria.

## AI-aware hiring

Hiring workflows need to account for AI and agents on the applicant side as well as the employer side. This fork will include capabilities for companies to define and apply their policies on AI assistance during applications and interviews.

Planned capabilities include:

- **Controls on AI-assisted applications:** Configurable limits on AI-assisted and automated submissions, with mechanisms to reduce bulk application spam.
- **Resume screening:** Tools to screen out junk AI-generated resumes and flag low-quality, repetitive, or inconsistent application content for review.
- **Interview proctor:** A program designed to detect indications of AI-assisted interviews and surface supporting evidence to reviewers.

These capabilities will need evaluation against real hiring conditions, including false positives and missed detections. Detection findings should carry their evidence and uncertainty into human review, rather than automatically determining a candidate's outcome.

## Data science for HR operations

A dedicated data science capability will research, develop, and evaluate models that help companies anticipate demand and improve HR operations.

Initial areas of work include:

- **Application demand:** Forecast application volume and recruiting workload to help teams plan capacity.
- **Schedule generation:** Generate staffing schedules around availability, coverage requirements, and company constraints.
- **Payroll forecasting:** Model future payroll costs and explore changes in headcount, compensation, and staffing plans.
- **Further HR models:** Extend into additional planning and operational problems as useful data and validated use cases emerge.

The goal is to bring useful models into agent workflows and human decision points, with explicit assumptions, measurable performance, and results that can be inspected.

## Existing HCM foundation

The inherited Frappe HR application provides modules for:

- Recruitment and employee lifecycle management, including onboarding, transfers, promotions, and exits.
- Leave, attendance, shifts, and expense claims.
- Performance management and appraisals.
- Payroll and taxation.
- Employee self-service through the Frappe HR mobile app.

The application is built on [Frappe Framework](https://github.com/frappe/frappe), a Python and JavaScript framework with authentication, database access, and REST APIs, and uses [Frappe UI](https://github.com/frappe/frappe-ui) for Vue-based interfaces. It also depends on ERPNext.

## Development setup

The application package is still named `hrms`. This fork retains the upstream application structure and development tooling.

### Clone this fork

```sh
git clone https://github.com/jamesdvance/hrms.git
cd hrms
git remote add upstream https://github.com/frappe/hrms.git
```

### Local development with Bench

Follow the [Frappe installation instructions](https://frappeframework.com/docs/user/en/installation) to prepare a Bench environment and its dependencies. From your Bench directory, fetch this fork explicitly:

```sh
bench get-app --branch develop erpnext
bench get-app --branch develop https://github.com/jamesdvance/hrms.git
bench new-site hrms.localhost
bench --site hrms.localhost install-app hrms
bench --site hrms.localhost add-to-hosts
bench start
```

Use compatible Frappe and ERPNext versions. The current dependency constraints are in [pyproject.toml](pyproject.toml). Open the development server address reported by Bench.

### Inherited Docker starter

The repository includes an upstream Docker development starter in [docker/](docker/). Its [initialization script](docker/init.sh) currently uses `bench get-app hrms`, which fetches upstream HRMS instead of this fork. To use the fork in a fresh Docker environment, change that command to the explicit fork URL shown above before starting it.

```sh
cd docker
docker-compose up
```

After initialization, the starter serves the app at `http://localhost:8000` with username `Administrator` and password `admin`. These are the starter's development credentials; production deployments require their own configuration.

## Contributing

Contributions should help companies build their own HCM systems and advance the roadmap above. Useful starting points include agent-accessible workflow interfaces, human decision queues, hiring integrity evaluation, and operational forecasting models.

Use [this fork's issues](https://github.com/jamesdvance/hrms/issues) and [pull requests](https://github.com/jamesdvance/hrms/pulls) for work on this project. Describe the workflow or problem, the proposed behavior, and how the change can be evaluated. Clearly distinguish implemented capabilities from proposals and experiments.

## Upstream and license

This project builds on the work of Frappe Technologies and the Frappe HR community. Upstream documentation describes the inherited product; the roadmap on this page describes this fork's intended direction.

- [Frappe HR source](https://github.com/frappe/hrms)
- [Frappe HR documentation](https://docs.frappe.io/hr)
- [Frappe School](https://frappe.school)
- [Frappe community forum](https://discuss.erpnext.com/)

The inherited code is distributed under the GNU General Public License v3. See [license.txt](license.txt).
