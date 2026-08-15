# MPT (Ministério Público do Trabalho)

### MPT (Ministério Público do Trabalho) for Claude, ChatGPT and AI agents

Looks up records of a person or company at the Labor Public Prosecutor's Office (MPT) from the CPF or CNPJ and region. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `MPT (Ministério Público do Trabalho)`, URL `https://api.mcp.ai/p_mpt`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=mpt&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9tcHQifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=mpt&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_mpt%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_mpt
```

---

## 1 tool

| Tool | Description |
|---|---|
| `mpt_consultar` | Consulta registros de uma pessoa ou empresa no Ministério Público do Trabalho (MPT) a partir do CPF ou CNPJ e região. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_mpt` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
