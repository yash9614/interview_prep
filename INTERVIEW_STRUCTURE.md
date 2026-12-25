# Interview Structure Notes

Sample structure based on a real Amazon SDE-2 interview experience (shared publicly). Adapted here for DS / ML / AI / DA transitions. Pure backend SDE loops often differ from ML/AI loops — prioritize role-relevant rounds.

## Typical Loop Components

### Online Assessment (if applicable)
- Coding (DSA) — usually lighter for DS/ML than pure SDE
- Behavioral / work-style assessment

### Interview Rounds (Common Patterns)

| Round Type | Focus | Notes for Transitioners |
|------------|-------|-------------------------|
| Coding / DSA | Algorithms & data structures | Practice medium problems; emphasize clarity and edge cases |
| ML / Statistics | Modeling, evaluation, experimentation | Core for DS/ML roles |
| System Design | ML systems, data pipelines, serving, RAG | See SYSTEM_DESIGN.md |
| Behavioral / Leadership | Amazon LPs or company values | Strong area — use support stories |
| Project Deep Dive | Past work or take-home | Prepare to discuss your portfolio projects thoroughly |

## Example Amazon-Style Loop (Adapted)

**Round 1 – Coding + Leadership Principle**
- DSA problem (two pointers / sliding window style)
- LP: Customer Obsession → discuss how you handled difficult customer issues and used data/feedback to improve processes.

**Round 2 – Low-Level Design / Domain Modeling**
- Design a system relevant to product (e.g., ticket routing, recommendation for support articles, personalization).
- Discuss extensibility, data models, and trade-offs.

**Round 3 – Mixed / Bar Raiser**
- Algorithm (graph / topological sort style if coding)
- Or ML system design (task scheduling for model training, dependency handling, retries).
- Deeper behavioral.

**Round 4 – System Design**
- Design a read-heavy or personalization system (e.g., Kindle-like content delivery, recommendation feed, search ranking).
- Cover data modeling, offline/online paths, evaluation, monitoring, and failure handling.
- Discuss AI usage and guardrails if relevant.

## Leadership Principles — Support Background Mapping

| Principle | Support Experience Angle |
|-----------|--------------------------|
| Customer Obsession | Escalations, root-cause of repeated issues, feedback loops |
| Ownership | End-to-end handling of complex tickets, process improvements |
| Dive Deep | Analyzing patterns in tickets, data-driven insights |
| Bias for Action | Prioritizing and resolving under time pressure |
| Earn Trust | Clear communication with customers and internal teams |

Prepare 2–3 STAR stories per principle.

## Preparation Resources Mentioned in the Shared Experience
- DSA: Striver, codestorywithmik
- HLD: TargetTrek
- System Design: AlgoMaster
- Concept & Coding: Shrayansh (Udemy/YouTube)

For ML/AI roles, supplement heavily with the resources in RESOURCES.md and SYSTEM_DESIGN.md.