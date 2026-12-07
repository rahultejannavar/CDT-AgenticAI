# The California Department of Technology - AgenticAI

Tools to help the **California Department of Technology (CDT)** decide **which tasks to give to an AI agent, and how much freedom that agent should have.**

Built by a Carnegie Mellon University Heinz College team for *90-793 Policy Innovation Lab: Public Interest Technology* (Fall 2026), with the California Department of Technology.

---

## Live tools

| Tool | What it answers | Open it |
|---|---|---|
| **Combined page** (main tool) | *Both tools in one page: proposed agents, a risk assessment form and a project comparison* | [Open the combined page](https://rahultejannavar.github.io/CDT-AgenticAI/) |
| **Opportunity Map** (Use Case Inventory, standalone) | *Where could an agent help at CDT?* | [Open the Opportunity Map](https://rahultejannavar.github.io/CDT-AgenticAI/opportunity-map/) |
| **Risk Assessment workbook and dashboard** (secondary) | *How risky is a proposed agent, and which safeguards does it need?* | [Open the Risk Assessment dashboard](https://rahultejannavar.github.io/CDT-AgenticAI/risk-assessment/) |

The combined page is the main tool. The risk assessment is a browser-based form, and answers are saved only in that browser. The Excel workbook and its dashboard are a secondary option for teams that prefer to work in a spreadsheet.

---

## Repository contents

```
CDT-AgenticAI/
├── index.html                                       Combined page (the site's home page)
├── opportunity-map/
│   └── index.html                                   Opportunity Map (web page)
├── risk-assessment/
│   ├── index.html                                   Risk Assessment dashboard (web page)
│   └── agentic-ai-risk-assessment-template-v3.xlsx  Risk self-assessment workbook
├── LICENSE                                          MIT license
└── README.md                                        This file
```

---

## Key terms

| Term | Meaning |
|---|---|
| **CDT** | California Department of Technology, the state agency that provides IT services, security, procurement oversight and technology policy to California state departments. |
| **Agentic AI / AI agent** | AI that carries out multi-step tasks and takes actions in systems (routing a request, gathering documents, updating a record), not just answering questions like a chatbot. |
| **Generative AI (GenAI)** | AI that produces text or other content from a prompt. Agentic AI builds on GenAI but adds the ability to act. |
| **Poppy** | CDT's secure platform giving state employees access to generative AI tools. As of November 2026, it has no agentic capabilities. |
| **ServiceNow** | The ticketing and workflow system CDT uses for service requests. |
| **WEF** | World Economic Forum. Its 2026 report *Making Agentic AI Work for Government: A Readiness Framework* is the main framework behind both tools. |
| **Function** | WEF's term for a recurring type of government work (e.g. document processing, system monitoring). The WEF lists 70. |
| **Opportunity (O01–O17)** | A specific task we propose an agent could support at CDT. |
| **Limit** | The point where the agent must stop and a person takes over. |
| **Risk zone** | The Risk Assessment's overall rating for a project: Low, Medium, High or Critical. |
| **Control** | A safeguard (e.g. human approval, a kill switch, staff training) that should be in place before or during deployment. |

---

## 1. Opportunity Map

### What it is
An inventory of **17 proposed opportunities** where an AI agent could support CDT’s work. Each has a defined limit where a person stays in charge.

### How it was built
1. **Started from the WEF's 70 government functions.** WEF readiness ratings were used as global reference points, not as scores for CDT.
2. **Matched functions to CDT's work** using CDT's public web pages and approximate CDT job roles. Each function was labeled *direct link*, *partial link*, *needs further review*, or *outside scope*.
3. **Narrowed broad functions into specific tasks.** For each task, we defined the users, information needed, steps, output, and limits. This produced 14 opportunities.
4. **Refined through a CDT interview** (November 13), which added three more (O15 service matching, O16 AI setup, O17 legal review) for a total of 17.
5. **Recorded for each opportunity:** sources, why CDT is well placed to own it, and possible gains and how to measure them. Each also has an illustrative worked example of how it could work.

### Reading it
- **O01–O17** are identification numbers, **not a ranking**.
- **WEF numbers (1–70)** and **source IDs (S01–S13)** are separate numbering systems. Matching numbers do not mean matching items.
- Opportunities are **proposed, not confirmed**. None has been walked through with the staff who do the work yet.

---

## 2. Risk Assessment

### What it is
A self-assessment that places one proposed agent on a risk matrix, shows which risks to watch, and checks whether the safeguards required for its risk zone are in place.

- **Combined page** (main): answer the questions in a form on the combined page. Results update as you go, and finished assessments can be compared under **Compare projects**.
- **Workbook** (secondary, `agentic-ai-risk-assessment-template-v3.xlsx`): the same questions in a spreadsheet. Use one workbook per project.
- **Dashboard** (secondary, `risk-assessment/index.html`): displays results from completed workbooks and compares projects in the browser.

### How to use it

**On the combined page (main)**
1. Open the [combined page](https://rahultejannavar.github.io/CDT-AgenticAI/).
2. Choose an agent under **Proposed agents** and select **Assess this agent’s risk**, or start from the **Risk assessment** tab.
3. Answer the questions. Results update as you go.
4. Use **Download a copy** to move an assessment to another computer, or **Print or save as PDF** to share the results.

Answers are saved only in your browser. Do not enter confidential information, personal data or security details.

**With the Excel workbook (secondary)**
1. Download the workbook and open it in Excel or Google Sheets (File → Import).
2. Read the **Read Me** sheet.
3. Fill in **Project Profile** (basic details about the agent).
4. Answer the **Risk Profile**: 11 Yes / No / Unsure questions.
5. Answer **Controls**: 31 Yes / No / Unsure questions about safeguards.
6. Review **Results** and **Matrix**. These update automatically.
7. Load completed workbooks into the dashboard to compare projects.

Edit **yellow cells only**. Do not rename sheets or move the Q ID column, because the dashboard reads them.

### How scoring works

**Risk Profile (11 questions): how dangerous could this agent be?**

| Dimension | Questions | What it measures |
|---|---|---|
| **Impact if wrong** | I1–I4 | How much harm a mistake could cause (High / Medium / Low) |
| **Freedom to act** | F1–F2 | Level 1: suggests only · Level 2: acts with approval · Level 3: acts on its own |
| **Amplifiers** | M1–M5 | Conditions that spread or hide mistakes: wide reach, low observability, untrusted input, sensitive access, vendor changes |

- Impact × freedom sets the **starting zone** on the matrix.
- Amplifiers then raise the risk level: 2–3 amplifiers raise it one step, 4–5 raise it two (Low → Medium → High → Critical).
- **Unsure counts as Yes** (risk assumed present).

**Controls (31 questions): which safeguards are in place?**

- Each control has a **"Required from" zone**. Higher-risk projects must meet more controls; Critical requires all of them.
- Controls are grouped into five themes: **Govern, Before deployment, During deployment, After harm, People and trust**.
- **Unsure counts as No** (a gap).
- Results show readiness (controls in place ÷ controls required), open gaps, and risks to watch.

### Sources
- **California law and policy:** Ralph C. Dills Act; SB 896 (GenAI Accountability Act); AB 302 (high-risk automated decision system inventory); SB 947 (No Robo Bosses Act); AB 1883; Civil Rights Council automated decision system regulations; Information Practices Act; California Public Records Act; EO N-12-23; EO N-6-26; SIMM 5305-F (reviewed; CDT considers it outdated); SAM 5300
- **Frameworks:** WEF *Making Agentic AI Work for Government* (2026); NIST AI Risk Management Framework 1.0; OWASP Top 10 for LLM Applications; California Enterprise Architecture Framework

### For people maintaining the tool
The workbook's **Formula Guide** sheet explains every formula, the settings on the **Lists** sheet, and how to make common edits safely, such as adding a control or changing the matrix. **Section 8** of the Formula Guide lists scoring choices that reflect our team's judgment and should be confirmed or changed by CDT.

---

## Status

| | Done | Still needed |
|---|---|---|
| **Opportunity Map** | 17 proposed opportunities, sourced and checked for internal consistency | Confirm the real tasks with the staff who do them |
| **Risk Assessment** | Working workbook and dashboard, tested on a worked example (IT ticket triage agent) | CDT review of scoring choices; testing on confirmed use cases |

### Limitations
- All opportunities are **proposals**, not confirmed needs.
- The risk scoring rules are **our team's judgment**, not CDT policy.
- Legal references should be **reviewed by CDT counsel** before use. This project does not provide legal advice.
- Neither tool has been used to approve or deploy a real agent.

---

## Team

Carnegie Mellon University, Heinz College — Policy Innovation Lab, Fall 2026

- Rahul Tejannavar
- Vi Nguyen
- Diyouva Novith
- Elizabeth England

**Client:** California Department of Technology
**Instructor:** Professor Chris Goranson

## License

Released under the [MIT License](LICENSE).
