# Copy-ready agent prompts

Use with any coding assistant that can read a repository or browse its public files. Replace the bracketed task details with your own. The onboarding prompt already contains the library URL.

## General onboarding

> Read https://github.com/hootiendablowfihh/caligula-intelligence-library using your available read-only tools. Use README.md, AGENTS.md and registry.json as a curated reference library for my software assignments. Understand the searchable categories and resource IDs. For each future task, retrieve only relevant entries, compare them with the existing stack, and consult current upstream docs. Cite links and explain why you chose each resource. Do not install, run, modify, deploy, or incur costs without my separate approval. Confirm what you can actually access; if unable to read the repository, ask for the necessary files.

## Find relevant repositories

> My task: [describe the feature or problem]. Search the library by name, aliases, tags and purpose. Return up to five relevant resources with source URLs, use case, integration difficulty, licensing and platform compatibility. Prefer existing dependencies and free options. Verify the official source, exact version and current terms before proposing use. Do not implement yet.

## Build with a selected resource

> We approved [resource and version] for [task]. Read its official documentation and relevant source files. Inspect the existing project, preserve its architecture and functionality, and identify the smallest compatible implementation. Ask before adding unapproved dependencies, using remote services or incurring costs. Implement only the authorized scope and report actual validation, limitations and rollback steps.

## Review a feature

> Audit [feature] against relevant resources in the library. Compare existing code with applicable best practices and current upstream guidance. Prioritize correctness, accessibility, licensing, maintainability, security and target-device performance. Return actionable findings and distinguish measured evidence from recommendations. Read-only unless I authorize edits.

## Design research and device compatibility

> My interface problem: [describe the flow, audience and target devices]. Look up relevant design-reference and UI resources. Prefer free, permitted references, distinguish hosted content from open-source code, and use the references to derive original design principles rather than copying a proprietary page. Propose a touch-first approach; evaluate Safari support, reduced motion, keyboard access, safe areas, and performance before recommending a dependency. Do not bypass paywalls, scrape galleries, connect an MCP service, or install skills without approval. Tell me which checks require a real device.
