---
name: revisar-proveedores
description: Revisa proveedores mexicanos por RFC contra fuentes públicas (lista 69-B y listados del art. 69 del SAT, padrón REPSE de la STPS) con el MCP de Vigía Legal. Úsela cuando le pidan revisar un proveedor, una lista de RFC, si una empresa está en la 69-B o si tiene registro REPSE, si un CFDI está vigente o cancelado, o las fechas de ICSOE y SISUB.
---

# Revisar proveedores con Vigía Legal

Requiere el MCP `vigia` conectado con una llave (el plugin la pide al instalarse). La llave es gratuita, con 100 créditos, en https://www.vigialegal.mx/mcp

## Tools
- `consultar_rfc`: un RFC. 1 crédito.
- `consultar_rfcs`: hasta 10 RFC en una llamada. 1 crédito por RFC.
- `validar_cfdi`: un CFDI, por XML completo o por `uuid`, `rfcEmisor`, `rfcReceptor` y `total` (nunca ambos). 1 crédito si el SAT responde.
- `validar_cfdis`: hasta 10 CFDI en una llamada. 1 crédito por CFDI consultado.
- `fechas_icsoe_sisub`: próxima ventana de ICSOE (IMSS) y SISUB (INFONAVIT). Sin costo.
- `buscar_recursos` y `leer_recurso`: guías de Vigía Legal sobre REPSE. Sin costo.

## Cómo trabajar
1. Junte los RFC antes de consultar y use `consultar_rfcs` en tandas de 10: cuesta lo mismo y ahorra llamadas.
2. Valide el formato antes de gastar créditos: 12 caracteres para persona moral, 13 para física.
3. Presente el resultado por proveedor, con el semáforo y la fuente que lo explica:
   - **Rojo:** aparece en una lista del SAT. Dígalo primero y sugiera revisar la operación con su asesor fiscal.
   - **Ámbar:** típicamente, sin registro REPSE. Solo importa si el proveedor presta servicios especializados.
   - **Verde:** sin registros en las tres fuentes a la fecha de cada versión.
   - **Consulta incompleta:** falta al menos una fuente; no lo presente como verde.
4. Incluya siempre la fecha de versión de cada fuente y el aviso: es el estado según fuentes públicas, no una opinión fiscal ni un dictamen.
5. Informe los créditos que quedan al final.

## CFDI
- Prefiera el XML: además del estado en el SAT, la respuesta lista reglas de estructura. Con solo datos, se consulta el estado.
- Las entradas ilegibles y las que el SAT no respondió (`no_consultado`) no se cobran; dígalo y sugiera reintentar.
- Cada CFDI trae su aviso: «Consulta el servicio público de verificación del SAT; no reemplaza al PAC ni dictamina deducibilidad.» Inclúyalo siempre. No diga que el CFDI es «deducible» ni que «cumple».
- No guardamos el XML ni los datos; tampoco los repita fuera de lo que el usuario pidió.

## Qué no hacer
- No afirme que un proveedor «cumple» o que el riesgo «desaparece»: la consulta muestra el estado en listas públicas, no revisa su expediente.
- Si se terminan los créditos, la tool lo dice; pase el enlace que trae la respuesta y no reintente.
