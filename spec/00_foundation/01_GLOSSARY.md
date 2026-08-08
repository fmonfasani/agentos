# 01_GLOSSARY.md

Version: 1.0
Status: FOUNDATION

# Introducción

Este documento define el vocabulario oficial de AgentOS.
Toda la documentación, el código y las conversaciones deberán utilizar estas definiciones.

---

# Actor

Cualquier entidad capaz de autenticarse e interactuar con AgentOS.

Tipos:
- Humano
- Agente
- Organización
- Sistema
- API
- Otra instancia de AgentOS

---

# Asset

Todo elemento reutilizable que aumenta el patrimonio de AgentOS.

Ejemplos:
- Componentes
- Agentes
- Conectores
- Templates
- Arquitecturas
- Documentación
- Benchmarks
- SDKs
- Workflows

---

# Agent

Unidad especializada de trabajo.

Puede utilizar IA o ser completamente determinístico.

Todo agente posee:
- Nombre
- Versión
- Estado
- Contrato
- Capacidades
- Métricas
- Historial

---

# Chief

Agente responsable de coordinar el resto de los agentes.

No ejecuta trabajo especializado.
Planifica, asigna, prioriza y supervisa.

---

# Workspace

Espacio de trabajo principal.

Representa una empresa, producto o iniciativa.

Contiene:
- Objetivos
- Proyectos
- Actores
- Agentes
- Assets
- Infraestructura
- Knowledge

---

# Project

Iniciativa temporal destinada a producir valor y generar nuevos Assets.

---

# Mission

Objetivo estratégico de alto nivel.

Ejemplo:
"Construir Devps"

---

# Objective

Resultado medible que acerca una Mission a su cumplimiento.

---

# Task

Trabajo puntual necesario para completar un Objective.

---

# Capability

Funcionalidad reutilizable ofrecida por AgentOS.

Ejemplos:
- Create Project
- Deploy
- Execute Agent
- Generate Documentation

Todas las interfaces consumen Capabilities.

---

# Connector

Integración reutilizable con plataformas externas.

Ejemplos:
- GitHub
- SAP
- Docker
- Gmail
- Stripe
- OpenAI
- Anthropic

---

# Core

Núcleo de AgentOS.

Contiene toda la lógica de negocio.

---

# Runtime

Motor encargado de ejecutar agentes y workflows.

---

# Interface

Cliente que consume las capacidades del Core.

Interfaces oficiales:
- Web
- Desktop
- Mobile
- CLI
- API
- SDK

---

# Knowledge

Información estructurada disponible para humanos y agentes.

---

# Experience

Conocimiento validado mediante uso real.

Toda Experience debería transformarse en Assets.

---

# Patrimony

Conjunto de todos los Assets acumulados por AgentOS.

Es la principal fuente de valor del ecosistema.

---

# Human Development Time (HDT)

Tiempo humano necesario para entregar valor.

Es la métrica principal de AgentOS.

---

# Headless

Principio arquitectónico donde toda la lógica reside en el Core y las interfaces son únicamente clientes.

---

# Production

Estado certificado y estable de un agente o componente.

Nunca debe modificarse directamente.

---

# Evolution

Proceso mediante el cual un agente o Asset genera una nueva versión luego de superar pruebas y certificaciones.

---

# Organization

Entidad que agrupa actores, proyectos, assets y objetivos.

---

# Ecosystem

Conjunto de repositorios, servicios, agentes y plataformas que conforman AgentOS.

---

# Fuente de Verdad

Toda definición contenida en este documento tiene prioridad sobre cualquier interpretación informal.
