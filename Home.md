# DesignForge AI Wiki

**An AI-native visual design, advanced prototyping, and design-to-code platform.**

DesignForge AI is a professional design platform intended to bring visual interface design, intelligent AI-assisted editing, realistic interactive prototyping, and production-oriented React code generation into one integrated workflow.

## Overview

DesignForge AI is designed for product designers, UX/UI designers, design-system teams, design engineers, and frontend developers.

The platform brings together:

- **Design Engine:** A professional canvas with frames, layers, vectors, typography, components, design tokens, and responsive layouts.
- **AI Engine:** Context-aware design generation and editing through validated, reviewable document operations.
- **Prototyping Engine:** Interactive flows, navigation, variables, conditional logic, overlays, scrolling, and animations.
- **React Compiler:** Converts supported designs into maintainable React and TypeScript projects.
- **Project Management:** Native `.dforge` project files, local saving, recovery, asset management, and export.
- **Extensibility:** A modular architecture designed to support integrations, automation, and optional ecosystem services.

## Core Architecture

The canonical design document is the single source of truth for the application.

The canvas renders the document, the properties inspector edits it, the AI Engine proposes validated changes, the Prototyping Engine interprets interaction definitions, and the React Compiler generates application code from supported design semantics.

All document changes should pass through a shared command and transaction system to support validation, undo/redo, and consistent updates across the application.

## Documentation

Use the following pages to explore the platform:

1. **Product Vision and Principles** — Product goals, users, and engineering principles.
2. **System Architecture** — Core engines, module boundaries, and data flows.
3. **Design Engine and Interaction Model** — Canvas, layers, properties, layout, selection, and micro-interactions.
4. **AI Engine** — Context retrieval, structured design plans, validation, and AI-assisted editing.
5. **Prototyping Engine** — Interactive flows, runtime state, transitions, and preview.
6. **React Compiler and Export** — Code generation, assets, validation, and export diagnostics.
7. **Project Files, Persistence, and Assets** — Native `.dforge` projects, autosave, recovery, and asset management.
8. **Device Frames and Responsive Design** — Standard device presets, custom frames, and responsive behavior.
9. **Quality, Testing, and Roadmap** — Implementation phases, acceptance criteria, and testing strategy.
10. **Engineering Guardrails** — Protected integrations, compatibility rules, and implementation workflow.

## Engineering Principles

- Preserve and extend the existing application instead of replacing working functionality.
- Use one canonical document model across the design, AI, prototype, and compiler systems.
- Make every visible control functional or clearly unavailable.
- Validate document mutations and support undo/redo.
- Keep core editing workflows local-first wherever practical.
- Preview meaningful AI-generated changes before applying them.
- Report unsupported export and prototype features explicitly.
- Measure performance and verify functionality through automated tests.
- Preserve existing MCP and AI integration contracts unless changes are explicitly approved.
- Use DesignForge's own brand identity and avoid copying proprietary assets or source code from other products.

## Implementation Status

This wiki describes the intended product architecture and implementation requirements. Individual capabilities must be marked as implemented only after their behavior has been verified through appropriate tests.

**Project principle:** One editable design document. One consistent interaction model. AI-assisted workflows. Realistic prototypes. Maintainable exported code.
