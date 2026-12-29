# YarnQualityInsightMesh — Capability Scope

**Status:** concept/discovery. Every capability below is a hypothesis for validation, not a claim that software exists.

## Authorized product direction

Predict and explain yarn-production variation using incoming-material properties, machine settings, process conditions, and operator context to support continuous quality improvement beyond laboratory testing.

## Proposed capability hypotheses

| Area | Candidate outcome | Evidence required before commitment |
|---|---|---|
| Context alignment | Relate authorized material, machine, process, operator-context, and quality observations to the same production unit or period. | Agreed identifiers, timestamps, data ownership, coverage, and alignment rules. |
| Variation analysis | Help a quality/process user investigate where and when production or quality varied. | A mill-defined variation problem and reference quality observations. |
| Prediction | Estimate a clearly defined future or downstream quality outcome, if the data supports it. | A specific target, prediction horizon, representative historical data, held-out evaluation, calibration, and acceptable error costs. |
| Explanation | Show evidence and possible contributing factors behind a prediction or observed variation. | Domain review, explanation stability, missing-data behavior, and protection against causal overclaiming. |
| Continuous-improvement support | Help a responsible user compare hypotheses and record whether a human-led intervention improved the chosen outcome. | A validated workflow, baseline, intervention protocol, and measurement method. |

These candidate capabilities do not imply real-time operation, universal process coverage, automated recommendations, or a particular model or interface.

## Candidate input domains

Only the following four domains are part of the authorized product description:

- Incoming-material properties.
- Machine settings.
- Process conditions.
- Operator context.

The actual fields, granularity, data sources, retention, and permitted joins remain open. No particular fiber, yarn type, machine generation, spinning technology, sensor, laboratory instrument, ERP, MES, or historian is assumed.

## Candidate quality outcomes

The product discovery process must establish which quality outcomes matter for the first use case and which reference method defines them. Examples such as yarn evenness, strength, count variation, imperfections, hairiness, or other application-specific characteristics are only candidate discussion prompts; none is a committed supported metric.

## Explicit exclusions

- Replacing laboratory testing, sampling plans, reference methods, customer specifications, or human quality approval.
- Issuing certificates, compliance statements, or guaranteed quality grades.
- Autonomous machine control, automatic setpoint changes, process shutdown, or closed-loop optimization.
- Treating statistical association as causation.
- Claiming predictive accuracy without representative, time-aware, held-out validation.
- Individual operator productivity scoring, worker surveillance, emotion inference, or employment decisions.
- Collecting personal data or detailed operator histories by default.
- Assuming that all machines, mills, yarn types, materials, or process stages can be integrated.
- Replacing source systems or becoming the authoritative production/laboratory record.

## Safety, trust, and data boundaries

- Use operator context only when it is necessary for a defined production-quality purpose and can be handled lawfully and transparently.
- Prefer the least identifying granularity that can answer the validated process question; evaluate shift/team context before individual-level context.
- Make data provenance, missingness, uncertainty, and known limitations visible.
- Keep a qualified human responsible for interpreting results and deciding whether to investigate.
- Do not expose a model output as a quality release decision or machine instruction.
- Establish access, retention, correction, audit, and security requirements before any pilot with real mill or worker data.

## Validation gates

1. Confirm a specific mill problem and the decision that better information would support.
2. Define the production unit, quality outcome, reference test, and prediction horizon.
3. Confirm rights and operational permission for each input domain.
4. Assess coverage, accuracy, timestamp alignment, missingness, and process changes.
5. Establish a baseline and compare against a time-separated or otherwise leakage-resistant holdout.
6. Measure false alarms, missed deviations, calibration, explanation usefulness, and performance across relevant production conditions.
7. Validate the workflow with quality/process professionals and affected operators.
8. Keep laboratory and human approval controls intact during any pilot.

No architecture, technology, model family, integration pattern, storage, deployment, or implementation decision is approved here.
