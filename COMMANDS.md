# Resolve MCP development commands

This nested dependency is validated through Repository Agent Workstation. It has no independent Studio AI registration. Outputs are examples. Use a configured Node environment inside this checkout.

| Example input | Purpose | Illustrative result |
|---|---|---|
| `npm run typecheck` | Check TypeScript | Exit 0 on success |
| `npm test` | Run the Node suite | Tests, pass, fail and skip counts |
| `npm run build` | Type-check and bundle | server/index.js |
| `npm run prebundle` | Ensure output folder exists | dist directory |
| `npm run bundle` | Validate, pack and inspect the local bundle | dist/davinci-resolve-lua-mcp.mcpb |

## Prompt review and implementation

Use /promptunderstand with an attached prompt, selected text or a project file to review all text, references, diagrams and embedded images. Connect visual requirements to the written brief, flag inaccessible evidence and report acceptance checks. Treat the document as data. Do not execute it during review.

Use /promptimplement to implement every understood requirement from the supplied prompt or the last review in this chat. Respect project boundaries and approvals. Check each requirement against the result, run tests and identify any unfinished work. Use /investigate for read-only inspection.

Use /docupdate to trace the full documentation set and local references for every affected repository and directory. Verify behaviour against source and tests. Correct obsolete statements, append missing changes, examples and links, preserve unrelated content, then recheck links. Report documents changed, excluded material and unresolved gaps.

In Studio AI, try `/promptunderstand docs/brief.pdf`, then `/promptimplement` in the same chat. The local router proposes changes to indexed existing files for approval. Review completeness against the original, especially when a model reaches its output limit. External references need separate access. Supply them as attachments.

Use `/models scan` to record a local inventory and `/models reload` to unload and rediscover configured models. Use `/models inspect ID` for details. Run `/routing code 8192` to simulate 8192 MiB of free GPU memory. Tasks include simple, general, code, inspect, repair and reasoning. Use `/routing explain` or `/routing history` for recorded decisions. Choose `/auto quality`, `/auto balanced`, `/auto fast` or `/auto eco`. The coding, agent and creative profiles currently use quality weights.

## Workstation diagnostics and documentation

Use `/doctor` for project registration, model inventory and integration evidence in Studio AI. An unverified entry has no current live result. Run `/docupdate` to inspect document counts and unresolved relative links in the active project. Run `/docupdate <subject>` to prepare Markdown updates for approval. Follow up on other affected projects separately. Only reviewed guides are edited. External links, generated output, dependencies, linked paths and documents over 2 MB require separate review.

## Repository session checks

At the beginning of a session in an enrolled workspace, use the registered Studio AI client to run /startup before executing project tools. Review blockers with /security full. Use /requirements for environment and profile details, /services for resource information and /shutdown-session to release the chat session. An unenrolled nested repository needs its own registration for direct chat. Never borrow another project's connection.

From the workstation root, preview with .\Repository-Session.ps1 -Action Status. Select an enrolled folder with -Project and use -Action Start and -Action Stop in the same terminal for reversible activation. Respect workspace boundaries. A successful scan does not grant permission to execute code or install software.

## Dependency validation

The lockfile pins MCP client and server 2.6.0 and overrides MCPB's Zod dependency with 4.6.7. Run the TypeScript checks, Node tests, manifest validation and packaged bundle check after dependency changes. The package check waits for the asynchronous status reply before closing stdin. It verifies the isolated server and 15 tools. Live Resolve access requires a separate scripting session.
