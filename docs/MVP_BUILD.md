# MVP implementation assignment
Build a complete working vertical slice before polishing. Use framework/MASTER-FRAMEWORK.md and standards/RULES.json. Python CLI and local files are proposed defaults; choose simpler alternatives if justified.
## Deliverable
CLI accepts learner configuration and source material, generates competency graph, assessment blueprint, curriculum, lessons, exercises, separate answer keys, review queue and verification report; exports Markdown and JSON. Provide a deterministic fixture provider for offline tests and one real provider adapter configured by environment variables. Never commit credentials. Source retrieval may initially be user-supplied; explicitly label unsupported claims and do not pretend retrieval occurred.
## Build sequence
1. Minimal schemas and fixture-driven end-to-end export.
2. Real provider adapter and stage prompts; validate outputs, retry boundedly, preserve stage artifacts.
3. Structural checks: unique IDs, references, acyclic prerequisites, sequence, essential objective coverage, answer separation, valid exports.
4. Generate two small contrasting courses (JavaScript and introductory history proposed); inspect lessons, test runnable code in isolated environment where feasible, report gaps.
5. Document setup, commands, test results and limitations. Owner completes one pilot; revise demonstrated issues.
## Acceptance
Fresh checkout can run fixture demo without paid services; tests pass; real generation works when credentials supplied or reports missing credentials clearly; exports are readable and internally consistent; source provenance and unverified claims visible; no unsupported mastery claims. Separate structural verification from factual review. Publish evidence on scoped branch/PR, preserve main, no merge without owner approval.
## Non-goals
Accounts, frontend, database, adaptive scheduler, exhaustive research, multi-agent architecture. Defer noncritical bugs with evidence; do not defer security or correctness blockers.
