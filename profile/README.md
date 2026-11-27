# SfwBot

Image moderation for Discord servers and a standalone nudity-detection API.

## Products

- **[SfwBot](https://sfw.bot)**: Discord moderation bot for image, GIF and video nudity detection, AutoMod rules, invite and link filters, and raid protection.
- **[SFW API](https://sfwapi.dev)**: HTTP API behind the same model. Scores images, GIFs and videos across four content levels (`0` Everyday, `1` Revealing, `2` Implied nudity, `3` Explicit) with `art` and `sex_object` flags and an optional blocking policy. Media is processed in memory and never stored.

## Packages and repositories

| Component | Repository | Package | Install |
|---|---|---|---|
| TypeScript / JavaScript SDK | [sfwbot/sfwapi-js](https://github.com/sfwbot/sfwapi-js) | [npm `@sfwapi/sdk`](https://www.npmjs.com/package/@sfwapi/sdk) | `npm install @sfwapi/sdk` |
| Python SDK | [sfwbot/sfwapi-python](https://github.com/sfwbot/sfwapi-python) | [PyPI `sfwapi`](https://pypi.org/project/sfwapi/) | `pip install sfwapi` |
| .NET / C# SDK | [sfwbot/sfwapi-dotnet](https://github.com/sfwbot/sfwapi-dotnet) | [NuGet `SfwApi`](https://www.nuget.org/packages/SfwApi) | `dotnet add package SfwApi` |
| MCP server | [sfwbot/sfwapi-mcp](https://github.com/sfwbot/sfwapi-mcp) | [npm `@sfwapi/mcp`](https://www.npmjs.com/package/@sfwapi/mcp) | `npx -y @sfwapi/mcp` |
| Claude Code plugin, Cursor rule & Codex `AGENTS.md` | [sfwbot/sfwapi-agent-tools](https://github.com/sfwbot/sfwapi-agent-tools) | Claude Code plugin | `claude plugin marketplace add sfwbot/sfwapi-agent-tools` |

## Links

- SfwBot documentation: [sfw.bot/docs](https://sfw.bot/docs)
- SFW API documentation: [sfwapi.dev/docs](https://sfwapi.dev/docs)
- Interactive playground: [api.sfwapi.dev/playground](https://api.sfwapi.dev/playground)
- OpenAPI 3.1 reference: [api.sfwapi.dev/reference](https://api.sfwapi.dev/reference)
- Support: [support@sfwapi.dev](mailto:support@sfwapi.dev) · [info@sfw.bot](mailto:info@sfw.bot)
