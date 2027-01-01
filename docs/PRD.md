# Course Design Engine — PRD v0.1
Status: preliminary; January 1, 2027.

## Vision
Create a subject-agnostic, research-grounded instructional design engine for self-directed learners. Unlike a generic AI outline generator, it must produce coherent curricula, substantive lessons, practical work and aligned assessments.

## Requirements
- FR-01: Learner profile: subject, existing knowledge, target competency, purpose, time budget, depth, constraints and optional diagnostic.
- FR-02: Research authoritative sources and existing curricula; record provenance, dates, uncertainty and coverage gaps.
- FR-03: Map measurable competencies and prerequisite dependencies; detect cycles and missing foundations.
- FR-04: Generate flexible program/path/course/module/lesson hierarchy with objectives, duration and completion criteria.
- FR-05: Generate substantive lessons with prerequisite review, motivation, concepts, terminology, examples, misconceptions, guided and independent practice, assessment, summary and references as appropriate.
- FR-06: Pluggable instructional profiles for programming, mathematics, engineering, business, humanities and languages.
- FR-07: Exercises spanning recall, understanding, application, analysis, evaluation and creation where relevant.
- FR-08: Objective-aligned assessments with rubrics and configurable mastery criteria; do not equate completion or a single quiz with mastery.
- FR-09: Later adaptive reinforcement, alternative explanations, prerequisite review and spaced retrieval.
- FR-10: Verify accuracy, coverage, sequencing, depth, clarity, practicality, alignment, source quality, consistency and accessibility. Test executable examples when feasible.
- FR-11: Export Markdown and JSON initially; HTML, PDF, EPUB, SCORM, xAPI and notebooks later.
- FR-12: Version courses and regenerate individual components without unnecessarily replacing unaffected material.

## Architecture
Learner input -> research -> competency mapping -> curriculum -> instructional design -> content generation -> assessment -> quality verification -> export. These are logical responsibilities, not mandatory separate services or agents.

## Nonfunctional requirements
Provider independence, modularity, open formats, traceable sources, versioned prompts/configuration, efficiency, privacy, credential protection, cost control and offline study. Never publish personal learner data or credentials.

## MVP
A local CLI that generates a complete small course with sources, competency map, lessons, exercises, assessments and basic validation, exporting Markdown and JSON. Proposed Python/Pydantic/pytest and YAML configuration; technology choices are provisional. No required database, paid infrastructure or frontend.

## Acceptance
Generate two substantially different subject courses; validate schema and dependencies; map objectives to instruction and assessment; include substantive explanations, worked examples and independent exercises; preserve real references; test technical examples where feasible; export usable Markdown/JSON; personally complete one pilot and record demonstrated weaknesses. Do not claim educational effectiveness until tested.

## Deferred
Accounts, cloud storage, advanced analytics, adaptive learning, interactive editors, automated review scheduling, LMS integration and collaboration.

## Relationships
Independent engine; optional Master Harness integration and Thunderbolt Learning Hub consumption later. No dependency on either.

## Open decisions
Pilot subjects, provider, language/runtime, cost ceiling, licensing and assessment thresholds. Educational research remains pending; this PRD is a proposed baseline, not validated research.
