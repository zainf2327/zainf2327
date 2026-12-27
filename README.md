![Muhammad Zain — Software Engineer building AI agents and backend systems](assets/terminal.svg)

<p align="center">
  <a href="https://zainch.me"><img src="assets/link-portfolio.svg" alt="Portfolio" width="138" height="40"></a>
  <a href="https://linkedin.com/in/zainf2327"><img src="assets/link-linkedin.svg" alt="LinkedIn" width="138" height="40"></a>
  <a href="mailto:zainchoudery786@gmail.com"><img src="assets/link-email.svg" alt="Email" width="138" height="40"></a>
  <a href="https://github.com/zainf2327?tab=repositories"><img src="assets/link-repos.svg" alt="All repositories" width="138" height="40"></a>
</p>

I build backend systems and AI tools in Lahore. **What should a model decide, and what should the code guarantee?** That question runs through my work, from generating documentation to handling appointment holds.

**PUCIT** · Final-year CS · 3.98/4.00 · Top of my batch · Expected May 2027

## `$ cat DocSmith/README.md`

My final-year project turns unfamiliar codebases into developer guides. Tree-sitter maps the repository so the model only sees selected snippets.

[![DocSmith maps source code and selects relevant snippets before generating a guide](DocSmith/flow.svg)](DocSmith/README.md)

In one OpenHands run, DocSmith documented **1,212 modules** for **$0.06 in model charges**. [Read the design, benchmark results and limitations →](DocSmith/README.md)

## `$ history`

**[LabLink AI](https://github.com/zainf2327/LabLink-AI) · Software Engineering Intern, Metadots · Jul–Sep 2026**  
I built 120+ REST endpoints for a diagnostic lab platform. Patients can retrieve reports in chat. A 15-minute hold gives them time to pay without losing their appointment slot.

**Freelance software engineer · Since 2023**  
I design PostgreSQL schemas and APIs, connect React apps to FastAPI services and deploy the finished applications.

## `$ ls ~/projects`

| Project | One engineering detail |
| --- | --- |
| [Classroom MCP](https://github.com/zainf2327/mcp-classroom) · [PyPI](https://pypi.org/project/mcp-classroom/) | Exposes coursework through both tools and resources. |
| [LumenStay](https://github.com/zainf2327/LumenStay) | Rechecks room inventory before assigning a room. |
| [FinFlow AI](https://github.com/zainf2327/FinFlow-AI) · [Video](https://www.youtube.com/watch?v=sXUrYQABbJI) | Lets users correct receipt data before saving it. |
| [Smart Research Assistant](https://github.com/zainf2327/Smart-Research-Assistant) · [Recording](https://github.com/zainf2327/Smart-Research-Assistant/blob/main/assets/demo.gif) | Runs a single agent against a configurable model endpoint. |

## `$ cat stack.json`

```json
{
  "languages": ["Python", "TypeScript", "SQL", "C++"],
  "backend": ["FastAPI", "Node.js", "PostgreSQL"],
  "agents": ["LangGraph", "MCP", "OpenAI Agents SDK"],
  "delivery": ["React", "Supabase", "AWS"]
}
```

## `$ cd LeadForge-AI`

[LeadForge AI](https://github.com/zainf2327/LeadForge-AI) drafts outreach from campaign case studies. The model chooses the wording. The graph determines when drafting can start.

```python
workflow.add_edge("pain_point", "rag")
workflow.add_edge("rag", "outreach")
workflow.add_edge("outreach", "db_sync")
```

[Inspect the graph](https://github.com/zainf2327/LeadForge-AI/blob/main/backend/agents/graph.py#L26-L31) · [Read the retrieval and drafting code](https://github.com/zainf2327/LeadForge-AI/blob/main/backend/agents/nodes.py)

<details>
<summary><strong>What if the search finds no case study?</strong></summary>

The graph guarantees that retrieval runs first. It can still pass a no-match result to the drafting step. I’d test that path with an empty library and check whether the draft invents a customer outcome.

</details>

<details>
<summary><strong>Outside the backend · Echoes of the Missing</strong></summary>

I’m building a survival horror game in Unity and C#. In Blackwood Village, an enemy can imitate a familiar voice. The player has to decide whether to follow it.

</details>

## `$ connect`

I’m open to **backend, AI and developer tooling roles**. [Email me](mailto:zainchoudery786@gmail.com) · [LinkedIn](https://linkedin.com/in/zainf2327) · [Portfolio](https://zainch.me)
