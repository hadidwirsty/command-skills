---
name: knowledge-searching
description: Retrieves implementation knowledge, code examples, and documentation references. Use to inform technical decision-making when the user requires specific library usage, framework patterns, or syntax details. Trigger on requests to 'search docs', 'find code examples', or 'check implementation details'.
---

# Knowledge Searching

## Overview

Retrieves implementation knowledge to inform decision-making across the software development lifecycle within the Antigravity Workspace.

**Use this skill when you need:**
- Implementation details for specific libraries/frameworks
- Code examples for patterns or features
- Documentation references for library/framework usage

**Announce at start:** "I'm using the knowledge-research skill to gather implementation details."

## Search Methodology

### 1. Workspace Context Searching
Before searching the web, ALWAYS understand the local context of the project.
- **Identify Dependencies:** Read dependency files like `package.json`, `go.mod`, `requirements.txt`, or `pom.xml` to understand what libraries and versions are currently being used.
- **Read Local Documentation:** Check for and read local documentation files such as `README.md`, `ARCHITECTURE.md`, or any files within the `docs/` directory to understand the existing project guidelines and setup.

### 2. External Research
When local context is insufficient or specific external knowledge is required, use the built-in **Antigravity Web Search**.
- Search for official documentation, implementation patterns, and code examples.
- Use Web Search to resolve specific technical blockers or find best practices for the libraries identified in the workspace context.

## Query Guidelines

### ✅ Good Queries (2-5 keywords)
- `"authentication JWT"`
- `"vector functions"`
- `"React hooks"`
- `"Go context timeout"`
- `"SQL row level security"`

### ❌ Bad Queries (too long/verbose)
- ~~`"How do I implement JWT authentication in Go?"`~~
- ~~`"What are the best practices for vector similarity search?"`~~
- ~~`"Show me examples of React hooks for state management"`~~

**Rule:** Keep queries SHORT and keyword-focused for optimal search results.

## Verification

**MANDATORY:** All code examples, patterns, and implementations found via External Research MUST be verified before use.
- **Architectural Alignment:** Ensure the external code aligns with the existing project architecture.
- **Security & Standards:** Verify that the code does not violate any security guidelines, coding standards, or architectural rules defined in `@{.gemini/skills/technical-constitution/SKILL.md}`.
- Do not blindly copy-paste code; adapt it to fit the established patterns and constitution of the current workspace.