# Laudo Veicular

### Laudo Veicular for Claude, ChatGPT and AI agents

Used vehicle purchase report from the plate, in a single report: current owner, ownership history, lien, theft, court restrictions, traffic violations, and recalls, with optional auction history. Each item shows whether it was checked, has no record, or the source failed, and only completed lookups are charged. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- ✏️ **Read and write**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Laudo Veicular` and **URL** `https://api.mcp.ai/p_laudo_veicular`.

### Cursor

[➕ Install Laudo Veicular in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=laudo_veicular&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9sYXVkb192ZWljdWxhciJ9)

### VS Code (Copilot Chat)

[➕ Install Laudo Veicular in VS Code](vscode:mcp/install?name=laudo_veicular&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_laudo_veicular%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_laudo_veicular
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Run a vehicle report for plate ABC1D23
Full report with auction history for plate ABC1D23 before I buy
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `laudo_veicular_emitir` | Laudo de compra de veículo usado a partir da PLACA, num relatório só: proprietário atual e dados do registro, histórico de proprietários, gravame (financiamento), roubo e furto, restrições judiciais (Renajud), infraçõ… |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_laudo_veicular`.


---

## Support

- 📧 [laudo_veicular@mcp.ai](mailto:laudo_veicular@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/laudo_veicular-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_laudo_veicular` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
