# YarnQualityInsightMesh — Product Discovery Questions

**Status:** open discovery agenda. These questions are not evidence that a customer, process, or requirement has been validated.

## Customer and first use case

1. Which mill type, production process, yarn segment, and customer problem should be investigated first?
2. Who experiences the quality-variation problem most directly: quality staff, process engineers, production supervisors, mill leadership, or downstream customers?
3. Who owns the budget and who is accountable for acting on a quality insight?
4. What is the current workflow from detecting a deviation to explaining it, deciding what to do, and confirming the result?
5. What is the cost of late detection, off-spec production, rework, waste, claims, or unnecessary process interruption in the candidate use case?
6. Which one decision would improve if variation could be predicted or explained more effectively?

## Quality outcome and reference evidence

1. What does “production variation” mean for the selected yarn and process?
2. Which quality outcomes matter to the mill and its buyers?
3. Which laboratory or reference method defines each outcome, and how often is it measured?
4. Which candidate metrics—if any—are appropriate for the first use case? Examples to validate may include evenness, strength, count variation, imperfections, hairiness, or application-specific properties.
5. How are samples linked to material lots, production runs, machines, shifts, and finished packages?
6. What are the acceptable limits, customer specifications, and consequences of false acceptance or false alarms?

## Input data and process context

1. Which incoming-material properties are measured, by whom, and at what point in the process?
2. Which machine settings are recorded, and how are setting changes timestamped?
3. Which process conditions are available and sufficiently reliable for analysis?
4. What does “operator context” mean in the candidate mill workflow? Can shift/team/process context answer the question without identifying an individual?
5. Which records are available historically, at what granularity, and for how long?
6. Are identifiers and timestamps consistent enough to align material, machine, process, and quality observations?
7. How are missing, corrected, delayed, manually entered, or conflicting records handled?
8. Who owns each data source and can authorize its use for this purpose?

## Prediction and explanation

1. What should be predicted, at what point, and how far in advance would the result be useful?
2. Is the need to forecast a quality outcome, identify a deviation, estimate risk, or explain an already observed variation?
3. What baseline method does the mill use today?
4. What evidence would make an explanation useful and credible to a quality/process professional?
5. How should the product communicate uncertainty, missing data, alternative explanations, and model limitations?
6. How will evaluation prevent leakage across lots, machines, shifts, time periods, or repeated measurements?
7. What false-positive and false-negative rates are acceptable for the intended decision?
8. How will model drift, new materials, changed settings, maintenance, and process changes be detected and handled?

## Human workflow and operator protection

1. Who reviews a prediction or explanation, and who may act on it?
2. What evidence must be visible before a user treats an insight as worth investigating?
3. How will users reject, correct, or annotate an incorrect explanation?
4. How can operator context be minimized, aggregated, and made transparent?
5. What notice, consultation, access, correction, and retention protections are required for worker-related data?
6. How will the product prevent individual productivity scoring, covert monitoring, or employment decisions?

## Value and adoption

1. Which measurable outcome would demonstrate value: reduced variation, fewer off-spec lots, lower waste, faster root-cause investigation, improved consistency, or another mill-defined result?
2. What baseline and observation period are required?
3. Who would sponsor a pilot and what would make it safe to stop?
4. What integration, support, training, and change-management effort would be acceptable?
5. Which existing vendor systems already solve enough of the problem?
6. What unmet workflow or data gap remains after evaluating Uster, Loepfe, Rieter, and Saurer offerings?

## Security, rights, and governance

1. What legal and contractual rights govern incoming-material, production, machine, laboratory, and operator-context data?
2. What data can leave the mill, and what must remain under mill control?
3. What access roles, audit history, retention, deletion, and incident-response expectations apply?
4. What worker consultation, privacy, employment, and cross-border data obligations apply in each target market?
5. What security review is required before connecting to production or machine networks?
6. What claims, quality decisions, or operational actions must remain outside the product?

## Evidence required before a pilot

- A named customer/mill problem and accountable sponsor.
- A defined process segment, quality outcome, reference method, and decision workflow.
- Authorized and representative data with documented provenance and quality.
- A baseline and leakage-resistant evaluation protocol.
- Agreed error costs, uncertainty presentation, and human oversight.
- A data-protection and operator-context boundary approved by relevant stakeholders.
- A pilot stop condition and a way to verify measured outcomes.

Until these questions are answered, the product remains at concept/discovery stage. No architecture, implementation plan, or deployment choice is implied.
