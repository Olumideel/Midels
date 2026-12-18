# Global Culinary Hub — Current Release Blocker Audit

**Audit date:** 18 December 2026  
**Repository:** [Olumideel/Midels](https://github.com/Olumideel/Midels)  
**Supabase project:** `sdbgrnixnnybaqhunlmh`

This is a read-only operational audit. It supersedes stale statements in older November launch notes where live state differs. It is not production release approval.

## Supabase live state

- Supabase project reports **ACTIVE_HEALTHY** and PostgreSQL 17.6.
- Production migration ledger currently contains **31 recorded versions**, ending at `20261106121646`.
- Supabase branch inspection reports only the production `main` branch, with branch status **MIGRATIONS_FAILED** and preview project status **ACTIVE_HEALTHY**. A healthy project status does not mean migration history is reconciled or that the preview/replay pipeline is release-safe.
- The recorded ledger includes original baseline versions and the November feature/security migrations. Do not repair the migration history by guessing missing SQL, renaming applied versions, resetting production, or pushing speculative migrations.

## Current security findings (Supabase Advisor)

- One anonymous-callable SECURITY DEFINER function: `public.verify_course_certificate(text)`. Anonymous certificate verification is an intended public feature, but its returned fields and execution grants need explicit review.
- Fifteen SECURITY DEFINER functions are executable by authenticated users. Review authorization inside each function individually; do not blanket-revoke because some are user-facing RPCs.
- Leaked-password protection is reported disabled. Enable only through the approved Auth configuration workflow and verify impact on sign-up/password reset.
- Advisor findings are warnings, not proof that each function is exploitable. Function-level authorization review and negative tests are still required.

## GitHub candidate status

- PR #43 integrates the instructor draft-course editor, Paystack metadata checks, timestamped webhook signature validation and certificate privacy changes. It remains unmerged.
- PR #44 adds purpose-specific paid-payment entitlement revalidation. It remains unmerged.
- PR #47 is draft/blocked: subscription period checks must not be retrofitted into an already-applied migration; it needs a new migration after a reproducible CLI/test workflow exists.
- PR #51 is draft/blocked: proposes shared transaction-scoped locks and refund/repurchase protection. GitHub Actions run #59 passed static/type/workflow checks on its exact head, but no executable PostgreSQL concurrency test or full migration replay has been demonstrated.
- PR #52 is draft/blocked and depends on #51; paid-but-unfulfilled entitlement recovery requires isolated database and concurrency coverage.
- PR #48 contains the November launch/migration audit. This file records the new live check and should be incorporated into its documentation review.

## Release decision

**Do not merge a payment-sensitive release, deploy new production Edge Functions, apply pending production migrations, or enable live Paystack charges yet.** Current checks do not establish a safe full migration replay, refund/repurchase concurrency behavior, or complete payment-to-entitlement correctness.

Safe next engineering steps:
1. Recover authoritative historical migration SQL and reconcile all 31 recorded versions against source files.
2. Establish a reproducible isolated Supabase/PostgreSQL environment and replay the complete chain from empty.
3. Run integration/concurrency regression cases for payment verification, refunds, repurchase, duplicate webhooks, subscription periods, paid-but-unfulfilled recovery, certificates and RLS.
4. Review each Advisor warning against actual function authorization and test both allowed and denied calls.
5. Re-run CI on the exact integrated release candidate and obtain explicit release approval.

A limited public launch without checkout may be considered only after the public-facing features and security/privacy checks are independently verified. No live charges or seller payouts should be promised.

## Changes made during this audit

No production database schema, migration ledger, Edge Function, secret, payment setting, payment/refund, customer/student record, or live charge was changed. This audit is a documentation commit on the launch-readiness review branch only.
