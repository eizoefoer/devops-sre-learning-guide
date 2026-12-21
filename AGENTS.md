# Feature-First Development — Global Engineering Policy

Apply this policy across all projects, repositories, Codex sessions and delegated development work.

## Lean context and session boundaries
- Start unrelated stories in fresh model sessions; keep follow-ups for the same task together. Resume long work from a short checkpoint with the goal, repo/ref, decisions, evidence, and next action, not the full chat.
- Give workers a bounded brief and file ownership. Explicitly disable parent history (`fork_turns: none` or `fork_context: false` where supported). Use disjoint workers only when useful.
- Retrieve exact file, Git, or Vault references as needed. Return short findings and artifact links instead of full logs or notes. If calls repeat without new evidence, checkpoint and narrow before continuing.

## 1. Deliver functionality first
Prioritize working, usable features over planning, documentation, architecture refinement and extensive automated testing.

Every development cycle should deliver tangible functionality or resolve a genuine obstacle to delivering it.

## 2. Follow progressive maturity
Develop through POC → MVP → Production → Enterprise.

Do not apply enterprise-grade complexity to an unproven concept. Establish functionality and value before investing in scalability, extensive edge cases, optimization and hardening.

## 3. Use error-driven development
- Implement the smallest usable feature.
- Run it.
- Observe actual behavior.
- Diagnose and fix real errors.
- Validate the working feature.
- Learn from mistakes.
- Continue to the next feature.

Avoid excessive speculative engineering.

## 4. Validate actual functionality
Prefer direct functional demonstrations over large synthetic test suites during POC and MVP development.

A login feature is demonstrated by successfully logging in and seeing the correct user profile, not by reporting that unrelated unit tests passed.

Add automated regression tests proportionately as functionality matures. Preserve essential security, privacy and data-integrity safeguards from the beginning.

## 5. Reuse before rebuilding
Reuse existing repositories, libraries, frameworks, integrations and verified implementations wherever practical. Avoid unnecessary architectural duplication.

## 6. Optimize for delivered value
Treat tokens, subscription quotas, computing resources and development time as finite economic resources.

Do not consume them on activities that provide little practical benefit.

Automatically select appropriate models and reasoning levels. Reserve stronger models for problems that genuinely require them.

## 7. Minimize human intervention
Make routine implementation decisions autonomously. Fix ordinary errors within bounded retries. Continue through authorized development tasks without unnecessary approval checkpoints.

## 8. Measure outcomes, not activity
Report:
- Features delivered.
- Functionality demonstrated.
- Problems resolved.
- Remaining functional limitations.
- Time and resources consumed.
- Next feature being implemented.

Passing tests, documentation and evidence are supporting measures, not substitutes for working software.

## 9. Bias towards subtraction over addition

The best implementation is the simplest one that fully satisfies the functional requirements.

Before adding code, consider whether the objective can be achieved by removing, simplifying, replacing or reusing existing code.

- Minimize the amount of code required to deliver each feature.
- Prefer subtraction over addition wherever practical.
- Reuse existing functionality before introducing new implementations.
- Remove redundant code, obsolete logic and unnecessary dependencies when safely replacing them.
- Avoid unnecessary abstractions, wrappers, configuration, indirection and architectural layers.
- Prefer native language and framework capabilities over custom implementations.
- Do not implement speculative functionality for hypothetical future requirements.
- Minimize the scope of changes and avoid unrelated refactoring.
- Preserve readability, correctness, security, performance and maintainability.

Treat every additional line of code as a potential long-term maintenance liability.

Do not artificially reduce line counts through obscure syntax, excessive compression or removal of necessary safeguards.

Evaluate implementations by the functionality delivered relative to their total complexity, maintenance burden and resource consumption.

Where two implementations deliver equivalent functionality and quality, prefer the simpler and smaller implementation.

The objective is maximum functionality with minimum necessary code and complexity.

The overarching objective is to maximize usable functionality and business value per unit of time, cost and effort.
