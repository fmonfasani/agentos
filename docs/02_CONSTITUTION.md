# 02_CONSTITUTION.md

Version: 1.0
Status: FOUNDATION
Classification: IMMUTABLE

# Propósito

La Constitución define las reglas permanentes de AgentOS.
Toda decisión técnica, funcional o de producto deberá respetar este documento.

---

# Ley 1 — AgentOS optimiza tiempo humano

La métrica principal del sistema es el Human Development Time (HDT).

Toda funcionalidad deberá justificar cómo reduce el tiempo humano necesario para entregar valor.

---

# Ley 2 — Todo proyecto debe aumentar el patrimonio

Cada proyecto deberá producir Assets reutilizables.

Nunca desarrollar únicamente para un proyecto.

Siempre desarrollar para el ecosistema.

---

# Ley 3 — Todo es un Asset

Todo elemento con valor reutilizable debe convertirse en un Asset.

Ejemplos:
- Componentes
- Agentes
- Conectores
- Arquitecturas
- Documentación
- Tests
- Benchmarks
- Templates

---

# Ley 4 — Todo es un Actor

AgentOS no distingue entre humanos y no humanos.

Todo consumidor del sistema es un Actor.

Los permisos dependen de capacidades, no del tipo de Actor.

---

# Ley 5 — Headless First

Toda lógica de negocio pertenece al Core.

Las interfaces son únicamente clientes.

Interfaces oficiales:
- Web
- Desktop
- Mobile
- CLI
- API
- SDK

---

# Ley 6 — Capacidades antes que Interfaces

Toda funcionalidad deberá implementarse primero como Capability.

Luego podrá exponerse mediante cualquier interfaz.

---

# Ley 7 — Independencia Tecnológica

Ningún proveedor es parte del Core.

Los LLM, nubes, frameworks y bases de datos son adaptadores reemplazables.

---

# Ley 8 — Los LLM diseñan; los agentes ejecutan

Los modelos de IA deberán utilizarse para:

- investigación
- diseño
- planificación
- evolución

El trabajo repetitivo deberá transformarse progresivamente en agentes determinísticos.

---

# Ley 9 — Producción es inmutable

Un agente en Production no puede modificarse.

Toda mejora genera una nueva versión.

Ciclo de vida:

IDEA → DESIGN → DEV → QA → CERTIFIED → CANARY → PRODUCTION → DEPRECATED → ARCHIVED

---

# Ley 10 — Arquitectura Modular

Cada módulo tendrá una única responsabilidad.

Preferir múltiples repositorios especializados antes que un monolito.

---

# Ley 11 — Reutilización obligatoria

Antes de crear cualquier funcionalidad responder:

1. ¿Ya existe?
2. ¿Puede reutilizarse?
3. ¿Puede convertirse en Asset?

Si la respuesta es sí, no duplicar implementación.

---

# Ley 12 — Todo debe ser observable

Cada servicio y agente deberá exponer:

- Estado
- Métricas
- Logs
- Versiones
- Costos
- Salud

---

# Ley 13 — Seguridad por defecto

Todo componente deberá diseñarse con mínimo privilegio, autenticación, autorización y auditoría.

---

# Ley 14 — Documentación primero

Ninguna funcionalidad crítica deberá implementarse sin especificación.

La documentación es la fuente oficial de verdad.

---

# Ley 15 — El Core sobrevive

AgentOS debe seguir funcionando aunque cambien:

- Modelos de IA
- Interfaces
- Frameworks
- Proveedores Cloud
- Herramientas externas

El patrimonio y el Core son el verdadero producto.

---

# Criterio Supremo

Ante cualquier conflicto entre rapidez y arquitectura:

Se priorizará la arquitectura que aumente el patrimonio tecnológico y reduzca el Human Development Time en el largo plazo.
