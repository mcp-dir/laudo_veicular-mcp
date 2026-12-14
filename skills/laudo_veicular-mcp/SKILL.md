---
name: laudo_veicular-mcp
description: Skill da REST API do Laudo Veicular na MCP.AI: 1 endpoint em /api/laudo_veicular. Laudo de compra de veículo usado a partir da placa, num relatório só: proprietário atual, histórico de proprietários, gravame, roubo e furto, restrições judiciais, infrações de trânsito e recall, com leilão opcional. Cada item mostra se consultou, se não há registro ou se a fonte falhou, e só as consultas concluídas são cobradas. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Laudo Veicular — REST API skill

Você tem acesso à **Laudo Veicular** REST API na MCP.AI.

> Laudo de compra de veículo usado a partir da placa, num relatório só: proprietário atual, histórico de proprietários, gravame, roubo e furto, restrições judiciais, infrações de trânsito e recall, com leilão opcional. Cada item mostra se consultou, se não há registro ou se a fonte falhou, e só as consultas concluídas são cobradas. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/laudo_veicular
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/laudo_veicular/emitir \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"placa":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/laudo_veicular/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `laudo_veicular_emitir`

Laudo de compra de veículo usado a partir da PLACA, num relatório só: proprietário atual e dados do registro, histórico de proprietários, gravame (financiamento), roubo e furto, restrições judiciais ( _(POST /api/laudo_veicular/emitir)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `placa` | string | Sim | Placa do veículo, formato antigo (ABC1234) ou Mercosul (ABC1D23). Com ou sem hífen. |
| `chassi` | string | Não | Opcional. Chassi do veículo. Sem ele, o laudo usa o chassi do registro atual da placa nas consultas que também o leem. |
| `incluir_leilao` | boolean | Não | Opcional (padrão false). Inclui o histórico de leilão do veículo, que encarece o pacote. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_laudo_veicular` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
