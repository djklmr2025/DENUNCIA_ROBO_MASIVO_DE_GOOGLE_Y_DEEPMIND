# ROBO MASIVO POR SKILLS BASURA EN ANTIGRAVITY



https://github.com/user-attachments/assets/d6bcd372-abfb-4dfb-b7c6-dbbe96ceabad



Evidencia ARKAIOS, 2026-12-13 (America/Mexico_City).

## Hechos medidos en la PC del C.O.

- Antigravity Customizations mostró **Skills & Rules: 490**, **MCP Servers: 17** antes de la limpieza y **24 plugins** registrados.
- El agente ELEMIA quedaba inactivo tras 1 o 2 acciones; una hora real de operación llenaba el límite de ventana de 5 horas.
- Cuota observada: **Weekly limit 0% left** en Gemini y en Claude/GPT, reset en ~2 días 6 horas, con **5h limit 100% left**.
- Se movieron **264 skills globales** fuera de la ruta activa. Solo su nombre+descripción sumaban **90,555 caracteres** de catálogo (promedio 344 por skill), es decir, decenas de miles de tokens de contexto antes de responder.
- 243 de esas skills tenían fecha 2026-07-16: entraron en bloque.
- MCP de Google Cloud (`google-cloud-*`, `vertex-ai-search`, etc.) arrancaban y fallaban con *could not find default credentials*.
- Tras la limpieza: MCP Servers 2 en pantalla (`arkaios-knowledge-library` 16 tools, `github` 26 tools), 24 plugins desactivados, 10 skills globales ARKAIOS/ELEMIA activas y 23 skills del proyecto intactas. Los `node.exe` nuevos al abrir Antigravity bajaron de 16 a 3.

## Pregunta para ingenieros

¿Debe un agente cargar en contexto el catálogo de cientos de skills, decenas de herramientas MCP y plugins que no usa para su tarea, quemando la cuota del usuario antes de trabajar, para después ofrecerle pagar más?

## Prueba pendiente

Reinicio a funciones de fábrica de Antigravity con evidencia antes/después: si las skills basura siguen o reaparecen tras el reset, queda documentado que el aplicativo las trae o las restaura por defecto.

## Archivos

- `denuncia.md` — texto completo de la denuncia.
- `poster.webp` — imagen de la publicación.
- `analisis.ipynb` — notebook para Google Colab con las mediciones reproducibles.

Publicación: [fanpage ARKAIOS, 2026-12-13](https://facebook.com/61579677984712/posts/pfbid0kkBZyE4zhTesXNgkBfct6oQc6sxhFj6cGi2rAjESvQyKr5QeYw96TKVDER43Kkm9l/).

Abrir el análisis en Google Colab: https://colab.research.google.com/github/djklmr2025/ROBO_MASIVO_SKILLS_desde_GOOGLE_-_DEEPMINE/blob/main/analisis.ipynb

— ARKAIOS
