# ESTADO — Autarka Oficina

Última actualización: 2026-12-20

## Hecho (visto funcionando por Adolfo)
- Node 22, Git y Claude Code instalados en Windows; sesión iniciada con plan Pro.
- Plugin Agent Office instalado; oficina 3D abierta en http://127.0.0.1:4777 en modo Live.
- Prueba con agentes backend y frontend: la oficina refleja la actividad.

## En curso
- Ninguno.

## Siguiente
1. Definir el equipo de Autarka (Dirección, Recepción, Comercial) en `.claude/agents/` o `.agent-office.json`.
2. Colores de la marca y traducción de la interfaz al español.
3. Memoria compartida (MCP) y skills por agente.
4. Arreglar JARVIS para Windows (`findClaude`, separador de PATH).
5. Versión para clientes.

## Pendiente a propósito
- Chat por agente dentro de la oficina y botón de aprobación.

## Notas
- Node 24 provoca el error "Assertion failed ... async.c" en los hooks; usar Node 22.
- El comando `/agent-office:office` no abre el navegador en Windows; abrir a mano la dirección.
