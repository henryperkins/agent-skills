# Router decision tree (v1)

This is a lightweight routing guide. It assumes you can run `wp-project-triage` first.

## Step 1: classify repo kind (from triage)

Use `triage.project.kind` and the strongest signals:

- `wp-core` → treat as WordPress core checkout work (core patches, PHPUnit, build tools).
- `wp-site` → treat as a full site repo (wp-content present; changes might be theme + plugins).
- `wp-block-theme` → theme.json/templates/patterns workflows.
- `wp-theme` → classic theme workflows (templates PHP, `functions.php`, `style.css`).
- `wp-block-plugin` → Gutenberg block development in a plugin (block.json, build pipeline).
- `wp-plugin` / `wp-mu-plugin` → plugin workflows (hooks, admin, settings, cron, REST, security).
- `gutenberg` → Gutenberg monorepo workflows (packages, tooling, docs).

If multiple kinds match, prefer the most specific:
`gutenberg` > `wp-core` > `wp-site` > `wp-block-theme` > `wp-block-plugin` > `wp-theme` > `wp-plugin`.

## Step 2: route by user intent (keywords)

Route by intent even if repo kind is broad (like `wp-site`):

- **Interactivity API / data-wp-* directives / @wordpress/interactivity / viewScriptModule**
  - Route → `wp-interactivity-api`.
- **AI Client / wp_ai_client_prompt / WP_AI_Client_Prompt_Builder / AiClient::input / EmbeddingBuilder / generate_text_result / using_model_preference / embeddings / semantic search / WP 7.0 AI**
  - Route → `wp-ai-client`.
- **AI provider plugin / Connectors API / Settings → Connectors / CapabilityEnum / SupportedOption / EmbeddingGenerationModelInterface / wp_connectors_init / WP_Connector_Registry / wp_get_connector / connectors_ai_*_api_key / `_ai_` prefix**
  - Route → `wp-ai-connectors`.
- **AI plugin (canonical) / WordPress/ai / Abstract_Feature / Experiments framework / WPAI_* / `wpai_*` hooks / wp_supports_ai / Editorial Updates / Content Translation / Custom Abilities / core/read-content / core/content-query / dashboard AI widgets / Guidelines integration / ai-wp-admin**
  - Route → `wp-ai-plugin`.
- **Design, implement, or review an ability’s schemas, CRUD behavior, or permissions**
  - Route → `wp-ability-development`.
- **Abilities API registration, exposure, or consumption / wp_register_ability / wp-abilities/v1 / @wordpress/abilities / @wordpress/core-abilities / executeAbility / core/abilities store**
  - Route → `wp-abilities-api`.
- **MCP Adapter / mcp_adapter_init / mcp-adapter-default-server / expose abilities to Claude Desktop / Cursor / ChatGPT via MCP**
  - Route → `wp-abilities-api` (see `references/mcp-exposure.md`).
- **Audit a plugin’s REST surface for Abilities candidates / plan ability registrations / abilities migration audit doc**
  - Route → `wp-abilities-audit`.
- **Verify registered abilities / readonly annotation correctness / ability permission gates / exposure metadata (meta.public, show_in_rest, meta.mcp.public) / validate an audit doc**
  - Route → `wp-abilities-verify`.
- **Ambiguous WordPress Playground requests**
  - Route → `wp-playground`, then follow its routing wrapper.
- **Blueprint JSON / Blueprint schema / Blueprint steps / Blueprint bundles**
  - Route → `blueprint`.
- **@wp-playground/cli / server / run-blueprint / build-snapshot / auto-mount / Xdebug**
  - Route → `wp-playground`, then read `references/cli.md` or `references/debugging.md`.
- **playground.wordpress.net / Blueprint Editor / share links / browser-only Playground / WebMCP site tools / Playground MCP / `window.playgroundSites`**
  - Route → `wp-playground`, then read `references/website.md`.
- **wp-env / @wordpress/env / .wp-env.json / Docker-based local WordPress / `wp-env run`**
  - Route → `wp-env`. For a quick, disposable local site without Docker, route → `wp-playground` instead.
- **Blocks / block.json / registerBlockType / attributes / save serialization**
  - Route → `wp-block-development`.
- **Block patterns / patterns/*.php / register_block_pattern / starter page or template patterns**
  - Route → `wp-patterns`.
- **theme.json / Global Styles / templates/*.html / template parts / style variations**
  - Route → `wp-block-themes`.
- **Plugins / hooks / activation hook / uninstall / Settings API / admin pages**
  - Route → `wp-plugin-development`.
- **REST endpoint / register_rest_route / permission_callback**
  - Route → `wp-rest-api`.
- **WP-CLI / wp-cli.yml / commands**
  - Route → `wp-wpcli-and-ops`.
- **Build tooling / @wordpress/scripts / webpack / Vite / npm scripts**
  - Use `wp-project-triage` to inspect existing package scripts, then `wp-block-development` and its `references/tooling-and-testing.md` for WordPress block builds. Preserve the project's configured build system for non-block work.
- **Testing / PHPUnit / Playwright**
  - Use `wp-project-triage` for declared/installed tooling and existing test commands; use `wp-env` to run PHPUnit or E2E tests in the project's WordPress environment. For block-specific checks, read `wp-block-development`'s `references/tooling-and-testing.md`.
- **PHPStan / static analysis / phpstan.neon / phpstan-baseline.neon**
  - Route → `wp-phpstan`.
- **Performance / caching / query profiling / editor slowness**
  - Route → `wp-performance`.
- **Security / nonces / capabilities / sanitization/escaping / uploads**
  - Route → `wp-plugin-development` and its `references/security.md`; for endpoint authorization, use `wp-rest-api` and its `references/authentication.md`.

## Step 3: guardrails checklist (always)

- Verify detected tooling before suggesting commands (Composer vs npm/yarn/pnpm).
- Prefer existing lint/test scripts if present.
- If version constraints aren’t detectable, ask for target WP core and PHP versions.
