# Course Engine Master Framework v1.0
Status: proposed baseline for MVP, not empirically validated. 2027-01-01.
## Scope and provenance
Consolidates R01–R03 in research/synthesis. Those reports are preliminary source-linked desk summaries; primary-source and platform observations require verification before claims of validated effectiveness. No fixed learning-style matching, universal mastery threshold or mandatory lesson duration.
## Pipeline
1. Profile: subject, baseline, desired performance, constraints, available time; optional diagnostic.
2. Research: source registry with stable IDs, title, URL, date/version, claim support and uncertainty. Flag unavailable evidence; never invent citations.
3. Competency graph: measurable outcomes with conditions and success criteria; prerequisite edges; detect cycles and missing nodes.
4. Assessment blueprint: define evidence and rubric before writing lessons. Map each essential competency to independent assessment.
5. Curriculum: topologically sequence competencies into optional program/path/course/module layers; estimate instruction, practice and assessment time. Narrow scope or report infeasible time budget.
6. Lessons: motivation, prerequisite retrieval, substantive conceptual explanation, terminology, explained examples, misconceptions, guided practice, independent task, feedback, summary and sources. Adapt sections to subject and expertise; record justified omissions.
7. Verification: structural validation, objective coverage, source traceability, factual review, example tests where feasible, clarity and accessibility. Separate machine checks from human/model judgments.
8. Export: Markdown and JSON, answer keys separate, review queue, manifest and verification report. Preserve IDs and version metadata.
## Instructional profiles
Programming: setup, trace code, modify example, debug, independent implementation, tests and capstone.
Mathematics: representations, derivations, worked problems, faded guidance, novel problems and reasoning rubric.
Engineering: diagrams, calculations, simulations and safe experiments; identify equipment and safety prerequisites; no claim of physical competency without observation.
Business: process maps, scenarios, case analysis, decision rationale and deliverable rubric.
Humanities: primary/secondary source distinction, chronology, comparison, argument and evidence rubric.
Languages: contextual vocabulary, comprehension, production, feedback; distinguish text practice from verified speaking/listening competence.
## Assessment and retention
Diagnostic, formative, independent and delayed evidence are distinct. Record competency ID, task ID, timestamp, assistance, rubric result and limitations. Unassessed is not failed. Require critical rubric criteria; configurable thresholds. Export review prompts for next session, roughly one week and later as provisional defaults, not optimal intervals. Avoid exposing solutions before independent tasks.
## Rules
- **ID01 — Measurable outcomes:** objective has performance, conditions and criteria.
- **ID02 — Prerequisite graph:** acyclic graph; dependencies taught or diagnosed.
- **ID03 — Assessment first:** essential objective linked to task and rubric.
- **ID04 — Authentic application:** applied module has meaningful task or exception.
- **ID05 — Prior knowledge and demonstration:** prerequisite prompt and explained example.
- **ID06 — Fade assistance:** guided and separate independent task.
- **ID07 — Feedback and transfer:** rationale and novel context.
- **ID08 — Subject adaptation:** profile and justified exceptions.
- **LS01 — Retrieval:** unit recall prompt with hidden answer.
- **LS02 — Spacing:** competency-linked review queue.
- **LS03 — Examples and problems:** procedural unit includes both.
- **LS04 — Explain reasoning:** worked solution includes why.
- **LS05 — Representations:** explicit mapping where useful.
- **LS06 — Independent assessment:** distinct from worked example.
- **LS07 — Corrective feedback:** rationale and remediation.
- **LS08 — Mastery evidence:** type, date, assistance, performance; unassessed distinct.
- **P01 — Course manifest:** audience, prerequisites, outcomes, duration, navigation.
- **P02 — Workload:** activity types and time including practice.
- **P03 — Integrated projects:** distributed applied tasks.
- **P04 — Capstone:** multi-competency task and rubric where appropriate.
- **P05 — Setup:** readiness and troubleshooting for tool-dependent courses.
- **P06 — Reference navigation:** glossary or reference index.
- **P07 — Honest delivery:** static tasks labeled static; no unsupported execution claims.
## Release criteria
Block on fabricated sources, material factual errors, missing essential prerequisites, broken required examples, invalid exports or missing essential assessment coverage. Unverified factual claims must be flagged; do not label a draft verified. Other deficiencies enter backlog. A learner pilot tests usability and exposes gaps, not causal educational effectiveness.
## MVP
Single local CLI, provider adapter, structured stage outputs, resume/retry, Markdown/JSON export. Generate a short JavaScript course and contrasting non-programming course; complete one pilot. No frontend, database, multi-agent orchestration or paid infrastructure required. Python is provisional.
