# MCP de Vigía Legal

Revise proveedores en México desde su agente (Claude, Cursor, Codex, VS Code): estado de un RFC en la **lista 69-B** y los **listados del art. 69** del SAT, y en el **padrón REPSE** de la STPS.

- **Servidor:** `https://www.vigialegal.mx/mcp` (HTTP, sin sesión)
- **Llave:** gratuita, con 100 créditos, en **https://www.vigialegal.mx/mcp**. Llega por correo.
- **Costo:** 1 crédito por RFC consultado. Fechas y guías, sin costo.

> Use `www.vigialegal.mx`: el dominio sin `www` redirige y su cliente puede perder el encabezado de la llave.

## Tools

| Tool | Qué hace | Costo |
|---|---|---|
| `consultar_rfc` | Estado público de un RFC: SAT 69-B, art. 69 y padrón REPSE | 1 crédito |
| `consultar_rfcs` | Lo mismo para hasta 10 RFC en una llamada | 1 crédito por RFC |
| `fechas_icsoe_sisub` | Próxima ventana de ICSOE (IMSS) y SISUB (INFONAVIT) | Sin costo |
| `buscar_recursos` | Búsqueda en las guías de Vigía Legal | Sin costo |
| `leer_recurso` | Texto completo de una guía | Sin costo |

## Conectar

**Claude Code**, como plugin (trae el MCP y la skill `revisar-proveedores`; al instalarlo, Claude Code le pide la llave):

```bash
claude plugin marketplace add Francis-builds/vigialegal-mcp
claude plugin install vigialegal@vigialegal
```

O solo el MCP:

```bash
claude mcp add --transport http vigia https://www.vigialegal.mx/mcp --header "Authorization: Bearer SU_LLAVE"
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "vigia": { "url": "https://www.vigialegal.mx/mcp", "headers": { "Authorization": "Bearer SU_LLAVE" } } } }
```

**Codex** (`~/.codex/config.toml`, con la llave en `VIGIA_MCP_LLAVE`):

```toml
[mcp_servers.vigia]
url = "https://www.vigialegal.mx/mcp"
bearer_token_env_var = "VIGIA_MCP_LLAVE"
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "vigia": { "type": "http", "url": "https://www.vigialegal.mx/mcp", "headers": { "Authorization": "Bearer SU_LLAVE" } } } }
```

## Qué contiene este repositorio

No contiene el código del servidor: el servidor es remoto. Aquí están:

- `server.json`: la ficha para el [registro oficial de MCP](https://registry.modelcontextprotocol.io) (`mx.vigialegal/mcp`).
- El plugin de Claude Code (`.claude-plugin/`, `.mcp.json`).
- La skill `skills/revisar-proveedores`, que le indica al agente cómo usar las tools y cómo presentar el resultado.

## Aviso

Las consultas muestran el estado según fuentes públicas a la fecha de cada versión. No son una opinión fiscal ni un dictamen.

Para revisar su padrón completo de proveedores, con expediente y evidencia: https://www.vigialegal.mx

---

**English.** Vendor checks for Mexico from your agent: SAT 69-B and art. 69 lists and the STPS REPSE registry, by RFC. Remote MCP server at `https://www.vigialegal.mx/mcp`, Bearer key (free, 100 credits) at https://www.vigialegal.mx/mcp. Responses are in Spanish.
