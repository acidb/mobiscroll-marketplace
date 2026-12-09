# Changelog

All notable changes to the Mobiscroll plugin marketplace will be documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - Unreleased

### Changed

- `mobiscroll-ui` skill, Step 0: `npm install` without the CLI fails with 404 (public registry) or 403 (npm.mobiscroll.com). A new step 5: the CLI's **Next steps** block (tell the user what it did, do what it lists under "Left") and its AI setup (the Mobiscroll MCP server in the project's editor configs and a note in `AGENTS.md`, left out with `--skip-ai-setup`). A project with Mobiscroll UI from a download still runs the config: it installs nothing from npm. Release together with the Mobiscroll CLI release that adds the AI setup, the stylesheet for React and Vue, the Next steps block and the download check, and with MCP server 2.3.0.
- `mobiscroll-ui` skill, Step 0: the agent runs the CLI by npx, `npx -y @mobiscroll/cli@latest config <framework> --yes --no-wait`, instead of installing it globally first: no global install, which agents often can't or shouldn't do, always the newest CLI, and `-y` so npx doesn't stop at its "Ok to proceed?" question. Release together with the Mobiscroll CLI release that prints its commands in the npx form when run by npx.
- `mobiscroll-ui` skill, Step 0: the CLI's trial lines include "your free trial starts in the browser tab the approval opened" (approving the sign-in as yourself starts the trial when the account has none): the agent shows it to the user with its link, like the others. Release together with the Mobiscroll CLI release that prints it.
- `mobiscroll-ui` skill, Step 1: a new item 6, check the stylesheet in every project, with `resolveEnvironment`'s `setup.stylesheet` (MCP server 2.3.0): the CLI adds it for Angular, React and Vue where it can, and only prints the line for JavaScript and jQuery.

## [1.1.2] - 2026-11-20

### Changed

- `mobiscroll-ui` skill, Step 0: Mobiscroll CLI 2.0.0 signs in through the browser, so the agent runs `mobiscroll config <framework> --yes --no-wait`, shows the printed sign-in link and code to the user, and runs the same command again after the user approves. It never approves the sign-in itself, never asks for a password, never runs `npm login` or writes the token into `.npmrc`. Without a license, or when the license doesn't cover the framework, the CLI installs the trial; the agent passes on the CLI's trial warnings (not started, ended) with their links. Step 0 now checks only Mobiscroll UI packages (`@mobiscroll/connect-sdk` and `@mobiscroll/cli` don't count) and says the Connect SDK installs normally. It tells the user once that a committed `.npmrc` lets everyone install but shares the token, and links the other setups. CI/CD uses a token stored in a CI secret. Release together with CLI 2.0.0.
- `mobiscroll-connect` skill: the Connect SDKs install from their public registries, without the Mobiscroll CLI or a Mobiscroll npm token.

## [1.1.1] - 2026-09-17

### Added

- Experimental Codex support alongside Claude Code: a `.codex-plugin/plugin.json` manifest referencing the existing skills and MCP config, plus a native `.agents/plugins/marketplace.json` registration as a fallback. Additive only — no existing Claude Code files were touched.
- Apache License 2.0 added to the project.

### Changed

- `mobiscroll-ui` skill's component-schema lookup now uses a two-step index-then-detail flow (an index call to `getComponentSchema`, followed by a `names: [...]` detail call), matching a token-efficient change in the MCP server. Updated across all framework skills.
- The environment-detection step now sends the nearest `package.json` as `packageJsonContent` (the remote MCP server can't read local files), retries on a `PACKAGE_JSON_REQUIRED` response, and only falls back to `framework` + `noPackageJsonReason` after confirming no `package.json` exists.
- Root and plugin READMEs now document separate installation steps for Claude Code (`/plugin ...`) and Codex (`/plugins ...`), correcting a previous claim that the same commands work for both.

### Fixed

- Invalid `policy.authentication` value (`ON_FIRST_USE`) in the Codex `marketplace.json`, which Codex's loader rejects; switched to `ON_USE` to preserve the original intent of deferring auth until the plugin is actually invoked.

### Removed

- Redundant `version` field from the plugin entry in `.claude-plugin/marketplace.json`. The plugin's own `plugin.json` is now the single source of truth for its version.

## [1.1.0] - 2026-07-09

### Added

- New `mobiscroll-connect` skill covering server-side OAuth calendar sync (Google, Microsoft 365/Outlook.com, Apple Calendar, CalDAV) via the REST API and the Node, Python, PHP, .NET, Java, Go, and Ruby SDKs — including OAuth flow, scopes, multi-account linking, availability/double-booking, and webhooks.
- Installation check step in the `mobiscroll-ui` skill: detect a missing Mobiscroll install and use the CLI (`mobiscroll config <framework>`) instead of falling back to manual `.npmrc` configuration.

### Changed

- Hardened MCP guidance across all framework skills (React, Angular, Vue, JavaScript, jQuery): MCP tools are now referenced by base name with explicit "MCP server tool" framing, so the skills read correctly across clients (plugin install, standalone MCP, Copilot, Cursor).
- Added a graceful-degradation clause to the UI skills: when MCP tools are unavailable, fall back to the llms-*.txt docs, then to general knowledge with disclosure, rather than silently guessing.
- Added genuinely JavaScript-specific anti-pattern guidance (`setOptions` vs re-init, `destroy()` on teardown, init-after-DOM).
- Clarified the theming skill's MCP coverage: theming options are modeled in `getComponentSchema` and theme demos in `searchExamples`; CSS custom-property and Sass variable names are not modeled and must be verified against the docs rather than invented.
- Plugin description and marketplace keywords updated to mention Mobiscroll Connect.

## [1.0.0] - 2026-05-21

### Added

- Initial release of the Mobiscroll plugin marketplace for Claude Code.
- `mobiscroll-ui` orchestrator skill plus framework-specific skills for React, Angular, Vue, JavaScript, and jQuery, covering Eventcalendar, Datepicker, Select, Popup, Forms, and Notifications.
- MCP server integration for live API schema lookup, code validation, and example search against the Mobiscroll docs.
