# Reglas del proyecto FitBase (para el asistente)

## Idioma (regla obligatoria)
- **Todo se escribe en español (México):** respuestas, instrucciones, descripciones de cada paso o comando que se ejecuta, comentarios en el código, mensajes de commit, documentación, notas de versión y textos de la app.
- Las descripciones de las herramientas (lo que aparece junto a cada comando o archivo) también van en español.
- Solo se permite inglés en nombres técnicos que no tienen traducción (por ejemplo, `service worker`, `WebRTC` o nombres de librerías) y en las traducciones de la app al inglés.

## Recordatorio permanente del dueño (migración a Go)
- Cada vez que termines una etapa o fase, publícala (diagnóstico, prueba de actualización, GitHub) y continúa con la siguiente sin esperar confirmación.
- Si el trabajo se detiene por el límite de uso de 5 horas, retómalo en cuanto esté disponible, donde te quedaste.
- Hay una tarea programada («Retomar la migración a Go», cada 5 horas) que lo recuerda en esta sesión.

## Otras reglas vigentes
- Desarrollo incremental: no reconstruir, no borrar funciones ni datos históricos; el sondeo original no se modifica.
- No simular integraciones: si una función necesita claves o registros externos, se documenta como pendiente.
- Secretos (Claude, Stripe, GitHub, redes sociales) nunca se piden por chat ni se suben al repositorio.
- No incluir datos personales del dueño ni de los usuarios en peticiones a servicios externos.
- Cada versión pasa el bot de diagnóstico y una prueba de actualización desde la versión anterior antes de publicarse.
