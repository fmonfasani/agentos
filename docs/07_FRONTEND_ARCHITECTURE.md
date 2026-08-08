# 07_FRONTEND_ARCHITECTURE.md

Version: 1.0
Status: FOUNDATION

# Objetivo

Definir la arquitectura del Frontend de AgentOS.

El Frontend no es el producto.
El Frontend es una interfaz del Core.

---

# Principios

- Headless First
- API First
- Mobile Ready
- Desktop Ready
- Component Driven
- Context Aware
- Minimalista
- Accesible
- Altamente reutilizable

---

# Filosofía UX

El usuario no abre un proyecto.

El usuario entra a su oficina de ingeniería.

La plataforma gira alrededor de:

- Objetivos
- Agentes
- Assets
- Resultados

Nunca alrededor de archivos.

---

# Clientes Oficiales

- Web
- Desktop
- Mobile

Todos consumen las mismas APIs.

---

# Layout Principal

Header

Sidebar Contextual

Mission Control

Workspace

Panel Derecho Inteligente

Command Palette

Chat Persistente

---

# Sidebar

Debe cambiar según el contexto.

Ejemplo:

Proyecto SAP:
- Transportes
- Servicios
- Integraciones

Proyecto Mobile:
- Builds
- Dispositivos
- Releases

---

# Pantallas

## Mission Control

Centro de comando.

Muestra:

- Objetivos
- Agentes
- Alertas
- Infraestructura
- Productividad
- HDT
- Costos

---

## Workspace

Contiene:

- Missions
- Projects
- Assets
- Knowledge
- Agentes
- Infraestructura

---

## Projects

Cada proyecto muestra:

- Estado
- Roadmap
- Arquitectura
- Agentes
- Deploy
- Documentación
- Assets generados

---

## Agents

Cada agente posee:

- Estado
- Versión
- Salud
- Historial
- Métricas
- Costos
- Capacidades
- Dependencias

---

## Assets

Catálogo reutilizable.

- Componentes
- Templates
- Agentes
- Conectores
- SDKs
- Arquitecturas
- Benchmarks

---

## Knowledge

Base de conocimiento.

- ADR
- RFC
- Playbooks
- Research
- Lessons Learned

---

# Diseño Visual

Inspiración:

- Linear
- Vercel
- Raycast
- Cursor
- Stripe

No copiar interfaces.

---

# Stack Recomendado

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- Radix UI
- TanStack Query
- Zustand
- Framer Motion

---

# Componentes Base

- AppShell
- Sidebar
- TopBar
- Command Palette
- Cards
- Tables
- Activity Feed
- Timeline
- Metrics
- Dialogs
- Forms

Todos reutilizables.

---

# Reglas

- Ninguna lógica de negocio en el Frontend.
- Toda acción utiliza Capabilities del Core.
- Todo componente debe ser reutilizable.
- Toda pantalla debe responder al objetivo del usuario.

---

# Objetivo Final

Construir una experiencia premium donde humanos y agentes administren una empresa de software desde una única interfaz moderna, rápida y centrada en objetivos.
