# Publishing a new version

`server.json` is the manifest for the official
[MCP Registry](https://registry.modelcontextprotocol.io). The server itself runs at
`https://skanfirmy.pl/mcp`, so publishing only updates how it is listed.

1. Raise `version` in `server.json` when the tools really change, and keep it equal to
   the version the live server reports in `serverInfo`.
2. Publish from the repository root:

   ```bash
   mcp-publisher login github
   mcp-publisher publish
   ```

3. Check the result:

   ```bash
   curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=io.github.bartosz-kuc/skanfirmy" | jq .
   ```

The registry limits `description` to 100 characters.
