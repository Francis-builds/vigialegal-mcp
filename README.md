# MCP de Vigía Legal

Revise proveedores en México desde su agente (Claude, Cursor, Codex, VS Code): estado de un RFC en la **lista 69-B** y los **listados del art. 69** del SAT, y en el **padrón REPSE** de la STPS. También consulta el estado de un **CFDI** en el servicio público de verificación del SAT.

- **Servidor:** `https://www.vigialegal.mx/mcp` (HTTP, sin sesión)
- **Llave:** gratuita, con 100 créditos, en **https://www.vigialegal.mx/mcp**. Llega por correo.
- **Costo:** 1 crédito por RFC consultado y 1 por CFDI consultado. Fechas y guías, sin costo.

> Use `www.vigialegal.mx`: el dominio sin `www` redirige y su cliente puede perder el encabezado de la llave.

## Tools

| Tool | Qué hace | Costo |
|---|---|---|
| `consultar_rfc` | Estado público de un RFC: SAT 69-B, art. 69 y padrón REPSE | 1 crédito |
| `consultar_rfcs` | Lo mismo para hasta 10 RFC en una llamada | 1 crédito por RFC |
| `validar_cfdi` | Estado de un CFDI (vigente, cancelado o no encontrado) en el SAT. Envíe el XML completo, o `uuid`, `rfcEmisor`, `rfcReceptor` y `total` | 1 crédito por CFDI consultado |
| `validar_cfdis` | Lo mismo para hasta 10 CFDI en una llamada | 1 crédito por CFDI consultado |
| `fechas_icsoe_sisub` | Próxima ventana de ICSOE (IMSS) y SISUB (INFONAVIT) | Sin costo |
| `buscar_recursos` | Búsqueda en las guías de Vigía Legal | Sin costo |
| `leer_recurso` | Texto completo de una guía | Sin costo |

Si el SAT no responde, o el XML o los datos no se pueden leer, el CFDI no se consulta ni se cobra. No guardamos el XML, el UUID ni los RFC. Con XML, la respuesta también trae reglas CFDI 4.0 de estructura, catálogos e impuestos.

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

Las consultas de RFC muestran el estado según fuentes públicas a la fecha de cada versión. No son una opinión fiscal ni un dictamen.

Las de CFDI: consulta el servicio público de verificación del SAT; no reemplaza al PAC ni dictamina deducibilidad.

Para revisar su padrón completo de proveedores, con expediente y evidencia: https://www.vigialegal.mx

---

**English.** Vendor checks for Mexico from your agent: SAT 69-B and art. 69 lists and the STPS REPSE registry, by RFC, and CFDI status on the SAT public verification service (`validar_cfdi`, `validar_cfdis`; 1 credit per CFDI queried; it does not replace the PAC or rule on deductibility). Remote MCP server at `https://www.vigialegal.mx/mcp`, Bearer key (free, 100 credits) at https://www.vigialegal.mx/mcp. Responses are in Spanish.
