# ESTADO — Autarka Oficina

Última actualización: 2026-12-20

## Hecho (visto funcionando por Adolfo)
- Node 22, Git y Claude Code instalados en Windows; sesión iniciada con plan Pro.
- Plugin Agent Office instalado; oficina 3D abierta en http://127.0.0.1:4777 en modo Live.
- Prueba con agentes backend y frontend: la oficina refleja la actividad.
- Equipo de Autarka (recepcion, comercial, marketing, web + Dirección con `/revision`) corrió el recorrido completo: Recepción abrió el caso de Laura, Marketing dejó 3 borradores, Dirección resumió lo que Adolfo debe aprobar.

## En curso
- Ficha del producto APROBADA por Adolfo (22 dic). Separa Oficina A (Autarka, en construcción) de Oficina B (cliente, después).
- Rediseño de marca/mensajes desde la ficha; lo anterior archivado en `archivo/`.

## Siguiente
1. Canales en orden: correo, WhatsApp, redes.
2. Estilo pixel art 2D y Recorrido (recordar demostración del cambio de estilo).
4. Pilotos con empresas de familiares.
5. Definir cómo se paga el consumo de IA de cada cliente (medir consumo real en pruebas).
2. Colores de la marca y traducción de la interfaz al español.
3. Memoria compartida (MCP) y skills por agente.
4. Arreglar JARVIS para Windows (`findClaude`, separador de PATH).
5. Versión para clientes.

## Pendiente a propósito
- Chat por agente dentro de la oficina y botón de aprobación.

## Notas
- Node 24 provoca el error "Assertion failed ... async.c" en los hooks; usar Node 22.
- El comando `/agent-office:office` no abre el navegador en Windows; abrir a mano la dirección.
