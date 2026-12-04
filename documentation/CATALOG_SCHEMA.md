# Contrato de `catalog.json`

Campos raíz:
- `schema_version` (entero): versión del formato.
- `catalog_version` (texto): versión visible del catálogo.
- `project`, `organization`, `updated_at`.
- `mods` (array).

Campos de cada mod:
- `id`: identificador estable, único.
- `name`, `creator`, `game`, `version`.
- `source`: por ejemplo `github_release` o `steam_workshop`.
- `release_tag`, `file_name`, `download_url`.
- `archive_format`, `extract`.
- `sha256`: SHA-256 hexadecimal de 64 caracteres del archivo descargado.
- `status`: `available` o `coming_soon`.

Reglas:
1. No reutilizar un `id` para otro mod.
2. No publicar `available` sin un enlace HTTPS funcional.
3. Para descargas directas, publicar SHA256 calculado sobre los bytes exactos del asset.
4. Si `extract` es true, el launcher actual espera un RAR con exactamente un `.scs`.
5. Los campos nuevos deben ser compatibles hacia atrás; no eliminar campos existentes sin incrementar `schema_version`.
