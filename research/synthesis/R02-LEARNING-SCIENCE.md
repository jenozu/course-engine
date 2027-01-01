# R02 — Learning science, retention and assessment
Date: 2027-01-01. Focused evidence review.
## Findings
Dunlosky et al. (2013) [1] rated practice testing and distributed practice highly across varied conditions. The IES practice guide [2] supports alternating examples and problems, combining relevant visuals and words, connecting concrete and abstract representations, revisiting key material and asking explanatory questions. Evidence strength varies by recommendation. Its primary audience is school education; adult independent learning requires pilot validation.
## Proposed rules
| ID | Rule | Acceptance check |
|---|---|---|
| LS01 | Include low-stakes recall without visible solutions | At least one relevant retrieval prompt per substantive unit |
| LS02 | Revisit important competencies after delays | Export a review queue linked to competency IDs |
| LS03 | Alternate explained solutions with learner attempts | Procedural units contain both examples and problems |
| LS04 | Explain why steps work, not merely what to do | Worked solution includes reasoning and a why-question |
| LS05 | Link representations where useful | Diagram or concrete example is explicitly mapped to abstract concept |
| LS06 | Separate practice from summative evidence | Independent assessment is not identical to worked example |
| LS07 | Give corrective feedback | Keys include rationale and remediation suggestions |
| LS08 | Track uncertainty in mastery | Store evidence type, date, assistance and performance; distinguish unassessed from failed |
## Assessment architecture
Diagnostic checks identify gaps; formative tasks teach and provide feedback; independent tasks assess target performance; delayed checks probe retention. Store rubric criteria and evidence separately from learner-facing content. Use executable tests for suitable programming tasks and criterion-based rubrics for explanations or projects. Never infer mastery from reading time or completion alone.
## MVP defaults (engineering proposals, not research-derived constants)
Export review prompts for next session, approximately one week and later review; adjust to target retention and actual performance. Include an unseen application task for essential applied competencies. Use rubric-based pass decisions, with critical criteria required and configurable thresholds. No universal percentage or exact optimal spacing claim.
## Pilot
Compare baseline, immediate independent task and delayed parallel task; log assistance, errors and time. Use novel but equivalent problems. Revise lessons when recurring errors expose missing explanations or prerequisites. A single learner pilot establishes usability, not causal effectiveness.
## Limits
No exhaustive cognitive-load or mastery-learning literature review; no evidence for matching instruction to fixed learning styles. Interleaving and spacing depend on material and expertise. Avoid replacing substantive teaching with quizzes.
## Sources
1. Dunlosky et al. (2013), Improving Students' Learning With Effective Learning Techniques, Psychological Science in the Public Interest 14(1), 4–58. https://doi.org/10.1177/1529100612453266
2. IES What Works Clearinghouse (2007), Organizing Instruction and Study to Improve Student Learning. https://ies.ed.gov/ncee/wwc/practiceguide/1
