# R01 — Instructional design
Date: 2027-01-01. Focused desk review; not a systematic review.
## Evidence and scope
University of Toronto's backward design guide [1] describes planning outcomes and evidence before instruction. NIU's Gagné guide [2] provides a lesson design heuristic. Merrill's 2002 synthesis [3,4] emphasizes authentic tasks, prior knowledge, demonstration, practice and integration. These are design frameworks, not proof that one fixed sequence is optimal.
## Proposed implementation rules
| ID | Rule | Acceptance check |
|---|---|---|
| ID01 | Define target performance, conditions and success criteria before content | Each objective has a measurable verb and evidence specification |
| ID02 | Map prerequisites before sequencing | Graph has no cycles or missing dependencies; prerequisite is taught or diagnosed |
| ID03 | Design assessment before lesson prose | Each essential objective maps to at least one task and rubric |
| ID04 | Anchor units in meaningful applications | Each applied module has an authentic task or documented exception |
| ID05 | Activate prior knowledge and demonstrate reasoning | Lesson includes prerequisite prompt and explained example where applicable |
| ID06 | Move from support to independent application | Practice includes guidance and a separate unaided task |
| ID07 | Provide corrective feedback and transfer opportunity | Answer key explains errors; task changes context without requiring untaught skills |
| ID08 | Adapt format to subject and expertise | Profile specifies appropriate evidence, examples and exceptions |
## Generation contract
Input learner baseline, goal, constraints and sources. Output competency graph, assessment blueprint, ordered modules, lesson specifications, content and validation report. Use stable IDs across artifacts. Do not let content generation invent new prerequisites silently. If time budget is insufficient, narrow scope or report mismatch rather than compressing essential teaching.
## Example
Goal: write reusable JavaScript functions. Evidence: independently implement and test a function for a new input/output problem. Prerequisites: expressions, variables and relevant control flow. Instruction: explain parameters, return values and invocation; trace an example; complete a partial function; implement a different function independently. Rubric checks output, edge cases and explanation. For history, replace executable tests with source interpretation and reasoned argument.
## Limits and next steps
ADDIE, Bloom, UDL and PRIMM remain candidate extensions, not independently reviewed here. No mandatory nine-section lesson, fixed duration or universal mastery threshold. Validate rules in pilots; a structural pass cannot establish learning effectiveness.
## Sources
1. University of Toronto, Backward Design: https://onlinelearning.utoronto.ca/backward-design/
2. Northern Illinois University, Gagné's Nine Events: https://www.niu.edu/citl/resources/guides/instructional-guide/gagnes-nine-events-of-instruction.shtml
3. Merrill (2002), First Principles of Instruction, ETR&D 50(3), 43–59: https://eric.ed.gov/?id=EJ657839
4. MIT Open Learning, First principles of instruction: https://openlearning.mit.edu/mit-faculty/research-based-learning-findings/first-principles-instruction
