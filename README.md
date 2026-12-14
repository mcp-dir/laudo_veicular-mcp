# Laudo Veicular

### Laudo Veicular para Claude, ChatGPT e agentes de IA

Laudo de compra de veículo usado a partir da placa, num relatório só: proprietário atual, histórico de proprietários, gravame, roubo e furto, restrições judiciais, infrações de trânsito e recall, com leilão opcional. Cada item mostra se consultou, se não há registro ou se a fonte falhou, e só as consultas concluídas são cobradas. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

- 📊 **1 ferramenta**
- ✏️ **Leitura e escrita**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Laudo Veicular` e **URL** `https://api.mcp.ai/p_laudo_veicular`.

### Cursor

[➕ Instalar Laudo Veicular no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=laudo_veicular&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9sYXVkb192ZWljdWxhciJ9)

### VS Code (Copilot Chat)

[➕ Instalar Laudo Veicular no VS Code](vscode:mcp/install?name=laudo_veicular&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_laudo_veicular%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_laudo_veicular
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Faça um laudo do veículo de placa ABC1D23
Laudo completo com leilão da placa ABC1D23 antes de eu comprar
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `laudo_veicular_emitir` | Laudo de compra de veículo usado a partir da PLACA, num relatório só: proprietário atual e dados do registro, histórico de proprietários, gravame (financiamento), roubo e furto, restrições judiciais (Renajud), infraçõ… |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Pré-pago (carteira de créditos), paga por uso. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_laudo_veicular`.


---

## Suporte

- 📧 [laudo_veicular@mcp.ai](mailto:laudo_veicular@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/laudo_veicular-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_laudo_veicular` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
