# Sovra Agents

Agentes AI especializados para el equipo de Sovra. Cada agente resuelve una tarea repetitiva específica y se conecta con las herramientas del ecosistema (Jira, Slack, Google Workspace).

## Agentes disponibles

| Agente | Qué hace | Herramientas |
|--------|----------|-------------|
| [Backlog Agent](agents/backlog-agent.md) | Convierte ideas sueltas en tickets bien redactados en Jira PDI | Jira (Atlassian MCP) |

## Cómo usar

### Opción 1 — Desde el vault de Obsidian
Copia el archivo del agente a `vault/06 - agents/my-agents/` y úsalo con `spawn {nombre}` o `/agent {nombre}`.

### Opción 2 — Directo en Claude Code
Abre una sesión de Claude Code y pega las instrucciones del agente como contexto inicial.

## Requisitos

- **Claude Code** con acceso a MCPs configurados
- **Atlassian MCP** autenticado (para agentes que usan Jira):
  - Ejecutar `/mcp` → seleccionar "claude.ai Atlassian" → autenticar en el navegador
- **Proyecto PDI** en Jira con permisos de escritura

## Configuración de Jira

Los agentes que crean tickets usan estos datos:
- **Proyecto:** PDI (Descubrimientos)
- **Cloud ID:** `0ef81e12-634e-447c-84ba-18c4cf3ac3f8`
- **URL:** https://sovrahq.atlassian.net/jira/software/projects/PDI/boards/232

## Principio de diseño

Agentes individuales, extremadamente repetitivos en una tarea específica. Conectados por orquestación, no por un mega-agente que hace todo.

---

Sovra — Digital Identity Stack
