# DocSmith

**A CLI for developers taking over an unfamiliar repository.** DocSmith maps Python, JavaScript and TypeScript code, selects relevant snippets and turns them into technical guides. This is my final-year computer science project at PUCIT.

![DocSmith architecture from Tree-sitter parsing to selected context and a guide](flow.svg)

## What does the model need to see?

A developer joining a project needs to know where to start reading. A parser can identify the structure of the code before a model sees it. DocSmith uses Tree-sitter for this first pass. That lets the generator work with selected code when an explanation calls for a model.

| Stage | What it contributes |
| --- | --- |
| Map | A structural view of the repository |
| Select | Snippets relevant to the documentation task |
| Generate | A guide for handover or architecture review |

## Two reported runs

| Repository | Scope | Result |
| --- | --- | --- |
| OpenHands | 1,212 modules | 140K tokens, $0.06 in model charges, 80% on CodeWikiBench |
| Requests | Offline generation | Four formats in 18.4 seconds, covering every public API in that test |

These are project measurements from separate runs. The OpenHands cost covers model usage only. The Requests test measured coverage of a defined API set. Coverage does not measure the correctness of every explanation.

## Example handover note

**Where does LeadForge decide what goes into an email?**

This hand-written example illustrates the level of detail a reader should expect from a guide. It uses a public project and makes no claim about a DocSmith run on that project.

1. [Start at the graph](https://github.com/zainf2327/LeadForge-AI/blob/d50270c6fe4af691d650184ab628ab0bb4823f2b/backend/agents/graph.py#L24-L31). The campaign moves from a customer problem to retrieval, then drafting and persistence.
2. [Read the retrieval node](https://github.com/zainf2327/LeadForge-AI/blob/d50270c6fe4af691d650184ab628ab0bb4823f2b/backend/agents/nodes.py#L213-L250). The node collects supporting context. A search can finish without a matching case study.
3. [Inspect the draft](https://github.com/zainf2327/LeadForge-AI/blob/d50270c6fe4af691d650184ab628ab0bb4823f2b/backend/agents/nodes.py#L252-L327). Check how the prompt handles missing evidence before changing the retrieval logic.

**Review question** — What should happen when the library has no relevant case study? Trace that input through both nodes before deciding whether to change the prompt or add a branch.

## How to evaluate a guide

For a small public library, pick an exported function, follow it to its definition and compare the generated description with the signature, defaults and documented exceptions. Track missing APIs separately from incorrect explanations.

A reproducible benchmark would also record the repository revision, model version and pricing date, hardware, reference API list and scoring configuration. Those artifacts are not included here, so treat the figures above as reported results.

## Project status

This public overview describes the design and evaluation. It contains no private source code, client repositories or installable release.

[Developer profile](https://github.com/zainf2327) · [Portfolio](https://zainch.me)
