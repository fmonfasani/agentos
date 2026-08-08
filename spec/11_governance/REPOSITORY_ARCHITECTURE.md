# REPOSITORY_ARCHITECTURE.md

Version: 0.1
Estado: PROPUESTA
Última actualización: 2026-08-08

# Objetivo

Proponer la arquitectura de repositorio definitiva de AgentOS basada en responsabilidades (bounded contexts), no en los nombres actuales. Incluye la clasificación de cada workspace existente, las propuestas de división, fusión o eliminación con su justificación, y un plan de migración incremental que mantenga compatibilidad durante la transición.

Esta propuesta se documenta por ahora; no se mueve código hasta que sea aprobada (decisión pendiente: nueva ADR que reemplace ADR-0002 multi-repo).

# Estado Actual

- 8 workspaces npm: `core`, `actor`, `registry`, `orchestrator`, `connectors`, `agents`, `templates`, `cli`.
- 10 repos GitHub independientes (ADR-0002 multi-repo): umbrella + un repo por dominio + knowledge.
- `spec/` recién creada como única fuente de verdad.
- `knowledge/` (repo aparte) contiene ADRs, roadmap, benchmarks y lecciones.

# Arquitectura Objetivo

```
agentos/
  spec/          La verdad del sistema (documentación oficial; MASTER_SPEC como entrada)
  apps/          Interfaces puras del Core: cli, web, desktop, mobile (clientes, sin lógica de negocio)
  services/      Lógica de negocio del Core: dominio, identidad/autorización, catálogo, orchestrator, conectores de negocio
  agents/        Implementación de agentes (empleados del ecosistema)
  packages/      Librerías compartidas sin lógica de negocio: templates, adaptadores técnicos, SDKs
  infra/         Docker, Terraform, K8s, VPS, CI/CD
  scripts/       Automatizaciones de repositorio
  tools/         Utilidades de desarrollo
  tests/         Tests de integración/E2E entre módulos
  .github/       Workflows de CI
  README.md
```

Regla: `apps/` y `agents/` solo consumen capacidades de `services/` vía API/SDK. `packages/` no depende de ningún módulo de negocio. `services/` no depende de ninguna interfaz.

# Clasificación de Workspaces Actuales

| Workspace | Responsabilidad | Destino objetivo | Acción |
| --- | --- | --- | --- |
| `core` | Dominio: tipos, lifecycle, semver, determinismo, capabilities, domain model | `services/core` | Fusionar `actor` dentro |
| `actor` | Identidad, autorización, registro de servicios (Actor-Centric) | `services/core` (módulo identity/auth) | **Fusión** en `core` |
| `registry` | Catálogo de assets (filesystem JSON, versionado) | `services/catalog` | **Renombrado** (el dominio lo llama Asset Catalog, capabilities `catalog.*`) |
| `orchestrator` | Runner de workflows determinísticos | `services/orchestrator` | Renombrado a contexto `runtime` a futuro |
| `connectors` | Adaptadores técnicos: fs, shell, git, http, llm | `packages/adapters` + `services/connectors` | **División** |
| `agents` | Agentes determinísticos (scaffold, run-benchmark, generate-docs) | `agents/` | Movimiento (ya alineado) |
| `templates` | Templates de proyectos con rendering determinístico | `packages/templates` | Movimiento |
| `cli` | Interfaz oficial CLI | `apps/cli` | Movimiento |
| `knowledge` (repo) | ADRs, roadmap, benchmarks, lecciones | `spec/` (07_decisions, 10_roadmap, 09_research) | **Fusión** en `spec/` |

# Decisiones Propuestas

## 1. Fusionar `actor` → `core` (services/core)

**Justificación:** pertenecen al mismo bounded context "Core" (dominio + seguridad). `actor` ya depende de `core` y su lógica (identidad, capacidades, autorización) es inseparable del núcleo. Separarlos fragmenta la transacción de autorización y duplica conceptos (Capability vive en core, autorización en actor). El Core del spec (00/02) exige "única fuente de verdad" y "seguridad" como responsabilidad del Core.

## 2. Renombrar `registry` → `services/catalog`

**Justificación:** el spec (03_DOMAIN_MODEL) define Asset como entidad y la capability `catalog.*` como su acceso. "Registry" es un nombre de implementación; "Catalog" es el término de dominio. El rename es cosmético pero alinea vocabulario con el glosario.

## 3. Dividir `connectors`

**Justificación:** mezcla dos responsabilidades distintas: (a) adaptadores técnicos puros (fs, shell, git, http, llm) que son librerías sin lógica de negocio → `packages/adapters`; (b) el servicio de conectores de negocio (GitHub, SAP, Stripe como capabilities) → `services/connectors`. Esta división respeta la regla "toda integración externa se implementa mediante Connectors" y mantiene `packages/` libre de lógica de negocio.

## 4. `cli` → `apps/cli`

**Justificación:** el CLI es una interfaz oficial (ADR-0008). `apps/` agrupa todas las interfaces puras (Web, Desktop, Mobile, CLI). Como cliente fino del Core, no contiene lógica de negocio.

## 5. `knowledge` → `spec/`

**Justificación:** los ADRs, el roadmap, los benchmarks y las lecciones son especificación, no código. Mantenerlos en un repo separado duplica la fuente de verdad. Se migran a `spec/07_decisions/adr`, `spec/10_roadmap`, `spec/09_research`. El repo `agentos-knowledge` queda deprecado como puente durante la transición.

## 6. Eliminaciones

Ninguna eliminación dura. Solo fusiones/divisiones. `templates` y `agents` conservan su identidad.

# Plan de Migración Incremental

Cada fase mantiene tests verdes, CI funcional y compatibilidad de importación.

## M1 — Especificación (ejecutada)
- `docs/` → `spec/` con estructura completa + MASTER_SPEC.
- Sin tocar código.

## M2 — Contenido de knowledge (pendiente)
- Migrar ADRs a `spec/07_decisions/adr`, roadmap a `spec/10_roadmap`, benchmarks a `spec/09_research`.
- `knowledge/README.md` se convierte en puente con enlaces a `spec/`.
- El repo `agentos-knowledge` queda congelado.

## M3 — Renombrados de paquetes (cuando haya primer consumidor externo)
- Publicar `@agentos/catalog` manteniendo `@agentos/registry` como re-export durante una release (major).
- Bump semver minor de `core` y `actor`; major en renames.
- Actualizar dependencias declaradas en workspaces.

## M4 — Monorepo físico (requiere nueva ADR)
- `git mv` de cada dominio a su carpeta destino en el umbrella.
- Consolidar los repos en uno solo; ADR-0002 se reemplaza explícitamente por decisión de gobernanza.
- Los remotos antiguos quedan archivados como tags.

## M5 — Limpieza
- Eliminar bridges (re-exports, symlinks).
- Actualizar `spec/03_engineering` (git strategy, CI/CD) para monorepo.
- Verificación final: build + tests + `agentos doctor` sanos desde el monorepo.

# Criterios de Aceptación

- La arquitectura sostiene 10 años: cada módulo evoluciona de forma independiente.
- Ninguna fase rompe compatibilidad más allá de una release semver.
- `apps/` y `agents/` nunca dependen de implementación interna de `services/`.
- `spec/` sigue siendo la única fuente de verdad; el código referencia ADRs.
- La métrica maestra (HDT) sigue medible en cada fase.

# Pendiente

- Decisión de gobernanza: monorepo vs multi-repo (requiere RFC + ADR).
- Aprobación de esta propuesta por el Architecture Review Board.
