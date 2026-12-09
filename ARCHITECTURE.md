# Public architecture overview / Arquitectura pública

The following is a **role design**, not a claim that twelve independent AI processes are running. Role responsibilities are conceptual summaries; implementation maturity varies.

| Role | Public responsibility / Responsabilidad general |
| --- | --- |
| CUSTODIO | Identity and access / Identidad y acceso |
| ESCUDO | Threat detection and containment / Detección y contención |
| JUSTICIA | Governance and review / Gobernanza y revisión |
| FORJADOR | Engineering and construction / Ingeniería y construcción |
| EJECUTOR | Authorized operations / Operaciones autorizadas |
| SANADOR | Diagnosis and repair proposals / Diagnóstico y propuestas de reparación |
| SABIO | Knowledge and memory / Conocimiento y memoria |
| ARQUITECTO | Planning / Planificación |
| MENSAJERO | Communication and coordination / Comunicación y coordinación |
| VIGÍA | Observability / Observabilidad |
| EXPLORADOR | Research and discovery / Investigación y descubrimiento |
| EVOLUCIÓN | Evaluation and improvement / Evaluación y mejora |

## Experiment boundary

In the recent conversation experiment, ARQUITECTO, SABIO, MENSAJERO, JUSTICIA, SANADOR and EVOLUCIÓN contribute to a bounded workflow. Most of these functions are deterministic; one local model call is possible per authorized pilot. The experiment does not constitute six independent model agents deliberating.

## Design priorities

Human approval, bounded action, traceable results and isolation of untrusted model output. Private implementation details, internal policies, operational records and credentials are not part of this showcase.
