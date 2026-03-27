# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Mintlify documentation site. All content is written in MDX format and configured via `docs.json`.

## Commands

- **Preview locally**: `mint dev` (serves at http://localhost:3000)
- **Check broken links**: `mint broken-links`
- **Update CLI**: `mint update`
- **Install CLI**: `npm i -g mint`

## Architecture

- `docs.json` — Central configuration: navigation structure, theme, logos, navbar, footer. Check this before making structural changes.
- `snippets/` — Reusable MDX snippets shared across pages.
- `api-reference/` — API endpoint documentation with OpenAPI examples.
- `essentials/` — Core docs on markdown, code blocks, images, settings, and navigation.
- `ai-tools/` — Guides for AI tool integration (Cursor, Claude Code, Windsurf).
- `index.mdx` — Landing page. `quickstart.mdx` and `development.mdx` — Getting started guides.

Navigation is defined in `docs.json` under `navigation.tabs` → `groups` → `pages`. Pages must exist before being added to navigation.

## Content Guidelines

- Use MDX format with frontmatter (`title`, `description`) on every page.
- Use `sidebarTitle` in frontmatter when nav title should differ from page title.
- Use active voice, second person ("you"), sentence case for headings.
- Bold UI elements: Click **Settings**.
- Use code formatting for file names, commands, paths, and code references.
- Use Mintlify built-in components instead of raw HTML (see https://www.mintlify.com/docs/components).
- Include language identifiers and realistic values in code blocks.
- Don't remove pages without checking for inbound links.

## Note

The `AGENTS.md` in this repo is a default template — it should be customized for the specific project.
