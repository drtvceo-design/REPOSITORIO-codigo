# AGENTS.md — Gobernanza Transversal (`REPOSITORIO-codigo`)

1. **Cero Secretos:** Jamás commitear `.env`, `client_secret*.json`, `credentials.json`, `token.json`, claves API ni bases SQLite.
2. **Cortafuegos Obligatorio:** Mantener separados **Mundo A (`CONSORCIO_LEGAL_ELEUSIS_PRINCIPAL` / `BANCO-GANADERO-BOVEDA-CENTRAL` / `Apple-Technology`)** y **Mundo B (`eleusis-icono-SA` / `pagina web` / `kuchiuyas.com` / `boliviachic.c0m`)**; este repositorio documenta la arquitectura transversal sin exponer piezas judiciales privadas ni credenciales.
3. **Actualización Consistente:** Cualquier cambio de plugins, workspaces o repositorios debe reflejarse en `docs/01..04` y sincronizarse con `GEMINI.md` y `CLAUDE.md`.
