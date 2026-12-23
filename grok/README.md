# Grok: el mismo asistente de dial-in, conectado a la máquina

Esta carpeta prepara Grok para que recomiende con las mismas reglas y los mismos datos que el skill de Claude Code.

| Pieza | Qué es |
|---|---|
| [`instructions.md`](instructions.md) | Instrucciones del asistente: equipo, herramientas, cómo analizar y recomendar, perfiles y pruebas en curso. |
| [`../ios/dial-in-project-context.md`](../ios/dial-in-project-context.md) | Base de conocimiento completa (todo el skill en un archivo). |
| Conector `/mcp` | MCP oficial de GLP (3.12.0 o posterior): shots con su perfil, curvas, cafés, notas, café y dosis de cada shot, y análisis del asistente. |

## Configuración en grok.com

1. **Conector.** Basta con el oficial de GLP: `https://<host>.ts.net/<clave>/mcp`. Si Grok no ve `bean_id`, `dose_g` y `analysis` en `annotate_shot`, desconecta y vuelve a conectar el conector para que relea la lista de herramientas.

   El conector `/extra/mcp` ([puente propio](../tools/glp-grok-bridge/)) ya no hace falta desde GLP 3.12.0. Lo único que añade es leer en vivo de la Gaggiuino las fases de un perfil y la lista de perfiles instalados.
2. **Proyecto.** Crea un proyecto (p. ej. "Gaggia dial-in"):
   - Pega `instructions.md` como instrucciones del proyecto.
   - Sube `ios/dial-in-project-context.md` como archivo de conocimiento.
   - Activa el conector de GLP en el proyecto.

   Si tu Grok no tiene proyectos, pega `instructions.md` en las instrucciones personalizadas y adjunta el archivo de conocimiento al empezar la conversación.
3. **Prueba.** Pregunta "analiza mi último shot". Grok debería llamar a `list_shots` y `get_shot`, y nombrar el perfil real.

## Mantenerlo alineado

Cuando cambie el skill (perfiles, reglas o pruebas en curso):

1. Actualiza `instructions.md` si cambian reglas, perfiles instalados o pruebas en curso.
2. Regenera `ios/dial-in-project-context.md` (SKILL.md sin la parte de GLP + archivos de referencia + `profiles/*.md`).
3. Vuelve a pegar las instrucciones y a subir el archivo en el proyecto de Grok.

Grok puede escribir en GLP (estrellas, notas, molienda, café, dosis y su análisis) porque el conector lo permite; las instrucciones le limitan a hacerlo solo cuando se lo pidas. No puede tocar perfiles ni ajustes de la máquina.
