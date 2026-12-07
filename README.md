<div align="center">

# 🔄 Mobility Behavior Monitoring

**Process modeling, simulation and process mining of an MLOps pipeline that builds and runs a mobility behavior classifier.**

[**Report (PDF)**](docs/report.pdf) · [BPMN models](#bpmn-models) · [Simulation](#simulation-bimp) · [Process mining](#process-mining) · [Credits](#credits)

![BPMN 2.0](https://img.shields.io/badge/BPMN-2.0-1f6feb)
![Signavio](https://img.shields.io/badge/modeled_in-Signavio-5a5a5a)
![BIMP](https://img.shields.io/badge/simulation-BIMP-2e7d32)
![ProM](https://img.shields.io/badge/mining-ProM-b71c1c)
![Apromore](https://img.shields.io/badge/mining-Apromore-6a1b9a)
![Disco](https://img.shields.io/badge/mining-Disco-0277bd)
![University of Pisa](https://img.shields.io/badge/University_of_Pisa-Dec_2024-003c71)

![BPMN model of the Develop Classifier process](docs/images/bpmn-develop-classifier.png)

</div>

The project models an MLOps "machine learning factory" that builds and runs a classifier for mobility behavior
monitoring. The pipeline has these stages: configure the systems, prepare sessions, generate the learning set,
develop the classifier, classify sessions in production and evaluate the classifier's performance.

## Process landscape

<p align="center"><img src="docs/images/process-landscape.png" alt="Process landscape" width="560"></p>

| Phase | Steps |
|---|---|
| **Configure service** | received order, configure service |
| **Prepare session** | received records, create raw session, create prepared sessions |
| **Generate learning sets** | collect prepared sessions, check session quality, generate learning sets |
| **Develop classifier** | train, validate and test the classifier |
| **Classify session** | received session, classify session, provide label |
| **Evaluate classifier performance** | compare labels, evaluate classifier |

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

## BPMN models

| Develop classifier (development and production systems) | Generate learning sets (segregation system) |
|---|---|
| ![Develop classifier](docs/images/bpmn-develop-classifier.png) | ![Generate learning sets](docs/images/bpmn-generate-learning-sets.png) |

The other models in [`bpmn/`](bpmn) cover configure systems, ingestion and preparation, production (classify
session) and evaluation.

## Simulation (BIMP)

Each token is a session: the As-Is scenario injects 5,550 sessions (5,000 production, 500 development, 50 evaluation),
and the gateway probabilities follow from these numbers (for example, only 1 session in 5,550 goes through the
configuration of the systems).

![BIMP heatmap of activity durations, As-Is](docs/images/bimp-heatmap-duration.png)

*As-Is heatmap of activity durations in BIMP: "Check validation results" is the slowest task.*

The To-Be model uses a hyperparameter recommendation and removes the inner validation loop. Average durations,
As-Is vs To-Be:

| Task | As-Is | To-Be |
|---|---|---|
| Configure development system | about 1 min | 25.3 s |
| Set # iterations | 10 s | 4 s |
| Check validation results | 2.1 min | 8.2 s |

## Process mining

| Disco transition map | ProM discovered BPMN model |
|---|---|
| ![Disco transition map](docs/images/disco-transition-map.png) | ![ProM BPMN model](docs/images/prom-bpmn-model.png) |

Disco counts total (absolute) frequency, Apromore counts case frequency, so the same log gives different numbers:
the configuration tasks have 63 tokens in Disco and 56 in Apromore, "Set # iterations" 46 and 17.

Quality of the models discovered from the original log:

| Model | Fitness | Simplicity | Precision | Generalization |
|---|---|---|---|---|
| ProM | 0.92 | 57 | 0.791 | 0.977 |
| Apromore | 0.99 | 74 | 0.804 | 0.994 |

The report then adds violations to the log (skipping the training phase, jumping straight to "Configure
development system", skipping hyperparameter validation) and mines the modified log again.

## Built with

Signavio for the BPMN models, BIMP for the As-Is and To-Be simulations, ProM, Apromore and Disco for process mining.

## Credits

Project of the *Process Mining and Intelligence* course, Master in Artificial Intelligence and Data Engineering,
University of Pisa (December 2024), by **Camila Seco, Jad Mahmoud, Matilde Roseiro and Reza Almassi**.

Jad's parts: Configure Development System, the classifier validation tasks (iterations, learning plot,
validation and test results), To-Be task-level modeling, the As-Is/To-Be comparison, and process mining with
ProM, Apromore and Disco (with Reza).
