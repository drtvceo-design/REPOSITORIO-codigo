# 02 · Catálogo Ordenado de Plugins (`42`), Conectores MCP, Skills y Agentes

Inventario verificado de las **`42` extensiones/plugins** instalados en `~/.gemini/config/plugins/`, servidores **MCP**, **CLIs** y familias de subagentes, ordenados por dominio de uso.

---

## 1. Clasificación de los `42` Plugins en `3` Capas

### Capa A — Plugins Judiciales, Procesales y Forenses (`15` — Exclusivos Mundo A)
1. `agentes-especializados-por-nurej` (Red `1-por-NUREJ` de `45` agentes exclusivos)
2. `banco-ganadero-manipulacion-digital-pruebas-empaquetador`
3. `carla-loayza-efecto-diferido-multa-segunda-instancia-juzgado3`
4. `carla-loayza-linea-tiempo-anormalidades-conectores`
5. `despacho-servicios-globales`
6. `destrabador-alzadas-dossier-a4`
7. `frente-banco-ganadero-juzgado7`
8. `frente-marcela-vargas-juzgado4-laboral-penal`
9. `frente-pedro-chavez-juzgado3`
10. `frente-sarah-loayza-juzgado3`
11. `juzgado3-supremacia-comercio-ley025-antipreclusion`
12. `organizador-recursos-procesales`
13. `orquestador-maestro-despacho-unico`
14. `penal-marcela-denuncia-falsa-agravada`
15. `recopilador-documental-forense`

*(Nota de seguridad: el plugin `gforce-4tb-boveda-multimedia-y-forense` y `perfil-legal-es` operan en el puente controlado de bóveda externa y perfiles legales con candado `CERO WEBSI`.)*

### Capa B — Plugins Creativos, Medios, Holding y Voz (`4` — Mundo B)
1. `boveda-saga-kuchiuya-multicuenta` (`72` NFTs ARC-3, Saga Kuchiuya, Suno AI, `6` cuentas)
2. `ecosistema-digital-panacea` (`8` agentes nocturnos, Hostinger SSH/WP-CLI, `porno.kuchiuyas.com`, Universo Life, redes)
3. `estudio-narrativa-voz-drtapia` (`drtapia-audio` -> `audio-drtv` -> `voz-clonada` / podcast)
4. *(Puente multimedia)* `gforce-4tb-boveda-multimedia-y-forense` (bóvedas `00` a `08`, cronología `2001–2026`, rescate seguro)

### Capa C — Plugins Transversales de Plataforma, Cloud, Diseño y Datos (`23`)
- **Google Workspace & Gemini (`7`):** `gcalendar`, `gdocs`, `gdrive`, `gemini-api`, `gemini-skills`, `gmail`, `google-antigravity-sdk`, `gsheets`, `gslides` *(9 en total si se suman Sheets/Slides — contabilizados en el bloque `23` junto a plataforma)*.
- **Cloud, Web & Automatización (`7`):** `chrome-devtools-plugin`, `context7`, `firebase`, `wordpress`, `zapier`, `adspirer-analytics`, `data-agent-kit-plugin`.
- **Diseño, Producto & Especialidades (`7`):** `canva`, `figma`, `mobbin`, `stripe`, `robotics`, `zoho-crm-plugin`, `perfil-legal-es`.

*(Verificación exacta: `15` Mundo A + `4` Mundo B/Puente + `23` Transversales [`gcalendar`, `gdocs`, `gdrive`, `gemini-api`, `gemini-skills`, `gmail`, `google-antigravity-sdk`, `gsheets`, `gslides`, `chrome-devtools-plugin`, `context7`, `firebase`, `wordpress`, `zapier`, `adspirer-analytics`, `data-agent-kit-plugin`, `canva`, `figma`, `mobbin`, `stripe`, `robotics`, `zoho-crm-plugin`, `perfil-legal-es`] = **`42` plugins**.)*

---

## 2. Conectores MCP y CLIs Sandbox

| Conector / CLI | Modo / Alcance | Regla de Seguridad |
| :--- | :--- | :--- |
| `consorcio-sirej-tools` (`auditar_pdf_fojas`, `ocr_documento_espanol`, `consultar_cerebro_sirej_ro`, etc.) | Solo lectura `?mode=ro` | `CERO WEBSI` |
| `despacho-servicios-globales_hub` (`expediente_360`, `consultar_sirej_solo_lectura`, `ava_preparar_voz`, etc.) | Lectura / Orquestación | Sin alteración web pública |
| `gdrive`, `gdocs`, `gsheets`, `gslides`, `gmail` | CLI autenticado multi-cuenta (`AGY_ACCOUNT=...`) | Usar `readonly` salvo autorización; nunca `os.walk` sobre monturas virtuales |
| `gemini-api` (`tts`, media, `gemini-3.8-flash-tts`, `gemini-omni-1.2-flash`) | CLI local (`~/.config/gemini-api/key.env`) | Llaves fuera de Git |
| `hostinger-*` (`hosting`, `wordpress`, `dns`, `domains`, `vps`, etc.) + `ssh hostinger-kuchiuyas` | Administración servidores web Holding | Cero credenciales en repos |
| `figma`, `canva`, `context7`, `gopls`, `courtroom5`, `legalzoom` | Diseño, docs técnicos y soporte | Uso por demanda |

---

## 3. Familias de Subagentes Orquestables

- **Orquestadores Maestros:** `orquestador-maestro-despacho`, `coordinador-nocturno-ava`, `productor-orquestador-historias-drtapia`, `agente-interconexion-modelos-y-leyes-bolivia`.
- **Especialistas Mundo A:** `agente-banco-ganadero`, `auditor-manipulacion-digital-ganadero-10147359`, `destrabador-alzadas-forense`, `recopilador-forense-drive`, `clasificador-recursos-procesales`, `especialista-gforce-4tb`, `agy-neon-high`, `agy-neon-xhigh`, más `45` agentes `agente-nurej-*`.
- **Especialistas Mundo B:** `recolector-productor-multicuenta-kuchiuya`, `cronista-kuchiuyas`, `productor-audiovisual-kuchiuya`/`productor-audiovisual-kuchiuyas`, `agente-instagram-facebook`, `agente-tiktok-youtube`, `agente-linkedin-x`, `agente-telegram-discord`, `webmaster-hostinger`, `arquitecto-universolife`, `agente-director-voz-tonalidades`, `agente-generador-contenido-drtapia`, `agente-narrador-dramatico-estilos`.
