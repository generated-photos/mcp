# Generated Photos MCP server

Search the [Generated Photos](https://generated.photos) gallery from an AI agent: AI-generated faces,
full-body people, and identities (one person in 16 frames). Every image is synthetic, so no real person is
behind it. Use it for avatars, team pages, mockups, demo data and presentations.

The server runs at `https://mcp.generated.photos/mcp/` and speaks MCP Streamable HTTP. Your client connects to
it directly. There is nothing to install.

## Connect

Sign in with your Generated Photos account through OAuth. The client opens a browser on the first call.
No API key goes into the configuration.
If you installed the Generated Photos agent skills plugin, it already registers this server as `generated-photos`; do not add it a second time.

```json
{
  "mcpServers": {
    "generated-photos": {
      "type": "http",
      "url": "https://mcp.generated.photos/mcp/"
    }
  }
}
```

**Claude Code**
```bash
claude mcp add --transport http generated-photos https://mcp.generated.photos/mcp/
```
Then run `/mcp` and sign in. `Needs authentication` before sign-in is normal: the endpoint answered.

**Claude Desktop and claude.ai**: Settings → Connectors → **Add custom connector**, enter the URL, click **Connect**.

**Codex**
```bash
codex mcp add generated-photos --url https://mcp.generated.photos/mcp/
codex mcp login generated-photos
```

**Cursor**
1. Put the server in `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project). A remote server needs only `url`:
   ```json
   {
     "mcpServers": {
       "generated-photos": { "url": "https://mcp.generated.photos/mcp/" }
     }
   }
   ```
2. Open Cursor → Settings → MCP, click **Connect** next to `generated-photos`, and sign in in the browser.

**GitHub Copilot in VS Code (agent mode)**
1. Run **MCP: Add Server** from the Command Palette, choose **HTTP**, and enter the URL. Or add it by hand to
   `.vscode/mcp.json` in the project. This file uses `servers`, not `mcpServers`:
   ```json
   {
     "servers": {
       "generated-photos": { "type": "http", "url": "https://mcp.generated.photos/mcp/" }
     }
   }
   ```
2. Open Copilot Chat, switch to **Agent** mode, and start the server. VS Code starts the OAuth sign-in on the
   first connection. Check the tools in the tools picker.

**GitHub Copilot CLI**
```bash
copilot mcp add --transport http generated-photos https://mcp.generated.photos/mcp/
```
In an interactive session, `/mcp add` opens the same form (Type: HTTP). The server is stored in
`~/.copilot/mcp-config.json`. If the CLI prompts for authentication, follow the steps it shows. If your CLI build
does not offer a sign-in, send an API key as shown below.
```json
{
  "mcpServers": {
    "generated-photos": { "type": "http", "url": "https://mcp.generated.photos/mcp/", "tools": ["*"] }
  }
}
```

**GitHub Copilot cloud agent** (repository → Settings → Copilot → MCP servers → MCP configuration). The cloud
agent does not support remote servers that use OAuth, so it needs an API key. Add the key as an Agents secret
named `COPILOT_MCP_GP_API_KEY`, then:
```json
{
  "mcpServers": {
    "generated-photos": {
      "type": "http",
      "url": "https://mcp.generated.photos/mcp/",
      "tools": ["search_images", "find_similar", "find_similar_by_image", "list_filters", "account_info"],
      "headers": { "Authorization": "Bearer $COPILOT_MCP_GP_API_KEY" }
    }
  }
}
```
The list leaves out `get_image`, which may charge per image. Add it if the agent may buy images.

**Windsurf and other hosts**: paste the JSON above into the host's MCP configuration.
Hosts name the transport `http`, `streamable-http` or (older clients) `SSE`; all mean this endpoint.

### A client without OAuth

Send an API key from your Generated Photos account (the API page) as a header:

```json
{
  "mcpServers": {
    "generated-photos": {
      "type": "http",
      "url": "https://mcp.generated.photos/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `search_images` | Search by `type` (`face`, `human`, `identity`) and filters: gender, age, ethnicity, emotion, eye and hair color, hair length; body type and pose for humans; head pose for faces. |
| `get_image` | One image by id, with the full size (1024 px). |
| `find_similar` | Gallery images that look like one image of the gallery. |
| `find_similar_by_image` | Gallery images that look like a photo, given by its web address. |
| `list_filters` | Every filter with its values and image counts. Free. |
| `account_info` | Your plan, balance, subscription period and the prices that apply to you. Free. |

Take the filter values for `search_images` from `list_filters`. Image links are permanent.

## Cost

Searches (`search_images`, `find_similar`, `find_similar_by_image`) count as requests of your plan or are
charged to your balance. `get_image` returns the full size and is paid. When a charge would be larger than a
request, `get_image` asks you to confirm first and charges nothing until you do. `list_filters` and
`account_info` are free.

Current prices: <https://developers.generated.photos/#pricing>

## For agents

- [`/llms.txt`](https://mcp.generated.photos/llms.txt) describes the server and every tool.
- [`/auth.md`](https://mcp.generated.photos/auth.md) describes how to authenticate.

A request with no credential gets `401` with a `WWW-Authenticate` header: that is where OAuth sign-in starts.

## Links

- API documentation: <https://developers.generated.photos/docs>
- Generated Photos: <https://generated.photos>

## Data, terms and support

The server runs at `mcp.generated.photos`. The Generated Photos terms and privacy policy apply.

- [Terms and conditions](https://generated.photos/terms-and-conditions)
- [Privacy policy](https://generated.photos/privacy-policy)
- Need help? [Contact us](https://generated.photos/contact-us).

## Credits

© Generated Media, Inc. Terms, privacy and support links are on [generated.photos](https://generated.photos).

## License

Apache-2.0 — see [LICENSE](LICENSE).

The license covers only the files in this repository. The server at `mcp.generated.photos`, the API, the
service and the images remain under the
[Generated Photos terms](https://generated.photos/terms-and-conditions). This license does not license any image.
