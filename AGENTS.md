# Feature-First Development — Global Engineering Policy

Apply this policy across all projects, repositories, Codex sessions and delegated development work.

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

The overarching objective is to maximize usable functionality and business value per unit of time, cost and effort.
