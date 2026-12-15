# REPOSITORIO-codigo · Arquitectura Lógica del Ecosistema Multiagente, Multicuenta & Multi-Modelo

Centro técnico de ordenamiento transversal para el ecosistema de ingeniería, automatización legal-forense, portales web, aplicaciones médicas con IA, medios digitales y Web3 construido por el **Dr. Ignacio Pastor Tapia Vargas** (**Sucre, Bolivia**).

> [!IMPORTANT]
> **Cortafuegos Estricto de Dos Mundos:** El **Mundo A (Búnker Judicial / Consorcio Legal Eleusis)** y el **Mundo B (Holding Eleusis Ícono S.A. / Portales Públicos, Medios y Web3)** comparten arquitectura multiagente y estándares técnicos, pero **operan en workspaces, repositorios y datos 100% separados** para proteger privacidad, reservas legales y seguridad de producción.

```mermaid
flowchart TB
  HUB["REPOSITORIO-codigo\n(Arquitectura, Conectores, Plugins y Directorio)"]

  subgraph MA["MUNDO A · Búnker Judicial (Privado y Aislado)"]
    direction TB
    A1["00_DESPACHO_UNICO_MULTIAGENTE_A4_DIC2026\n(12 Frentes Procesales)"]
    A2["BANCO_GANADERO_MASTER_UNIFICADO_15DIC2026\n(NUREJ 10147359)"]
    A3["CONSORCIO_LEGAL_ELEUSIS_PRINCIPAL.git\n+ BANCO-GANADERO-BOVEDA-CENTRAL.git"]
    A4["Apple-Technology.git + apple-technology.com\n(CANDADO INMUTABLE — SOLO LECTURA)"]
    A1 <--> A2
    A2 --> A3
    A3 --> A4
  end

  subgraph MB["MUNDO B · Holding Eleusis Ícono S.A. (Público / Creativo)"]
    direction TB
    B1["eleusis-icono-SA.git\n(ELEUSIS_ICONO_SA_HOLDING_MASTER)"]
    B2["pagina web / central-redes-drtapia\n(drtapiavargas.com + 16 Apps IA / Voz)"]
    B3["kuchiuyas.com + Kuchi TV Facebook\n(72 NFTs ARC-3 + Sátira + Noticias)"]
    B4["boliviachic.c0m (React 19 + Vite 6)\n+ Universo Life / Panas / Real de a 8"]
    B1 --> B2
    B1 --> B3
    B1 --> B4
  end

  HUB -. "Arquitectura, 42 Plugins y Gobernanza\n(CERO mezcla de datos)" .-> MA
  HUB -. "Arquitectura, 42 Plugins y Gobernanza\n(CERO mezcla de datos)" .-> MB
```

## Índice de Documentación Ordenada

| Documento | Contenido |
| :--- | :--- |
| [01_ARQUITECTURA_ESPACIOS_Y_ENTORNOS.md](./docs/01_ARQUITECTURA_ESPACIOS_Y_ENTORNOS.md) | Mapa lógico de `.code-workspace`, distribución multicuenta (`3` Ultra + `6` Gmail Creativas) y gobernanza `AGENTS.md` / `GEMINI.md` / `CLAUDE.md`. |
| [02_CATALOGO_CONECTORES_SKILLS_PLUGINS_Y_AGENTES.md](./docs/02_CATALOGO_CONECTORES_SKILLS_PLUGINS_Y_AGENTES.md) | Clasificación en 3 capas de los **`42` plugins**, servidores **MCP**, CLIs y subagentes especialistas. |
| [03_DIRECTORIO_WEBS_LANDINGS_APPS_Y_PROYECTOS.md](./docs/03_DIRECTORIO_WEBS_LANDINGS_APPS_Y_PROYECTOS.md) | Inventario ordenado de webs, landings, portales WordPress/React/PHP, cuadernos Colab, canal *Kuchi TV* y proyectos del Holding. |
| [04_MATRIZ_REPOSITORIOS_FEDERADOS.json](./docs/04_MATRIZ_REPOSITORIOS_FEDERADOS.json) | Matriz legible por máquina de repositorios, zonas de cortafuegos, tags vigentes y entornos. |
| [AGENTS.md](./AGENTS.md) · [GEMINI.md](./GEMINI.md) · [CLAUDE.md](./CLAUDE.md) | Reglas operativas sincronizadas para **Antigravity**, **Gemini CLI/Models** y **Claude/Claude Code**. |

## Repositorios Federados Activos (`15/12/2026`)

| Repositorio | Zona | Función |
| :--- | :--- | :--- |
| `drtvceo-design/REPOSITORIO-codigo` | `TRANSVERSAL` | Índice arquitectónico maestro, script base `nexus_ia.py` y catálogos técnicos sin secretos. |
| `drtvceo-design/CONSORCIO_LEGAL_ELEUSIS_PRINCIPAL` | `MUNDO_A` | Gobernanza del Despacho Único (`12` frentes), `5` workspaces y auditoría SHA-256. |
| `drtvceo-design/BANCO-GANADERO-BOVEDA-CENTRAL` | `MUNDO_A` | Bóveda forense, empaquetado dual A4 / `< 1,85 MB` y portal de evidencia local. |
| `drtvceo-design/Apple-Technology` | `MUNDO_A` | Plataforma forense IA y bóveda QR (producción con candado inmutable). |
| `drtvceo-design/eleusis-icono-SA` | `MUNDO_B` | Holding Corporativo Eleusis Ícono S.A. (`README`, `WHITEPAPER`, `ROADMAP`, `v1.0.0`). |

## Código Base Preservado
- [`nexus_ia.py`](./nexus_ia.py): Conector Python inicial de autenticación OAuth Drive/Gmail + Gemini con carga segura vía `.env` (sin secretos embebidos).
