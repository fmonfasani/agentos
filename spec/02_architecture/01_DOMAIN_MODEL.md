# 03_DOMAIN_MODEL.md

Version: 1.0
Status: FOUNDATION

# Objetivo

Este documento define el modelo conceptual oficial de AgentOS.
Describe las entidades principales del ecosistema y sus relaciones.

---

# Principios

- El dominio debe ser independiente de la tecnología.
- El dominio representa el negocio, no la implementación.
- Todas las decisiones de arquitectura deberán respetar este modelo.

---

# Entidades principales

## Organization

Representa una empresa o entidad propietaria de recursos.

Contiene:
- Workspaces
- Actores
- Assets
- Proyectos
- Infraestructura

---

## Workspace

Unidad principal de trabajo.

Representa una oficina digital.

Contiene:
- Projects
- Missions
- Objectives
- Agents
- Assets
- Knowledge

---

## Project

Iniciativa temporal destinada a producir valor.

Entradas:
- Objetivos
- Requerimientos

Salidas:
- Assets
- Releases
- Conocimiento

---

## Mission

Objetivo estratégico de alto nivel.

Ejemplo:
- Construir Devps
- Lanzar SkillOS
- Crear un CRM

Una Mission contiene múltiples Objectives.

---

## Objective

Resultado medible.

Puede generar múltiples Tasks.

---

## Task

Unidad mínima de trabajo.

Puede ser ejecutada por:
- Humano
- Agente
- Sistema

---

## Actor

Entidad capaz de consumir capacidades.

Tipos:
- Human
- Agent
- Organization
- External System
- API Client
- AgentOS Instance

Todos comparten el mismo modelo de autenticación y autorización.

---

## Agent

Actor especializado.

Características:
- Versionado
- Estado
- Contrato
- Capacidades
- Métricas
- Dependencias

Estados:
IDEA → DESIGN → DEV → QA → CERTIFIED → CANARY → PRODUCTION → DEPRECATED → ARCHIVED

---

## Capability

Funcionalidad reutilizable expuesta por el Core.

Ejemplos:
- Create Project
- Deploy
- Execute Workflow
- Generate PRD
- Create Agent

Las interfaces consumen Capabilities.

---

## Service

Implementación técnica de una o más Capabilities.

Los Services nunca dependen de una interfaz específica.

---

## Asset

Elemento reutilizable generado por el ecosistema.

Tipos:
- Component
- Template
- Architecture
- Connector
- Agent
- Prompt
- Documentation
- Workflow
- Benchmark
- Dataset
- SDK

Todo Asset posee:
- Id
- Owner
- Version
- Estado
- Metadata
- Historial

---

## Knowledge

Repositorio de información estructurada.

Incluye:
- Documentación
- ADR
- RFC
- Playbooks
- Research
- Lessons Learned

---

## Experience

Conocimiento validado por uso real.

Debe transformarse progresivamente en Assets.

---

## Connector

Integración con sistemas externos.

Ejemplos:
- GitHub
- SAP
- OpenAI
- Anthropic
- Stripe
- Docker

---

## Runtime

Motor encargado de ejecutar:
- Agentes
- Workflows
- Jobs
- Automatizaciones

---

## Core

Núcleo de AgentOS.

Responsabilidades:
- Seguridad
- Capabilities
- Servicios
- Eventos
- Dominio

---

# Relaciones

Organization
└── Workspace
    ├── Mission
    │   └── Objective
    │       └── Task
    ├── Project
    ├── Agent
    ├── Asset
    ├── Knowledge
    └── Infrastructure

Actor
    ├── Human
    ├── Agent
    ├── System
    └── API Client

Capability
    ↓
Service
    ↓
Core

---

# Reglas del dominio

1. Todo Actor consume Capabilities.
2. Todo Project debe generar Assets.
3. Todo Asset debe ser reutilizable.
4. Ningún Service depende de una interfaz.
5. Toda Mission debe poder medirse mediante Objectives.
6. Todo Agent es un Actor.
7. Todo Agent posee un contrato y un ciclo de vida.
8. Todo conocimiento relevante debe incorporarse al dominio.

---

# Objetivo final

Construir un dominio estable que permita que AgentOS evolucione durante años sin depender de tecnologías, proveedores o interfaces específicas.
