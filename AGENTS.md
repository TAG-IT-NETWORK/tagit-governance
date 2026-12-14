# Governance review guide

Review the exact PR head against the current base in two separate passes, one for correctness and one for security. Repeat both if either revision changes.
Keep sensitive findings private under the [reporting policy](https://github.com/TAG-IT-NETWORK/.github/blob/main/SECURITY.md). Omit findings and secrets from PRs, issues, logs and artifacts.

## Code Review Rules

- Distinguish a proposal from an approved decision. Verify dates, scope and authority against approved public records before describing a change as effective.
- Keep draft deliberations, contact information and restricted links out of public documents and sync payloads.

## Validation

Render changed documents locally. For sync changes use a mock destination and confirm drafts stay private and a repeated event is harmless.
Use synthetic data and existing free tools only. Never sign, deploy or publish during review. Record what passed and what could not run.
