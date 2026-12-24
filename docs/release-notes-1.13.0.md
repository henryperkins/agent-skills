# WordPress skills 1.13.0

Upstream sync, December 23, 2026. Merges `WordPress/agent-skills` `trunk`
through `e6d9f2b` (2026-12-14) into the fork's 1.12.3 line and ships the
upstream additions alongside the fork's existing policies.

## New skill

- **wp-ability-development** — design and review ability schemas, CRUD
  behavior, permissions, and side-effect annotations. Routed from
  `wordpress-router`, listed in the README and skill inventory, and covered
  by two scenarios (contract review and MCP-ready annotations).

## Updated skills

- **wp-abilities-verify** — adds exported-MCP verification guidance
  (`references/mcp-verification.md`, new MCP scenario), reports unrun MCP
  checks as `UNVERIFIED`, and adopts upstream's stricter
  `destructive: false` rule: overwriting or removing existing state FAILs.
  The fork's stricter `readonly` policy, raw/filtered enumeration, exposure
  checks, schema lints, and report sections remain.
- **wp-plugin-directory-guidelines** — adds the Plugin Check (PCP)
  validation workflow and `references/plugin-check.md`, four new scenarios,
  and literal `License:` / `License URI:` header guidance when recommending
  corrections. The fork's policy that `License URI` is optional is
  unchanged.
- **wp-performance** — `wp doctor check` now requires `--all` or named
  checks; updates the skill, reference, and scenario accordingly.
- **wordpress-router** — routes ability design and review requests to
  `wp-ability-development`.
- **wp-abilities-api** — incorporates the upstream category-description
  note in `references/php-registration.md`.

## Repository

- Adds `SECURITY.md`.
- Adds the CLI-harness plugin marketplace manifests (`plugin.json`,
  `.codex-plugin/`, `.cursor-plugin/`, `.agents/plugins/marketplace.json`)
  and aligns every manifest's version with `.claude-plugin/plugin.json`
  at `1.13.0`; `shared/scripts/validate-skills.mjs` enforces the match.
- Adds `shared/scripts/validate-skills.mjs` (upstream's lightweight
  metadata/triage validator), aligned with this fork's dual compatibility
  baseline and `Use when` description contract.
- Keeps the fork's full `eval/harness/run.mjs` harness, workflows,
  `scaffold-skill.mjs`, and fork-maintained Core AI indices. The upstream
  branch's Nov/Dec index refreshes were not merged because the fork owns
  its release baseline; advancing those indices stays a separate,
  source-reviewed maintenance step.
- Adds upstream's new scenarios and keeps the fork's scenario schema.

## Verification

- `node eval/harness/run.mjs` (strict)
- `node shared/scripts/validate-skills.mjs`
- `node shared/scripts/check-upstream-drift.mjs` (22 checks, green)
