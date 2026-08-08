# AgentOS

> Engineering Operating Platform Headless. Su misión: reducir en un **99%** el tiempo humano necesario para construir software.

**La especificación es la fuente de verdad:** `spec/MASTER_SPEC.md`. Nada se implementa sin estar especificado; el código es solo una implementación.

AgentOS **no** es un IDE. **No** es un Dashboard. **No** es un sistema de agentes. **No** es DevOps. Es la **oficina digital** desde la cual un humano o un ecosistema de agentes crea, mantiene y opera cualquier producto de software: la **capa de patrimonio** de una organización de ingeniería, donde todo lo que se construye una vez queda disponible para siempre.

## Núcleo e interfaces

Toda la lógica de negocio vive en **AgentOS Core**. Las interfaces son **únicamente clientes del Core**:

| Interfaz        | Rol                                 |
| --------------- | ----------------------------------- |
| AgentOS Web     | Cliente del Core (navegador)        |
| AgentOS Desktop | Cliente del Core (escritorio)       |
| AgentOS Mobile  | Cliente del Core (móvil)            |
| AgentOS CLI     | Cliente del Core (terminal)         |
| AgentOS API     | Contrato HTTP de capacidades        |
| AgentOS SDK     | Cliente programático del Core       |

- Todas las interfaces consumen **exactamente las mismas capacidades**. Ninguna tiene privilegios especiales.
- Cualquier **Actor** (humano, agente autónomo, sistema externo, API, otra plataforma, otra instancia de AgentOS, organización) consume los mismos contratos y capacidades (ADR-0007).
- Regla de diseño: si una funcionalidad solo es accesible desde una interfaz y no desde el Core, está **mal ubicada**.

## Principios rectores

1. **Nunca se desarrolla dos veces la misma solución.** Toda mejora se convierte en un activo reutilizable.
2. **Los LLM nunca ejecutan trabajo repetitivo.** Los LLM se usan únicamente para investigación, diseño, evolución y resolución de problemas nuevos.
3. **Todo proceso repetitivo evoluciona hacia un agente determinístico.**
4. **Los agentes en PRODUCTION son inmutables.** Toda mejora genera una nueva versión (semver) con su propio ciclo de vida.
5. **Arquitectura modular, desacoplada, versionada, documentada, testeada, medible y reutilizable.**
6. **Interfaces = clientes puros del Core.** Ninguna interfaz ni actor tiene privilegios especiales; todos consumen las mismas capacidades.

## Ciclo de vida de un agente

```
IDEA → DESIGN → DEV → QA → CERTIFIED → CANARY → PRODUCTION → DEPRECATED → ARCHIVED
```

- Ningún agente en `PRODUCTION` puede modificarse.
- Las transiciones están protegidas por guardias (p. ej. `QA → CERTIFIED` exige pruebas que pasan + benchmark).
- `ARCHIVED` es terminal.

## Patrimonio de AgentOS

| Tipo          | Descripción                                              |
| ------------- | -------------------------------------------------------- |
| agent         | Proceso determinístico reutilizable                      |
| connector     | Adaptador a una herramienta externa                      |
| component     | Bloque de construcción de código                         |
| architecture  | Patrón/estructura de referencia                          |
| template      | Punto de partida de un proyecto                          |
| workflow      | Secuencia determinística de pasos                        |
| knowledge     | Documentación, ADRs, lecciones                           |
| benchmark     | Suite de evaluación de activos                           |
| documentation | Documento de soporte                                    |

## Reglas de decisión (antes de implementar cualquier funcionalidad)

1. ¿Cuántas horas humanas ahorra?
2. ¿Puede reutilizarse?
3. ¿Reduce dependencia de herramientas externas?
4. ¿Aumenta el patrimonio de AgentOS?
5. ¿Puede evolucionar hacia un agente autónomo?

Si la respuesta es negativa → reconsiderar.

## Arquitectura multi-repo

Cada repositorio tiene **una única responsabilidad** y permite que decenas de agentes trabajen en paralelo.

| Repo             | Responsabilidad                                                        |
| ---------------- | ---------------------------------------------------------------------- |
| `core`           | Kernel: tipos, esquemas, state machine, semver, determinismo. Zero deps |
| `actor`          | Actor-Centric: identidad, capacidades, autorización, servicios stateless |
| `registry`       | Catálogo de activos: formato, validación, versionado, búsqueda         |
| `orchestrator`   | Ejecución de workflows determinísticos paso a paso                     |
| `connectors`     | Adaptadores de infraestructura: filesystem, shell, git, http, llm      |
| `agents`         | Agentes determinísticos certificados del propio sistema                |
| `templates`      | Plantillas de proyectos (ts-lib, node-api, ts-cli, python-lib, docs)   |
| `cli`            | Interfaz `agentos` para humanos y agentes                              |
| `knowledge`      | ADRs, benchmarks, roadmap, lecciones                                   |

Todos los repos comparten un espacio de trabajo npm (`npm workspaces`) para desarrollo local; cada uno conserva su propio `.git` y puede publicarse/independizarse sin reescrituras.

## Quickstart

```bash
npm install            # desde agentos/ (instala todos los workspaces)
npm run build          # compila core, registry, orchestrator, connectors, agents, templates, cli
npm test               # ejecuta la suite de tests de todos los workspaces

node cli/dist/cli.js doctor
node cli/dist/cli.js asset new --type agent --name mi-agente
node cli/dist/cli.js asset list
node cli/dist/cli.js agent transition agentos.mi-agente --to DEV --reason "implementado"
node cli/dist/cli.js workflow run workflows/example.json
```

## Stack

- **Runtime:** Node.js ≥ 20 (ESM, TypeScript).
- **Kernel y paquetes:** TypeScript strict, cero dependencias de runtime donde sea posible.
- **Tests:** Vitest.
- **Registries:** filesystem JSON (v0), migrable a cualquier store.

## Roadmap

Ver `spec/10_roadmap/ROADMAP.md` (fuente de verdad) y `knowledge/ROADMAP.md` (espejo de transición).
