# GenAI Powered Auto Support Team Detection for P1/P2 Incidents in ServiceNow

An interactive prototype dashboard for a GenAI-powered solution that automatically identifies and
assigns the correct support team for critical (P1/P2) incidents in ServiceNow — based on the
impacted service, historical incidents, CI/CD mappings, and past resolution patterns.

**Live demo:** https://sowjanya-16-a.github.io/GenAI-Auto-Support-Detection-Prototype/

> All data in the dashboard is simulated/dummy data for demo purposes — this is a UI/UX
> prototype, not a production integration with a live ServiceNow instance.

---

## About the solution

When a P1 or P2 incident is raised in ServiceNow, this solution analyzes key inputs — impacted
service, historical incidents, CI/CD mappings, and past resolution patterns — and uses GenAI and
intelligent mapping to predict the most relevant support team (**L1 / L2 / L3**) responsible for
resolving the issue.

The system can also automatically:
- Suggest or trigger bridge calls with the right stakeholders
- Provide recommended troubleshooting steps based on similar past incidents
- Auto-populate incident details and resolution context
- Continuously learn from closed tickets to improve future predictions

By eliminating manual routing and guesswork, the solution drives faster team identification,
quicker bridge call setup, and reduced MTTR for P1/P2 incidents — improving SLA adherence and
enabling a more intelligent, automated incident management process within ServiceNow.

## Features in this prototype

- **Routing dashboard** — live KPI cards, searchable/sortable/filterable incident table
- **Simulate new incident** — generates a random dummy incident and shows it being auto-routed
  to a predicted team in real time
- **Incident & Prediction view** — confidence gauge, predicted team, and recommended
  troubleshooting steps per incident, plus a one-click auto-generated resolution note
- **Bridge Call Console** — step incidents through a bridge-call workflow
  (Not started → Scheduled → In progress → Completed)
- **Prediction accuracy** — weekly accuracy trend chart and per-team accuracy breakdown
- Fully responsive, dark-themed UI matching the solution's presentation deck

## Solution tech stack (proposed production architecture)

| Layer | Technology |
|---|---|
| Incident source | ServiceNow APIs |
| Prediction engine | Azure OpenAI / GenAI Models |
| Orchestration | Azure Functions, Azure Logic Apps |
| Search / context | Azure Cognitive Search |
| Data | Azure SQL Database |
| Reporting | Power BI |
| Services | Python / .NET Core |
| Monitoring | Azure Monitor |
| Bridge calls | Microsoft Teams integration |

*(This prototype's front end is a static HTML/CSS/JS dashboard with simulated data — it does not
call these services directly.)*

## Project structure

```
.
├── index.html   # Single-file interactive dashboard (HTML/CSS/JS, no build step)
└── README.md    # This file
```

## Running locally

No build tools or dependencies required — it's a single static HTML file.

```bash
git clone git@github.com:sowjanya-16-a/GenAI-Auto-Support-Detection-Prototype.git
cd GenAI-Auto-Support-Detection-Prototype
open index.html   # or just double-click the file / drag it into a browser
```

## Deploying via GitHub Pages

1. Push `index.html` and `README.md` to the `main` branch of this repository
2. Go to **Settings → Pages**
3. Under **Build and deployment → Source**, choose **Deploy from a branch**
4. Set **Branch** to `main` and folder to `/ (root)`, then **Save**
5. Your site will be published at:
   `https://sowjanya-16-a.github.io/GenAI-Auto-Support-Detection-Prototype/`

> Note: on the free GitHub plan, Pages requires the repository to be **public**.

## Business benefits (from the solution's business case)

| Metric | Improvement |
|---|---|
| Manual team routing effort | ↓ 60% |
| Incorrect team assignment rate | ↓ 50% |
| SLA breaches | ↓ 40% |
| Mean time to resolve (MTTR) | ↓ 35% |
| Bridge call setup time | ↓ 70% |
| Support team productivity | ↑ 30% |
| Team prediction accuracy | ↑ 90% |

## Team

**Team CDOC** — Prototype built for the Caterpillar Hackathon, July 2026.

---
© 2026 Cognizant
