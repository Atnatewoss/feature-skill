# feature-skill

**Add a new feature by referring to how world-class developers do it.** 

This repository is an **Agent Skill / MCP Server** that stops your AI from writing generic "slop". It acts as a dispatcher, dynamically loading the precise coding patterns, architectures, and workflows of top-tier engineers (e.g., Karpathy for ML, Rauchg for Next.js, Antirez for C) based on the task at hand.

## Structure

Following the Agent Skills standard, the root directory contains the primary `SKILL.md` entrypoint.

- `SKILL.md`: The master dispatcher. Agents read this first. It contains the YAML frontmatter, the routing logic, and the core instructions for the skill.
- `profiles/`: A collection of developer profiles (sub-skills). The dispatcher loads these on demand to preserve context window size.
- `workflows/`: Standardized execution chains (e.g., `new-feature.md`, `code-review.md`) that guide the agent through a repeatable task loop.
- `registry-skills/`: A modular toolkit of specific sub-routines (e.g., `implementation-plan`, `code-fix`, `commit-push-pr`) that support the main workflow.

## How it works (Progressive Disclosure)

To preserve the context window, agents do not read all 20 developer profiles at once. 
1. The agent reads `SKILL.md` and consults the **Routing Table**.
2. Based on the task domain (e.g., "build a React app" or "write a CUDA kernel"), the agent loads only the relevant profile(s) from `profiles/`.
3. The agent then executes the workflow defined in `workflows/new-feature.md`, applying the guardrails and instincts of the loaded profiles.

## Quickstart (MCP Server)

This skill runs as a **Model Context Protocol (MCP)** server, making it a native tool in agents like Claude Desktop and Cursor. You do **not** need to clone this repository to use it.

1. **Add to your Agent Config (`mcp.json` / Claude Desktop config):**
   Point your agent to the published `npx` package:
   ```json
   "mcpServers": {
     "feature-skill": {
       "command": "npx",
       "args": ["-y", "feature-skill"]
     }
   }
   ```

2. **Use it:**
   Just tell your agent: *"I need to add a new auth feature. Use your feature-skill tools to route to the right developer profile and execute the workflow."*

## Contributing

When adding a new profile to `profiles/`:
1. Use the standard YAML frontmatter (`name`, `description`).
2. Include sections for: *What they tend to build*, *Coding patterns to mirror*, *Product and UI taste*, *Tech stack clues*, *When to inspect repos first*, and a *Repo Map*.
3. Update the Routing Table in `SKILL.md` to include the new profile.
