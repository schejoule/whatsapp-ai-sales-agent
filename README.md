# AI-Assisted Sales Operations — Architecture Brief

> A production case study in turning fragmented customer conversations, quoting, follow-up, and human escalation into one traceable operating workflow.

## Context

A vehicle-import business was handling enquiries across messaging channels while staff also had to qualify prospects, prepare quotations, update records, and decide when a conversation needed human judgment. The work was repetitive, but mistakes could affect real customers and real transactions.

## The problem

- Customer context was scattered across conversations and manual notes.
- Repetitive questions and quotation preparation consumed operator time.
- Automation needed to stop cleanly when a human took over.
- Pricing and document generation required deterministic business rules, not free-form model output.
- Exceptions needed to reach an operator with enough context to act quickly.

## My role

I designed and operated the end-to-end system: workflow mapping, agent behavior, business-rule boundaries, document generation, CRM synchronization, human handoff, monitoring, and production iteration.

## High-level architecture

```mermaid
flowchart LR
    A[Customer conversation] --> B[Channel gateway]
    B --> C[Conversation orchestrator]
    C --> D{Request type}
    D -->|Routine enquiry| E[AI-assisted response]
    D -->|Quotation| F[Deterministic quote service]
    D -->|Needs judgment| G[Human escalation]
    E --> H[Customer record]
    F --> I[Branded document]
    I --> B
    H --> J[Follow-up workflow]
    G --> K[Operator with context]
```

The language model handles interpretation and conversational drafting. Business-critical calculations, state changes, and document creation are handled by bounded services with validation and auditability.

## Key decisions and trade-offs

### Separate language from business rules

The agent can interpret a request, but it does not invent prices or freely mutate business records. Deterministic services own calculations and document fields. This adds engineering work, but makes important outputs reproducible.

### Treat human takeover as a system state

Human intervention is not a conversational suggestion; it is an explicit state transition. Once an operator takes over, automated customer-facing output is suppressed until the workflow is deliberately resumed.

### Store operational context outside the model

Conversation summaries and deal state are persisted in the business system, then supplied when needed. This avoids treating a model context window as a database.

### Optimize for graceful degradation

If a model or integration is unavailable, the workflow narrows its behavior, preserves the lead, and alerts an operator. A partially automated but safe process is preferable to confident failure.

## What failed and what changed

- **Internal narration could become customer-facing text.** Output boundaries and response validation were tightened.
- **Rules accumulated contradictions over time.** Behavioral instructions were versioned and reviewed like application code.
- **Long-running conversations lost useful context.** Durable summaries and explicit workflow state were introduced.
- **Human and automated replies could overlap.** Takeover detection became a hard routing rule instead of a prompt preference.

## Outcomes

- Routine enquiries and quotation preparation move through one consistent workflow.
- Operators receive higher-context escalations instead of raw message alerts.
- Customer records and follow-up status remain aligned with conversations.
- Branded quotations and related documents are generated from controlled templates.
- The system runs in production with human oversight for consequential decisions.

## Technology categories

Messaging integration, TypeScript/Node.js services, Python document generation, PostgreSQL-compatible data storage, event-driven automation, and AI model orchestration.

## What this brief intentionally omits

This repository contains no source code, customer data, credentials, endpoints, pricing formulas, database schema, infrastructure details, automation schedules, provider routing, or internal operating rules.

## About

Built and operated by **Jamal Gilbert** at **Schejoule**.

[Portfolio](https://jamal-gilbert-portfolio.lovable.app) · [LinkedIn](https://linkedin.com/in/jamalgilbertgy) · [jgilbert@schejoule.com](mailto:jgilbert@schejoule.com)
