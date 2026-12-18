<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:6366f1&height=180&section=header&text=Adnan%20Naeem&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Agentic%20AI%20%7C%20AI%20Automation%20%7C%20RAG%20Systems%20%7C%20Product%20Engineering&descSize=16&descAlignY=58" alt="Header" />

<a href="https://www.upwork.com/freelancers/adnann39"><img src="photo.jpg" width="120" height="120" alt="Adnan Naeem" /></a>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=6366F1&center=true&vCenter=true&width=700&lines=Building+AI+products+that+ship+and+get+used;Agentic+AI+and+Claude+Code+workflows;RAG+assistants+on+your+own+business+data;Workflow+automation+with+measurable+ROI;Two+decades+of+software+engineering)](https://techtiz.co/)

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adnan-naeem-442620130)
[![Github](https://img.shields.io/badge/GitHub-181717.svg?style=for-the-badge&logo=GitHub&logoColor=white)](https://github.com/adnan1naeem)
[![Website](https://img.shields.io/badge/techtiz.co-6366F1?style=for-the-badge&logo=About.me&logoColor=white)](https://techtiz.co/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:adnan@techtiz.co)

</div>

---

## 👋 About

I merge technology and business. Two decades in software engineering and product development, working with startups and established firms worldwide.

🤖 **Focus now:** agentic AI, Claude Code workflows, RAG pipelines and workflow automation for real business processes
🌐 **Track record:** high-adoption mobile and web apps, team management, end-user-centric development, product assurance
💬 **Fluent in both "tech" and "exec" conversations**

---

## 🤖 AI and Automation Solutions

I build AI systems that connect to your data and your tools, then measure whether they pay for themselves.

| Solution | What it does | Typical stack |
|---|---|---|
| **RAG Knowledge Assistant** | Answers staff or customer questions from your documents, with source citations | LLM API, vector DB, embeddings, reranking |
| **Support Automation** | Drafts or resolves tier-1 tickets, escalates the rest to a human | RAG, helpdesk API, guardrails |
| **Document Processing** | Extracts fields from invoices, contracts and forms into your system | LLM extraction, validation rules, human review queue |
| **Sales and Ops Agents** | Lead enrichment, CRM updates, report generation, follow-up drafts | Agents, n8n or custom workers, CRM APIs |
| **Agentic AI Workflows** | Multi-step agents that plan, call tools, check their own work and hand off to a human for risky actions | Claude Agent SDK, tool use, MCP, LangGraph |
| **MCP Integrations** | Connect AI assistants to your CRM, database, Slack, Drive and internal APIs through the Model Context Protocol | MCP servers, OAuth, Node, Python |
| **AI-Assisted Engineering** | Faster delivery with Claude Code, code review agents, test generation and automated refactors, with human sign-off on every merge | Claude Code, GitHub Actions, CI |
| **AI Features in Apps** | Search, chat, summarization and recommendations inside mobile and web products | Flutter, React, Node, Python |

**Tools I work with:** `Python` `Node.js` `Flutter` `React` `Claude Code` `Claude Agent SDK` `MCP` `LangChain` `LangGraph` `LlamaIndex` `OpenAI` `Anthropic Claude` `pgvector` `Pinecone` `Supabase` `n8n` `Docker` `AWS`

### 🕹 Reference Agentic Architecture

```mermaid
flowchart TD
    U[Goal or Trigger] --> P[Planner Agent]
    P --> T{Tools via MCP}
    T --> T1[CRM and Email]
    T --> T2[Database and RAG]
    T --> T3[Code and Browser]
    T1 --> V[Verifier Agent]
    T2 --> V
    T3 --> V
    V -->|Low risk| D[Auto Execute]
    V -->|High risk| H[Human Approval]
    H --> D
    D --> L[Audit Log and Evals]
    L --> P
```

**Design rules I follow for agents:**

- Read-only by default. Write actions (send, pay, delete) need approval until the agent proves reliable.
- Every run is logged, so failures can be traced and replayed.
- Each agent has an eval set. No eval set means no production launch.
- Spend and step limits on every run to prevent runaway cost.

**Honest limits:** agents fail more often than demos suggest, especially on long multi-step tasks. Expect to keep a human in the loop for anything involving money, customers or irreversible changes.

### 🧠 Reference RAG Architecture

```mermaid
flowchart LR
    A[Docs, PDFs, DB, Wiki] --> B[Ingest and Chunk]
    B --> C[Embeddings]
    C --> D[(Vector Store)]
    E[User Question] --> F[Retriever and Reranker]
    D --> F
    F --> G[LLM with Guardrails]
    G --> H[Answer with Citations]
    H --> I[Feedback and Eval Loop]
    I --> B
```

---

## 📈 ROI Model

Every automation project starts with a baseline, not a demo. The formula I use:

```
Annual ROI = (Hours saved x Loaded hourly cost x 12 + Revenue lift - Run costs) - Build cost
             --------------------------------------------------------------------------------
                                          Build cost
```

### Illustrative scenario: support automation for a 10-agent team

> **All figures below are estimates for illustration, not client results.** Replace them with your own baseline before making a decision.

| Input | Value | Status |
|---|---|---|
| Tickets per month | 6,000 | estimate |
| Share handled or drafted by AI | 35% | estimate |
| Minutes saved per assisted ticket | 6 | estimate |
| Loaded agent cost | PKR 1,500 per hour | estimate |
| Monthly run cost (API, hosting, monitoring) | PKR 120,000 | estimate |
| Build cost | PKR 3,500,000 | estimate |

| Output | Result | Status |
|---|---|---|
| Hours saved per month | 210 | estimate (6,000 x 35% x 6 min) |
| Gross monthly saving | PKR 315,000 | estimate |
| Net monthly saving after run costs | PKR 195,000 | estimate |
| Payback period | about 18 months | estimate |

**Reading this honestly:**

- **Realistic case:** payback in 12 to 24 months at this scale. Small teams often do not break even.
- **Worst case:** answer quality is poor, agents re-check everything, and the saving drops under 10%. The project never pays back.
- **Better fit:** higher ticket volume, expensive staff time, or revenue-linked use cases such as lead response speed.

### Where ROI usually fails

- Low volume, so fixed build cost never amortizes
- No clean source data, so retrieval returns wrong or stale answers
- No evaluation set, so quality drifts unnoticed
- No adoption plan, so staff ignore the tool

I scope pilots to test these risks first, with a fixed budget and a clear stop or continue decision.

---

## 🛠 Key Offerings and Skills

<details>
    <summary>view list...</summary>
    <ul>
        <li>Agentic AI and Multi-Agent Systems</li>
        <li>AI and RAG Solution Design</li>
        <li>Claude Code and AI-Assisted Development</li>
        <li>MCP (Model Context Protocol) Integrations</li>
        <li>LLM Evaluation and Guardrails</li>
        <li>Workflow Automation</li>
        <li>Product Management</li>
        <li>Product Analytics</li>
        <li>Team Development and Outsourcing</li>
        <li>Full Stack Development</li>
        <li>Integration Testing</li>
        <li>Business Development</li>
        <li>Agile Development</li>
        <li>SaaS</li>
        <li>MVP Development</li>
        <li>Support and Maintenance</li>
    </ul>
</details>

## 🌍 Domain and Industry Knowledge

<details>
    <summary>view list...</summary>
    <ul>
        <li>IT and Data Security</li>
        <li>Enterprise Software</li>
        <li>MarTech</li>
        <li>Ecommerce and Digital Marketing</li>
        <li>B2B</li>
        <li>Cryptocurrency and Payment Gateways</li>
        <!-- and other domains... -->
    </ul>
</details>

---

## 🎉 Projects

<details>
    <summary>🏋️ Health & Fitness</summary>
    <ul>
        <li><strong>Steppi</strong>: Fitness, Tracking, HeartRate, Steps Count, PushUps
            <ul>
                <li><a href="https://play.google.com/store/apps/details?id=com.steppi.steppifitness" target="_blank">Android</a></li>
                <li><a href="https://apps.apple.com/ae/app/steppi-step-save-and-smile/id1496731586" target="_blank">iOS</a></li>
            </ul>
        </li>
        <li><strong>Step App</strong>
            <ul>
                <li><a href="https://play.google.com/store/apps/details?id=app.step.client&hl=en_US&gl=US" target="_blank">Android</a></li>
            </ul>
        </li>
        <li><strong>Epic Life Application</strong>: HealthCare, Doctors Appointments
            <ul>
                <li><a href="https://play.google.com/store/apps/details?id=com.epicpc.mobile" target="_blank">Android</a></li>
            </ul>
        </li>
    </ul>
</details>

<details>
    <summary>📋 Management App</summary>
    <ul>
        <li><strong>Cinderblock</strong>: Project management for Contractors (Flutter)
            <ul>
                <li><a href="https://play.google.com/store/apps/details?id=com.cinderblockapp.mobile&hl=en" target="_blank">Android</a></li>
                <li><a href="https://apps.apple.com/us/app/cinderblock/id1483076024" target="_blank">iOS</a></li>
            </ul>
        </li>
        <li><strong>CAS Mobile app</strong>: Collaboration platform for students, teachers and parents (Flutter)
            <ul>
                <li><a href="https://play.google.com/store/apps/details?id=com.eac.cas_app" target="_blank">Android</a></li>
                <li><a href="https://apps.apple.com/us/app/cas-app/id1524889871" target="_blank">iOS</a></li>
            </ul>
        </li>
        <li><strong>College Crusade</strong>
            <ul>
                <li><a href="https://apps.apple.com/us/app/college-crusade/id1473164432" target="_blank">iOS</a></li>
            </ul>
        </li>
    </ul>
</details>

<details>
    <summary>💹 Crypto</summary>
    <ul>
        <li><strong>Cryptonaire</strong>
            <ul>
                <li><a href="https://cryptonaire.app/" target="_blank">Website</a></li>
                <li><a href="https://play.google.com/store/search?q=crytpnaire&c=apps&hl=en&gl=US&pli=1" target="_blank">Android</a></li>
                <li><a href="https://apps.apple.com/gb/app/cryptonaire/id6444831636?uo=2" target="_blank">iOS</a></li>
            </ul>
        </li>
    </ul>
</details>

<details>
    <summary>🚚 Delivery App</summary>
    <ul>
        <li><strong>Qartt</strong>: Built customer and driver-side applications (Flutter)
            <ul>
                <li><a href="https://www.qartt.com/" target="_blank">Website</a></li>
                <li><a href="https://apps.apple.com/in/app/qartt/id1644589897" target="_blank">iOS</a></li>
            </ul>
        </li>
    </ul>
</details>

<details>
    <summary>🌐 Social Networking</summary>
    <ul>
        <li><strong>Linked Golf app</strong>
            <ul>
                <li><a href="https://linkedgolfapp.com/" target="_blank">Website</a></li>
                <li><a href="https://apps.apple.com/us/app/linked-golf/id1619093321" target="_blank">iOS</a></li>
                <li><a href="https://play.google.com/store/apps/details?id=com.linkedgolfapp.mobile" target="_blank">Android</a></li>
            </ul>
        </li>
        <li><strong>Capsule Labs</strong>: Digital Solutions Powered by Blockchain Technology
            <ul>
                <li><a href="https://www.capsulelabs.io/" target="_blank">Website</a></li>
            </ul>
        </li>
        <li><strong>EarlyPi</strong>
            <ul>
                <li><a href="https://play.google.com/store/apps/details?id=com.earlypi.mobile" target="_blank">Android</a></li>
                <li><a href="https://apps.apple.com/pk/app/early-pi/id164488732" target="_blank">iOS</a></li>
            </ul>
        </li>
    </ul>
</details>

<details>
    <summary>🌟 Lifestyle app</summary>
    <ul>
        <li><strong>Dashboard.Earth</strong>
            <ul>
                <li><a href="https://apps.apple.com/us/app/dashboard-earth/id1444355623" target="_blank">iOS</a></li>
                <li><a href="https://play.google.com/store/apps/details?id=com.dbe.dashboardearth.v2&hl=en_US&gl=US" target="_blank">Android</a></li>
            </ul>
        </li>
        <li><a href="https://web.celebrate.app/" target="_blank">Celebrate App Website</a></li>
    </ul>
</details>

<!-- More sections... -->

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=adnan1naeem&show_icons=true&theme=tokyonight&hide_border=true" alt="Adnan's GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=adnan1naeem&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

![Github Trophy](https://github-profile-trophy.vercel.app/?username=adnan1naeem&theme=tokyonight&no-frame=true&row=1&column=7)

</div>

---

## 📫 Get in Touch

Have an AI, automation or product idea? Send the problem, your current process and rough volumes. I will tell you whether it is worth building, including when the answer is no.

[![Email Me](https://img.shields.io/badge/Email%20Me-adnan%40techtiz.co-6366F1?style=for-the-badge&logo=gmail&logoColor=white)](mailto:adnan@techtiz.co)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,100:0f172a&height=100&section=footer" alt="Footer" />
