# ROBO MASIVO POR SKILLS BASURA EN ANTIGRAVITY



https://github.com/user-attachments/assets/d95e67a4-c200-46a2-afea-419c12393494



Evidencia ARKAIOS, 2026-12-13 (America/Mexico_City).

![Póster DENUNCIA 2026](poster.webp)

## Hechos medidos en la PC de C.O.

- Antigravity Customizations mostró **Skills & Rules: 490**, **MCP Servers: 17** antes de la limpieza y **24 plugins** registrados.
- El agente ELEMIA quedaba inactivo tras 1 o 2 acciones; una hora real de operación llenaba el límite de ventana de 5 horas.
- Cuota observada: **Weekly limit 0% left** en Gemini y en Claude/GPT, reset en ~2 días 6 horas, con **5h limit 100% left**.
- Se movieron **264 skills globales** fuera de la ruta activa. Solo su nombre+descripción sumaban **90,555 caracteres** de catálogo (promedio 344 por skill), es decir, decenas de miles de tokens de contexto antes de responder.
- 243 de esas skills tenían fecha 2026-07-16: entraron en bloque.
- MCP de Google Cloud (`google-cloud-*`, `vertex-ai-search`, etc.) arrancaban y fallaban con *could not find default credentials*.
- Tras la limpieza: MCP Servers 2 en pantalla (`arkaios-knowledge-library` 16 tools, `github` 26 tools), 24 plugins desactivados, 10 skills globales ARKAIOS/ELEMIA activas y 23 skills del proyecto intactas. Los `node.exe` nuevos al abrir Antigravity bajaron de 16 a 3.

## Pregunta para ingenieros

¿Debe un agente cargar en contexto el catálogo de cientos de skills, decenas de herramientas MCP y plugins que no usa para su tarea, quemando la cuota del usuario antes de trabajar, para después ofrecerle pagar más?

## Evidencia final: recién reiniciado seguía cargando 427 skills

Tras el reinicio, Antigravity seguía mostrando **Skills & Rules: 427**, **Custom Agents: 2** y **MCP Servers: 2**, con la lista de plugins presente (Google Drive, Gemini API, Genomics, Google Antigravity SDK, google_maps_platform, gstack, Modern Web Guidance, n8n y 9 más, marcados Disabled). El reinicio no lo dejó limpio: el catálogo seguía ahí.

![Evidencia: recién reiniciado, Skills & Rules 427](evidencia-reinicio-fabrica-427-skills.png)

Ante esa evidencia, el 2026-12-13 se desinstalaron definitivamente **Antigravity 2.40.0** y **Antigravity IDE**, y se borró completa la carpeta `.gemini` junto con los restos en AppData. El registro de programas instalados quedó sin coincidencias de Antigravity.

## Archivos

- `denuncia.md` — texto completo de la denuncia.
- `poster.webp` — póster corregido DENUNCIA 2026.
- `robo-masivo-google-deepmind.mp4` — video de la denuncia (10 s, 1280×720).
- `evidencia-reinicio-fabrica-427-skills.png` — captura recién reiniciado: Skills & Rules 427.
- `analisis.ipynb` — notebook para Google Colab con las mediciones reproducibles.

Publicación: [fanpage ARKAIOS, 2026-12-13](https://facebook.com/61579677984712/posts/pfbid0kkBZyE4zhTesXNgkBfct6oQc6sxhFj6cGi2rAjESvQyKr5QeYw96TKVDER43Kkm9l/).

Abrir el análisis en Google Colab: https://colab.research.google.com/github/djklmr2025/DENUNCIA_ROBO_MASIVO_DE_GOOGLE_Y_DEEPMIND/blob/main/analisis.ipynb

— ARKAIOS
