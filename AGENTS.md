# workflows-starter-template agent guide

Read the existing module documentation and source before making changes.
Preserve unrelated work and use a focused branch for repository changes.

## Code Review Rules

These rules apply to PR reviews, together with the repository guidance above.
The shared technical recipe is maintained in
[BestBazaar's review library](https://github.com/amtech-digital/bb-nextjs-sxa/blob/develop/docs/prompts/15-code-review.md).
The checks below are self-contained so automated reviews do not depend on
access to another private repository.

- Review the exact PR base/head and introduced changes; read relevant callers,
  tests, configuration and the owning module guide. Treat dated audits and
  filled examples as context, and verify current behavior in source.
- Prioritize demonstrable defects, unsafe boundaries, compatibility breaks and
  behavioral regressions. Trace a concrete failure before reporting it; assign
  severity from actual impact. Avoid style-only findings and speculative rewrites.
- Check authorization/ownership, server-controlled status transitions, validation,
  transactions, retries/idempotency, concurrency, error handling and sensitive
  logging where affected. Inspect every producer/consumer of changed contracts.
- Extend existing architecture and utilities. Flag duplication or new abstractions
  when they introduce a concrete correctness, security or operational risk.
- Verify that relevant tests assert the requirement and that CI runs them. Label
  checks as passed, failed, skipped or blocked; separate local evidence from
  Stage/production and disclose untested consumers. A build alone proves neither
  deployed behavior nor end-to-end acceptance.
- Report severity-ordered findings with a precise file/line, failure scenario,
  impact and minimal remedy. Use the native GitHub review format for automated
  reviews; for chat reviews, state explicitly when there are no actionable
  findings and identify residual testing gaps.
- Configured GitHub reviews may publish findings on the PR. Reviewing does not
  authorize code fixes, commits, merges, auto-merge, deployment, live mutations,
  real sends/payments, or resolving another reviewer's pending conversations.

### Repository-specific checks

- Read [README.md](README.md) and the affected workflow, Durable Object or UI.
  Check retry-safe workflow steps, event ordering, bounded waits, instance
  isolation, WebSocket lifecycle and Worker binding compatibility. Mocked/local
  checks do not establish deployed Cloudflare behavior.
