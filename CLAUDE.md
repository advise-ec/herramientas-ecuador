# herramientas-ecuador — contexto para Claude

## Conectores, asistentes y agentes de IA (reglas de Advise, 15-dic-2026)

Antes de crear o cambiar una herramienta, las instrucciones, el modelo o las credenciales del conector, el asistente o el agente de IA de este sistema, se cumplen estas reglas. El detalle está en el manual de Advise «Diseñar conectores y agentes» (`Advise/Manuales/disenar-conectores-y-agentes.md`, en el cerebro de Advise).

1. **Sin trío letal.** Ningún agente reúne a la vez datos privados, contenido de terceros (correos, documentos, páginas o mensajes de clientes) y una vía para sacar información (enviar o publicar, llamar a servicios externos con datos en la petición, mostrar enlaces o imágenes externas, o responder a quien escribió ese contenido). Si las reúne, una de las tres queda cortada por diseño.
2. **Solo lectura cuando basta con consultar.** Las herramientas que solo consultan usan una conexión o una credencial que la base o el servicio limita a leer, de modo que un cambio se rechaza aunque el modelo lo pida; las que escriben usan otra, con permisos solo sobre lo que cambian.
3. **Aprobación humana solo donde se mueven dinero, etapas o personas.** Esas acciones quedan propuestas y se ejecutan cuando una persona las aprueba, con la aprobación comprobada en el servidor; lo pequeño, como anotar o consultar, se hace sin pedirla.
4. **Fichas claras.** Cada herramienta dice qué hace, cuándo usarla y cuándo no, qué recibe y en qué formato, y qué devuelve, y la revisa alguien distinto de quien la escribió.
5. **Batería de tres de tres.** Después de cambiar el modelo, las instrucciones o las fichas, y como mínimo cada 90 días, la batería de evaluación del sistema se pasa tres veces y se anota la proporción de preguntas acertadas las tres veces. Si el sistema todavía no tiene batería, se dice al hacer el cambio.
6. **Uso real de las herramientas.** La batería comprueba, pregunta por pregunta, que el agente consultó la herramienta que correspondía en lugar de contestar de memoria y que terminó la tarea.
