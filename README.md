# Mobility Behavior Monitoring: process modeling and process mining

Project of the *Process Mining and Intelligence* course, Master in Artificial Intelligence and Data Engineering,
University of Pisa (December 2024), by **Camila Seco, Jad Mahmoud, Matilde Roseiro and Reza Almassi**.

The project models an MLOps "machine learning factory" that builds and runs a classifier for mobility behavior
monitoring. The pipeline has these stages: configure the systems, prepare sessions, generate the learning set,
develop the classifier, classify sessions in production and evaluate the classifier's performance.

## Contents

| Path | What it is |
|---|---|
| [`docs/report.pdf`](docs/report.pdf) | full report (69 pages): the sections below, with who did each part |
| [`bpmn/`](bpmn) | BPMN models of each system: configure systems, ingestion and preparation, segregation, development, production (classify session), evaluation |
| [`simulation/collapsed-workflow.bpmn`](simulation/collapsed-workflow.bpmn) | collapsed workflow used for the BIMP simulation |
| [`simulation/screenshots/`](simulation/screenshots) | BIMP simulation results |

## What the report covers

1. **Process landscape and BPMN models** of the six phases.
2. **Task modeling** of the human tasks: use cases, detailed use cases and mockups for configuring each system,
   checking data balancing and coverage, setting iterations, checking learning plots, validation and test results,
   and evaluating the classifier.
3. **Data model** of the ingestion, preparation, segregation, development, production and evaluation systems.
4. **Simulation**: As-Is and To-Be simulation in BIMP (handoff, service and task level), with a comparison of the
   two.
5. **Process mining** on the event log: transition maps in Apromore and Disco, BPMN discovery with ProM and
   Apromore, a log with violations, and statistics on the modified log.

Jad's parts: Configure Development System, the classifier validation tasks (iterations, learning plot,
validation and test results), To-Be task-level modeling, the As-Is/To-Be comparison, and process mining with
ProM, Apromore and Disco (with Reza).
