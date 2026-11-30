# AEGIS — AI Claims Agent

An agentic AI-powered insurance claims adjudication engine that validates policy coverage, analyses claim evidence, assesses risk, and determines approval, rejection, escalation or referral with explainable reasoning and auditable decision-making.

## Project Status

🚧 Currently under development.

## Project Objectives

- Automate insurance claims assessment and decision-making.
- Validate claims against policy coverage and business rules.
- Evaluate LLM response quality, performance and cost.
- Ensure explainable decisions and human oversight.

## Decision Outcomes

| Outcome | Description |
|---|---|
| Approved | Claim satisfies policy and assessment criteria. |
| Rejected | Claim fails to satisfy policy or assessment criteria. |
| Escalated | Claim requires higher-level authority or human approval. |
| Referred | Claim requires further investigation or specialist assessment. |

### Business Rules

To simulate real-world insurance claims processing:

- Claims below $1,000 are eligible for automated approval without human intervention.
- Claims of $1,000 and above require human approval.
- Complex, suspicious or ambiguous claims must be referred or escalated regardless of the claim amount.

## Development Methodology

1. **Business Understanding** — Understand business requirements, claims processes and decision rules.
2. **Experimentation** — Establish an experimentation environment using Jupyter Notebook.
3. **Data Understanding** — Examine and understand the available data.
4. **LLM Experimentation** — Test different LLMs through API calls and local inference.
5. **Evaluation and Trade-offs** — Evaluate response quality, accuracy, latency and cost.
6. **Model Selection** — Select the most suitable LLM for each task based on experimental findings.

## Development Methodology
1. Using Pydantic classes to validate and enforce structured, predictable outputs from LLMs instead of unstructured text.
