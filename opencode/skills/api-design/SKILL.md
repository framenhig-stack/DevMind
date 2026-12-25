---
name: api-design
description: Disena y revisa contratos de APIs backend (REST, webhooks o RPC), esquemas de entrada/salida, validacion, codigos de estado, paginacion, idempotencia, autenticacion y manejo de errores.
---

# Skill: API Engineering

## Checklist de diseno y revision
1. **Contrato explicito:** metodo, ruta/recurso, headers, parametros, cuerpo de entrada, respuesta exitosa y errores estructurados (consistentes en toda la API).
2. **Validacion en frontera:** valida tipos, rangos, formatos y campos requeridos en el servidor; nunca confies solo en validacion frontend.
3. **Codigos HTTP y errores:** usa codigos semanticos (`200/201/204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`) sin filtrar stack traces ni detalles internos.
4. **Seguridad:** autenticacion y autorizacion por recurso (evitar IDOR), limites de tasa (*rate limiting*), tamano maximo de payload y CORS restrictivo.
5. **Operaciones seguras:** paginacion en colecciones, timeouts en llamadas externas, idempotencia en operaciones criticas de escritura y versionado claro si habra cambios incompatibles.
6. **Documentacion:** actualiza OpenAPI/contrato o ejemplos solo con rutas reales verificadas en el codigo.

## Limites
- No inventes endpoints ni esquemas no comprobados en el repositorio.
- Nunca incluyas tokens ni llaves reales en ejemplos de `curl` o OpenAPI.