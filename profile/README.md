# Perfloop

Perfloop finds performance problems and concurrency or correctness bugs in Go, Rust, C, C++ and other supported repos. On Pro and Enterprise workspaces, once enabled, it also finds and fixes security flaws.

Perfloop proves each performance change with paired measurements and each bug or security fix with a check that fails before the change and passes after it, verified independently before a pull request can open.

Perfloop connects to Claude Code, Codex, Cursor, and VS Code over MCP at `https://app.perfloop.ai/mcp` (login required).

## Links

- [Website](https://perfloop.ai/)
- [Public OSS workspace](https://perfloop.ai/t/oss/frontier)
- [Merged open-source record](https://perfloop.ai/record)
- [MCP plugins for Claude Code, Codex, Cursor, and VS Code](https://github.com/perfloop/plugins)
- [MCP docs](https://perfloop.ai/docs/work/mcp)

## Guides

- [Go bugs](https://perfloop.ai/go-bugs)
- [Concurrency bugs in Go and Rust](https://perfloop.ai/find-concurrency-bugs-go-rust)
- [Catch slow code in CI](https://perfloop.ai/catch-slow-code-in-ci)
- [C and C++ performance and bugs](https://perfloop.ai/c-cpp-performance-and-bugs)
- [Verified fixes](https://perfloop.ai/proven-fixes)
- [Find and fix security flaws](https://perfloop.ai/find-and-fix-security-flaws)
