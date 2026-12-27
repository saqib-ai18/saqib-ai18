<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0A1020,45:14183A,80:1E1B4B,100:2DD4BF&text=SAQIB%20KOLKAR&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=AI%20ENGINEER%20%E2%80%A2%20GENERATIVE%20AI%20%E2%80%A2%20AGENTIC%20SYSTEMS&descAlignY=60&descSize=16&descColor=A78BFA&animation=twinkling" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=900&color=2DD4BF&center=true&vCenter=true&multiline=true&width=800&height=90&lines=%3E+Building+intelligent+systems+that+think+and+act;%3E+Engineering+LLM-powered+applications+for+production;%3E+Designing+AI+agents+and+MCP+infrastructure;%3E+Turning+raw+data+into+decisions" />

<br/><br/>

<a href="https://saqib-portfolio-psi.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-2DD4BF?style=for-the-badge&logo=vercel&logoColor=black"/></a>
<a href="https://www.linkedin.com/in/saqib-kolkar-3222a6379/"><img src="https://img.shields.io/badge/LINKEDIN-A78BFA?style=for-the-badge&logo=linkedin&logoColor=black"/></a>
<a href="mailto:saqibsaakii@gmail.com"><img src="https://img.shields.io/badge/CONTACT-2DD4BF?style=for-the-badge&logo=gmail&logoColor=black"/></a>
<a href="https://github.com/saqib-ai18"><img src="https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

</div>

---

## `>_` SYSTEM PROFILE

```yaml
identity:
  name:       Saqib Kolkar
  role:       AI Engineer
  education:  B.E. Artificial Intelligence & Machine Learning
  base:       Bengaluru, India

core_modules:
  generative_ai:   [LLM applications, RAG, NVIDIA NIM, LangChain]
  agentic_systems: [AI agents, Model Context Protocol (MCP), tool orchestration]
  ai_security:     [MCP gateways, sensitive-data detection, audit trails]
  data_intel:      [Python, SQL, predictive analytics, BI dashboards]
  backend:         [FastAPI, Django, PostgreSQL, Docker]

current_focus:
  - Secure infrastructure for autonomous AI agents
  - Production-grade LLM applications
  - Predictive analytics powered by ML and GenAI

status: ONLINE  ▸  mindset: build · experiment · engineer · improve
```

I build software where AI is a working part of the system, not a feature bolted on top. My work sits at the intersection of LLM applications, agent infrastructure, machine learning, and the engineering discipline needed to make these systems reliable, secure, and deployable.

---

## `01` / CAPABILITY MATRIX

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,sql&theme=dark" />
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow&theme=dark" />
<img src="https://skillicons.dev/icons?i=fastapi,django,postgres,sqlite&theme=dark" />
<img src="https://skillicons.dev/icons?i=docker,aws,git,github,linux&theme=dark" />

<br/><br/>

<img src="https://img.shields.io/badge/LLMs-2DD4BF?style=for-the-badge&logoColor=black"/>
<img src="https://img.shields.io/badge/Generative_AI-A78BFA?style=for-the-badge&logoColor=black"/>
<img src="https://img.shields.io/badge/AI_Agents-2DD4BF?style=for-the-badge&logoColor=black"/>
<img src="https://img.shields.io/badge/MCP-A78BFA?style=for-the-badge&logoColor=black"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white"/>
<img src="https://img.shields.io/badge/NVIDIA_NIM-76B900?style=for-the-badge&logo=nvidia&logoColor=white"/>
<img src="https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>

</div>

---

## `02` / FLAGSHIP SYSTEM: SENTRA

### ◈ MCP Security Gateway for AI Agents

<img src="https://img.shields.io/badge/AI_SECURITY-2DD4BF?style=flat-square&logoColor=black"/>
<img src="https://img.shields.io/badge/MCP_INFRASTRUCTURE-A78BFA?style=flat-square&logoColor=black"/>
<img src="https://img.shields.io/badge/PYTHON-3776AB?style=flat-square"/>

Sentra sits between AI agents and upstream Model Context Protocol servers, inspecting every tool call before it leaves and every result before it returns.

```mermaid
flowchart LR
    A[AI Agent] -->|tool call| S{{Sentra Gateway}}
    S -->|inspect args| U[Upstream MCP Servers]
    U -->|result| S
    S -->|inspect response| A
    S -.->|audit events, no raw secrets| D[(SQLite Audit Log)]
    S -.->|block on detection| X[🛑 Blocked]
```

**Capabilities**

- Inspects tool arguments and responses for sensitive information.
- Blocks detected secrets and keeps per-connection secret memory.
- Logs SQLite audit events without storing raw sensitive data.
- Streamable HTTP transport built on the official MCP Python SDK.
- Containerized with Docker, tested with Pytest.

**Stack:** `Python` `MCP` `SQLite` `Docker` `Uvicorn` `Pytest`

[↗ SOURCE](https://github.com/saqib-ai18/Sentra) &nbsp;·&nbsp; [↗ LIVE ENDPOINT](https://sentra-kr6u.onrender.com/mcp)

---

## `03` / DEPLOYED APPLICATIONS

<table>
<tr>
<td width="50%" valign="top">

### ◈ CHURNIQ
**Intelligent Customer Churn Analytics**

<img src="https://img.shields.io/badge/ML-2DD4BF?style=flat-square&logoColor=black"/>
<img src="https://img.shields.io/badge/PREDICTIVE-A78BFA?style=flat-square&logoColor=black"/>

End-to-end ML application that predicts churn, flags high-risk customers, and generates AI-driven business insights.

- Logistic Regression and XGBoost models
- Churn probability and risk classification
- Interactive dashboard with model comparison
- NVIDIA Nemotron-powered insights

`Python` `Pandas` `Scikit-learn` `XGBoost` `Streamlit` `Plotly`

[↗ SOURCE](https://github.com/saqib-ai18/customer-churn-prediction) · [↗ LIVE](https://churniq-ai18.streamlit.app/)

</td>
<td width="50%" valign="top">

### ◈ AI DATA ANALYST
**Conversational Data Analytics**

<img src="https://img.shields.io/badge/LLM_APP-2DD4BF?style=flat-square&logoColor=black"/>
<img src="https://img.shields.io/badge/DATA-A78BFA?style=flat-square&logoColor=black"/>

Upload a dataset and explore it through natural-language questions.

- CSV and Excel analysis
- Automated profiling and EDA
- Natural-language querying over datasets
- Statistical analysis and interactive visuals

`Python` `Streamlit` `Pandas` `LangChain` `NVIDIA Nemotron` `Plotly`

[↗ SOURCE](https://github.com/saqib-ai18/ai-data-analyst) · [↗ LIVE](https://ai-data-analyst-vbxursw8daupwmytt9ddz6.streamlit.app/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ◈ INSIGHTIQ
**AI-Powered Data Analysis Platform**

<img src="https://img.shields.io/badge/GEN_AI-2DD4BF?style=flat-square&logoColor=black"/>
<img src="https://img.shields.io/badge/FULL_STACK-A78BFA?style=flat-square&logoColor=black"/>

Full-stack platform pairing a modern frontend with a Python backend and LLM-driven analysis.

- Natural-language data analysis
- Pandas and DuckDB processing
- NVIDIA NIM integration
- Interactive web application

`Python` `FastAPI` `React` `TypeScript` `Pandas` `DuckDB` `NVIDIA NIM`

[↗ SOURCE](https://github.com/saqib-ai18/InsightIQ)

</td>
<td width="50%" valign="top">

### ◈ RESERVED
**Next system in development**

<img src="https://img.shields.io/badge/IN_DEVELOPMENT-A78BFA?style=flat-square&logoColor=black"/>

Something new is being engineered. Watch this space.

</td>
</tr>
</table>

---

## `04` / TELEMETRY

<div align="center">

<table>
<tr>
<td align="center" width="25%">

◈ **FOLLOWERS**<br/><br/>
<img src="https://img.shields.io/github/followers/saqib-ai18?style=flat-square&logo=github&label=&labelColor=111A33&color=2DD4BF"/>

</td>
<td align="center" width="25%">

◈ **SENTRA**<br/><br/>
<img src="https://img.shields.io/github/stars/saqib-ai18/Sentra?style=flat-square&logo=github&label=stars&labelColor=111A33&color=A78BFA"/>

</td>
<td align="center" width="25%">

◈ **CHURNIQ**<br/><br/>
<img src="https://img.shields.io/github/stars/saqib-ai18/customer-churn-prediction?style=flat-square&logo=github&label=stars&labelColor=111A33&color=A78BFA"/>

</td>
<td align="center" width="25%">

◈ **INSIGHTIQ**<br/><br/>
<img src="https://img.shields.io/github/stars/saqib-ai18/InsightIQ?style=flat-square&logo=github&label=stars&labelColor=111A33&color=A78BFA"/>

</td>
</tr>
<tr>
<td align="center" colspan="2">

◈ **AI DATA ANALYST**<br/><br/>
<img src="https://img.shields.io/github/stars/saqib-ai18/ai-data-analyst?style=flat-square&logo=github&label=stars&labelColor=111A33&color=A78BFA"/>

</td>
<td align="center" colspan="2">

◈ **EXPLORE**<br/><br/>
<a href="https://github.com/saqib-ai18?tab=repositories"><img src="https://img.shields.io/badge/ALL_REPOSITORIES-2DD4BF?style=flat-square&logo=github&logoColor=black"/></a>
<a href="https://github.com/saqib-ai18"><img src="https://img.shields.io/badge/CONTRIBUTIONS-A78BFA?style=flat-square&logo=github&logoColor=black"/></a>

</td>
</tr>
</table>

</div>

---

## `05` / ESTABLISH CONNECTION

<div align="center">

**Building something ambitious with AI? Let's talk.**

<br/>

<a href="https://saqib-portfolio-psi.vercel.app/"><img src="https://img.shields.io/badge/EXPLORE_PORTFOLIO-2DD4BF?style=for-the-badge&logo=vercel&logoColor=black"/></a>
<a href="https://www.linkedin.com/in/saqib-kolkar-3222a6379/"><img src="https://img.shields.io/badge/CONNECT_ON_LINKEDIN-A78BFA?style=for-the-badge&logo=linkedin&logoColor=black"/></a>
<a href="mailto:saqibsaakii@gmail.com"><img src="https://img.shields.io/badge/EMAIL-saqibsaakii%40gmail.com-2DD4BF?style=for-the-badge&logo=gmail&logoColor=black"/></a>

<br/><br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:2DD4BF,40:2A1F5C,75:14183A,100:0A1020"/>

**ENGINEERING THE NEXT GENERATION OF INTELLIGENT SYSTEMS.**

</div>
