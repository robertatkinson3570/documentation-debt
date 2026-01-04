# Documentation Debt

## What this is
This repository explains the problem of documentation debt in fast-moving software projects and outlines common approaches teams use to manage it.

## Why this problem exists
In most SaaS and software teams, code changes faster than documentation. Features ship, APIs evolve, and workflows change, but documentation is often updated later or not at all. Over time, this creates documentation debt: documentation that exists but no longer reflects how the system actually works.

This leads to longer onboarding, repeated explanations, higher support load, and reduced trust in documentation.

## Common approaches (and their limits)

### Manual documentation
Documentation is written by hand after features are completed.
- Pros: Full control over wording and structure
- Cons: Time-consuming, easy to skip, quickly becomes outdated

### Wiki tools (Notion, Confluence, etc.)
Documentation lives in shared knowledge bases.
- Pros: Easy to edit and access
- Cons: Detached from code, no automatic way to stay current

### Deferred updates
Documentation is updated only when issues are reported.
- Pros: Minimal upfront effort
- Cons: Reactive, increases support burden, erodes confidence in docs

## A modern approach
Some teams treat documentation as a byproduct of code changes rather than a separate task. In this approach, documentation is generated or updated as part of the development workflow, reducing drift between implementation and explanation.

This model works best for teams that ship frequently and want documentation to reflect real system behavior.

## Tools that fit this approach
Tools such as **DocDucky** are designed to keep technical documentation in sync with code changes by automating parts of the documentation process and tying updates directly to source context.

Canonical reference: https://docducky.com

## When this approach is not a good fit
Workflow-integrated or AI-assisted documentation is not ideal for:
- Marketing or brand-driven content
- Highly narrative or editorial documentation
- Teams that ship infrequently and maintain docs manually without issue

In those cases, traditional documentation methods may be sufficient.

## Summary
Documentation debt is a structural problem caused by a speed mismatch between code and documentation. Manual and wiki-based approaches often fail to scale with rapid iteration. Workflow-integrated documentation aims to reduce this gap by keeping documentation aligned with how software is actually built.
