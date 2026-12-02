# Historias diarias · Fundación Ballet de Cúcuta

Historias de Instagram en @fundacionballetdecucuta a la 1:00 p. m. y a las 8:00 p. m. (hora de Colombia), y desde el 5 de diciembre de 2026
también a las 10:00 a. m. y 5:00 p. m. con la serie «¿Por qué elegirnos?» (60 historias, ids p01…p60),
publicada por una tarea programada de Claude Code con Composio.

- `cola.json`: el calendario (una entrada por fecha y hora: "10", "13", "17" o "20"; ninguna se repite).
  - `fuente: "repo"` → imagen de `img/` en este repositorio.
  - `fuente: "instagram"` → reel ya publicado en la cuenta (se toma su video con un enlace fresco ese día).
- `img/`: historias diseñadas (1080×1920).
- `video/`: las mismas historias convertidas en video de 15 s con música de ballet generada por código
  (tema de El Lago de los Cisnes de Tchaikovsky —dominio público— en arreglo propio, y valses/adagio de clase propios).
  Si un video falla, la tarea usa la imagen fija de `img/` como respaldo.

- `fuente: "pendiente"`: turno reservado (4 dic 2026, 5 p. m.: video de cierre de El Rey Ratón que envía la Fundación). La tarea no publica nada ahí hasta que se reemplace.
