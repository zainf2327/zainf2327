![Muhammad Zain — Software Engineer building AI agents and backend systems](assets/terminal.svg)

<p align="center">
  <a href="https://zainch.me"><img src="assets/link-portfolio.svg" alt="Portfolio" width="138" height="40"></a>
  <a href="https://linkedin.com/in/zainf2327"><img src="assets/link-linkedin.svg" alt="LinkedIn" width="138" height="40"></a>
  <a href="mailto:zainchoudery786@gmail.com"><img src="assets/link-email.svg" alt="Email" width="138" height="40"></a>
  <a href="https://github.com/zainf2327?tab=repositories"><img src="assets/link-repos.svg" alt="All repositories" width="138" height="40"></a>
</p>

I’m **Muhammad Zain**, a software engineer in Lahore. I build backend systems and AI tools. My favorite engineering question is **what should the model decide, and what should the code guarantee?**

Final-year CS student at **PUCIT** · **3.98/4.00** · Top of my batch · Graduating May 2027 (expected)

## `$ cat DocSmith/README.md`

How much of a codebase does a model need to see to explain it?

For **DocSmith**, my final-year project, I use Tree-sitter to map Python, JavaScript and TypeScript repositories. The CLI selects relevant snippets for the model and turns them into developer guides.

```text
OpenHands  ·  1,212 modules
140K tokens  ·  $0.06 model cost
CodeWikiBench  ·  80%
```

In a separate offline test on **Requests**, DocSmith generated four documentation formats in **18.4 seconds** and covered every public API in the test.

## `$ jobs`

**[LabLink AI](https://github.com/zainf2327/LabLink-AI) · Software Engineering Intern at Metadots · Jul–Sep 2026**

I built a diagnostic lab platform with 120+ REST endpoints and a four-tool assistant that helps patients find reports and check appointments. To reduce double bookings, I held each slot for 15 minutes during checkout. Stripe webhooks automatically canceled refunded bookings.

**Freelance Software Engineer · Since 2023**

I design PostgreSQL schemas and REST APIs, connect React apps to FastAPI services, and deploy the finished applications.

## `$ ls ~/projects`

[**Google Classroom MCP**](https://github.com/zainf2327/mcp-classroom) · [PyPI](https://pypi.org/project/mcp-classroom/)  
Teachers can post assignments and announcements from chat. The server exposes 11 tools and 5 resources through FastMCP.

[**LumenStay**](https://github.com/zainf2327/LumenStay) · `TypeScript` `React` `WebSockets`  
Housekeeping marks a room clean. A supervisor approves it or sends it back. Staff dashboards update as the room changes hands.

**Echoes of the Missing** · `C#` `Unity`  
I’m building a survival horror game where an enemy can imitate a familiar voice. In Blackwood Village, following a call for help can lead you into a trap.

## `$ cd LeadForge-AI`

[**LeadForge AI**](https://github.com/zainf2327/LeadForge-AI) matches a prospect’s problem to a relevant case study before drafting an email. Follow-ups stop when the prospect replies or an email bounces.

The model decides how to phrase the email. The LangGraph workflow decides **when it can start writing**.

```python
workflow.add_edge("pain_point", "rag")
workflow.add_edge("rag", "outreach")
workflow.add_edge("outreach", "db_sync")
```

[Inspect graph.py](https://github.com/zainf2327/LeadForge-AI/blob/main/backend/agents/graph.py#L26-L31) · [Trace progress events](https://github.com/zainf2327/LeadForge-AI/blob/main/backend/agents/graph.py#L72-L84)

<details>
<summary><strong>What if retrieval comes back empty?</strong></summary>

The graph guarantees that retrieval runs before drafting. It can’t guarantee the search found useful evidence. I’d test that boundary by passing an empty result into the drafting step and checking for unsupported product claims.

</details>

## `$ cat contact.txt`

I’m open to **software engineering roles** in backend development, AI agents and developer tools. [Email me](mailto:zainchoudery786@gmail.com) or [connect on LinkedIn](https://linkedin.com/in/zainf2327).
