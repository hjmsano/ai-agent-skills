# Domain frameworks reference

Loaded on demand during Phase 1 planning. For each work item, pick the
matching methodology and apply it instead of improvising. These are
recognized, standard approaches — using them reduces rework and token spend.

## Investigation / root-cause analysis

- Hypothesis-driven debugging: list candidate causes, design the cheapest test that
  discriminates between them, eliminate, repeat.
- 5 Whys for causal chains; timeline reconstruction for incidents.
- Differential analysis: what changed between working and broken states.
- Output: ranked causes with evidence and confidence, plus the disconfirming test for each.

## Code reading / comprehension

- Start at entry points, then follow the call graph outward; map data flow, not just control flow.
- Read the tests first — they encode intended behavior and edge cases.
- Map module boundaries and dependencies before diving into any single file.
- Output: a structural map (entry points, key modules, data flow) before line-level detail.

## Development / implementation

- Spec → design → TDD (red → green → refactor) → self-review.
- Prefer small, trunk-based, independently reviewable changes over one large change.
- Define acceptance criteria up front; write the test that proves them.
- Output: working change + tests + a short rationale for design choices.

## Security review

- Threat-model with STRIDE (Spoofing, Tampering, Repudiation, Information disclosure,
  Denial of service, Elevation of privilege).
- Check against OWASP Top 10 / ASVS for web and app surfaces.
- Enumerate the attack surface; review for least-privilege and secrets handling.
- Output: findings by severity with affected surface and a remediation direction.
  (Stay at the level of identifying and explaining risks and standard mitigations.)

## Monitoring / observability

- Four golden signals: latency, traffic, errors, saturation.
- RED method (Rate, Errors, Duration) for request-driven services.
- USE method (Utilization, Saturation, Errors) for resources.
- Tie alerts to SLOs and error budgets, not raw thresholds.
- Output: the signals to watch, where to instrument, and alert conditions tied to objectives.

## Documentation

- Diátaxis: separate tutorials, how-to guides, reference, and explanation — do not mix modes.
- Docs-as-code: version with the source; keep examples runnable.
- Audience-first: state who it's for and what they can do after reading.
- Output: content placed in the correct Diátaxis quadrant for its purpose.

## Data analysis

- Question → hypothesis → exploratory analysis → validation → conclusion.
- Check data quality and assumptions before modeling; keep the analysis reproducible.
- Output: the question answered, method, caveats, and confidence.

## Extending this file

Add a new section when a recurring task type has an established methodology. Keep each
entry to: when it applies, the named framework(s), and the expected output shape.
