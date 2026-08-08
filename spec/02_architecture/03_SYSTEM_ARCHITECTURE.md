# 06_SYSTEM_ARCHITECTURE.md

Version: 1.0
Status: FOUNDATION

# Objetivo

Definir la arquitectura técnica de referencia de AgentOS.

La arquitectura deberá permitir evolucionar el sistema durante muchos años,
incorporando nuevos productos, agentes y tecnologías sin reescribir el Core.

---

# Capas

1. Presentation Layer
2. API Layer
3. Core Layer
4. Domain Layer
5. Runtime Layer
6. Infrastructure Layer
7. External Integrations

---

# Presentation Layer

Clientes oficiales:

- AgentOS Web
- AgentOS Desktop
- AgentOS Mobile
- AgentOS CLI
- SDK
- API Consumers
- Autonomous Agents

No contiene lógica de negocio.

---

# API Layer

Responsabilidades:

- Authentication
- Authorization
- Rate Limiting
- Versioning
- Validation
- Event Publishing

Todo acceso al Core pasa por esta capa.

---

# Core Layer

El corazón del sistema.

Contiene:

- Identity
- Organizations
- Workspaces
- Projects
- Missions
- Objectives
- Assets
- Capabilities
- Permissions
- Event Bus

Es la única fuente de verdad.

---

# Domain Layer

Modela el negocio.

Entidades principales:

- Actor
- Agent
- Asset
- Workspace
- Organization
- Mission
- Objective
- Project
- Capability
- Connector

Debe permanecer independiente de frameworks.

---

# Runtime Layer

Ejecuta:

- Agents
- Jobs
- Workflows
- Schedulers
- Event Consumers

El Runtime nunca depende de una interfaz gráfica.

---

# Infrastructure Layer

Servicios compartidos:

- PostgreSQL
- Redis
- Object Storage
- Vector Database
- Secrets
- Monitoring
- Logging
- Backup
- Notifications

Toda dependencia externa se abstrae mediante adaptadores.

---

# Integrations

Implementadas exclusivamente mediante Connectors.

Ejemplos:

- GitHub
- Docker
- SAP
- Stripe
- Slack
- Gmail
- Anthropic
- OpenAI
- OpenRouter

Nunca integrar proveedores directamente desde el Core.

---

# Event Driven

Los módulos se comunican preferentemente mediante eventos.

Ejemplos:

ProjectCreated
↓

GenerateArchitecture

↓

GenerateDocumentation

↓

CreateRepository

↓

ProvisionInfrastructure

↓

NotifyChief

---

# Arquitectura de Agentes

Todo agente implementa el mismo contrato:

- initialize()
- execute()
- health()
- metrics()
- upgrade()
- rollback()
- shutdown()

---

# Observabilidad

Todo módulo debe exponer:

- Logs
- Metrics
- Health
- Traces
- Version
- Cost

---

# Seguridad

Principios:

- Least Privilege
- Zero Trust
- Audit Trail
- Secret Management
- Immutable Production

---

# Escalabilidad

Cada módulo debe poder:

- desplegarse de forma independiente
- versionarse de forma independiente
- reemplazarse sin afectar el dominio

---

# Decisiones Arquitectónicas

- Headless First
- API First
- Event Driven
- Modular Monolith inicialmente
- Evolución hacia servicios cuando exista necesidad real
- Assets como patrimonio central
- Interfaces desacopladas del Core

---

# Objetivo Final

Construir una arquitectura estable donde el Core permanezca constante mientras
interfaces, modelos de IA, agentes, conectores e infraestructura evolucionan de
forma independiente.
