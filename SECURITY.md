# Security

## Reporting a vulnerability

For this workstation copy, contact Divinity ([@Anidimma](https://github.com/Anidimma)). Report security concerns privately and omit credentials and project data. For issues also affecting upstream, use its [private reporting channel](https://github.com/saadk408/davinci-resolve-lua-mcp/security).

Upstream downloads do not include local changes. Rebuild and reinstall this copy after applying fixes.

## What counts

The README's Security section describes the design and its known limits. Reports that matter most:

- A way for a process other than the MCP server to get Lua executed inside Resolve, beyond the documented fact that anyone who can write to the state directory already can.
- A tool input that reaches a Lua chunk without passing through the escaping helper (a Lua injection).
- The server writing anywhere other than its state directory and Resolve's user Utility scripts folder, or opening a network listener of any kind.
- A way to make the bridge write Fusion preferences while idle, or to corrupt `Fusion.prefs`.

Out of scope: `run_lua` doing what Claude was asked to do, and the last response being readable in `Fusion.prefs` by other local accounts. Both are documented behaviour.
