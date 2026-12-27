# Resolve MCP development commands

This nested dependency is validated through Repository Agent Workstation. It has no independent Studio AI registration. Outputs are examples. Use a configured Node environment inside this checkout.

| Example input | Purpose | Illustrative result |
|---|---|---|
| `npm run typecheck` | Check TypeScript | Exit 0 on success |
| `npm test` | Run the Node suite | Tests, pass, fail and skip counts |
| `npm run build` | Type-check and bundle | server/index.js |
| `npm run prebundle` | Ensure output folder exists | dist directory |
| `npm run bundle` | Validate, pack and inspect the local bundle | dist/davinci-resolve-lua-mcp.mcpb |
