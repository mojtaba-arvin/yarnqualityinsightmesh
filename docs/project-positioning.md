# YarnQualityInsightMesh — Product Positioning and Scope

## Canonical product definition

YarnQualityInsightMesh is a proposed yarn-quality intelligence product that predicts and explains production variation using incoming-material properties, machine settings, process conditions, and operator context to support continuous quality improvement beyond laboratory testing.

**Stage:** concept/discovery. This is an authorized product direction, not evidence of an implemented or validated product. No customer validation, mill observation, controlled production data, pilot, or prediction-accuracy result is recorded.

The canonical product overview is maintained in [docs/product-overview.md](product-overview.md); proposed capabilities, exclusions, and data boundaries are maintained in [docs/capability-scope.md](capability-scope.md). This document is the product-positioning entry point and must remain consistent with those sources.

## Positioning hypothesis

Position YarnQualityInsightMesh as a context and explanation layer for yarn-production quality variation—not as a replacement for laboratory testing, a certified quality system, or an automatic machine-control product.

The potential value is connecting authorized incoming-material properties, machine settings, process conditions, operator context, and quality observations so a quality or process professional can investigate variation and understand possible contributing factors. A defensible market distinction has not been established; established suppliers already combine laboratory testing, in-line quality monitoring, machine data, and mill-level analytics.

## Intended value

The product hypothesis is to help a qualified user:
1. Bring relevant material, machine, process, operator-context, and quality observations into a common view.
2. Identify a production variation or quality outcome that warrants investigation.
3. Review evidence-backed explanations of possible contributing factors, including missing and uncertain evidence.
4. Examine predictions or hypotheses with an accountable quality/process professional.
5. Inform a human-led continuous-improvement activity.

This is a conceptual outcome, not a validated workflow, implemented feature, or claim of prediction accuracy.

## Input and quality boundaries

The authorized product description names four broad input domains:
- Incoming-material properties.
- Machine settings.
- Process conditions.
- Operator context.

The actual fields, granularity, data sources, retention, and permitted joins remain open. No particular fiber, yarn type, machine generation, spinning technology, sensor, laboratory instrument, ERP, MES, or historian is assumed.

The first yarn/process segment and quality outcomes remain undecided. Candidate metrics such as evenness, strength, count variation, imperfections, or hairiness are discovery prompts only; none is a committed supported metric. A reference method and acceptable prediction target must be defined before evaluation.

## Human approval and operator privacy

Laboratory testing, reference methods, customer specifications, and human quality approval remain authoritative. Model outputs and statistical associations must not be presented as proven causes, quality certifications, or release decisions.

Operator context must be necessary for a defined production-quality purpose and handled lawfully and transparently. Prefer the least identifying granularity that can answer the validated process question; evaluate shift/team context before individual-level context. Do not rank, surveil, or score individual operators, infer personal traits, or make employment decisions.

## What YarnQualityInsightMesh is not

- Not a replacement for laboratory testing, reference methods, customer specifications, or quality approval.
- Not a certification system or guarantee of yarn conformance.
- Not an autonomous machine-control or closed-loop optimization product.
- Not proof of causation from statistical association.
- Not a validated predictive model without representative, time-aware, held-out production data.
- Not an individual operator scoring, surveillance, or employment-decision system.
- Not a currently implemented product, production integration, or validated customer outcome.

## Readiness gates

Before implementation, validate:
1. A specific mill, yarn/process segment, buyer, and quality/process workflow.
2. The minimum authorized fields and data owners across incoming materials, machines, process conditions, operator context, and quality observations.
3. Quality metrics and reference methods for the first use case.
4. A prediction target and horizon, representative historical data, time-aware/held-out evaluation, calibration, and acceptable error costs.
5. Explanation stability, missing-data behavior, uncertainty, and protection against causal overclaiming.
6. Operator privacy, lawful purpose, transparent use, data minimization, and least-identifying context.
7. Laboratory testing and human quality approval as authoritative controls.
8. Non-overlap with existing mill/laboratory systems and a validated distribution/support model.

## Open decisions

The first mill, yarn/process segment, quality metric, prediction target/horizon, data sources, process identifiers, operator-context granularity, evaluation method, commercial model, and final product name remain open. No architecture, model, technology, storage, deployment, or implementation decision is approved.

## Product documentation

- [Product overview](product-overview.md)
- [Capability scope](capability-scope.md)
- [Competitor review](competitor-review.md)
- [Naming and brand status](naming-and-brand.md)
- [Product discovery questions](product-discovery-questions.md)
- [Documentation index](documentation-index.md)

No product implementation or production prediction accuracy is introduced by this documentation update.
