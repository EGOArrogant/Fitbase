# Reglas del proyecto FitBase (para el asistente)

## Idioma (regla obligatoria)
- **Todo se escribe en español (México):** respuestas, instrucciones, descripciones de cada paso o comando que se ejecuta, comentarios en el código, mensajes de commit, documentación, notas de versión y textos de la app.
- Las descripciones de las herramientas (lo que aparece junto a cada comando o archivo) también van en español.
- Solo se permite inglés en nombres técnicos que no tienen traducción (por ejemplo, `service worker`, `WebRTC` o nombres de librerías) y en las traducciones de la app al inglés.
- **Avances siempre en español y por escrito (regla del dueño, 6 de diciembre de 2026):**
  - Todos los datos, resultados y avances del trabajo se entregan al dueño en español.
  - Se registran en la bitácora `docs/21_BITACORA_AVANCES.md`, que se actualiza al terminar cada versión, análisis o decisión.
  - Al cerrar cada etapa se le da al dueño un resumen de lo hecho y de lo que sigue.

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
- En el repositorio solo se conserva el zip de la versión más reciente (`versiones/`, desde la 2.242.0 el **paquete compacto**) y los programas en `binarios/`. Al publicar una nueva versión se retira el zip anterior (decisión del dueño, 13 de diciembre de 2026). `FitBase-Instalador.exe` (unos 60 MB, en `binarios/`) se vuelve a subir solo cuando cambie el instalador o en versiones importantes, para no engordar el historial. Las Releases de GitHub no se pueden crear desde la sesión; `scripts/publicar_release.py` queda listo por si el dueño las habilita (28 de diciembre de 2026).
- El paquete del dueño solo lleva lo necesario para usar FitBase (sin Python ni archivos de desarrollo). Al actualizar, el servidor retira lo viejo con `retirar.txt` y deja solo 2 respaldos de código; nunca toca datos. La marca `.desarrollo` protege el equipo de trabajo.

## Decisiones del dueño (6 de diciembre de 2026)
- **Orden de trabajo:** primero terminar la migración a Go (resto de G7 y G8, retirar Python); después, la reestructuración total de la web con sesión (más intuitiva, simple y completa) se hace una sola vez y solo en Go. Mientras tanto se estudian los libros y se prepara el diseño para su aprobación.
- **IA:**
  - Se **elimina el chat Coach IA**.
  - Se **mantienen las fotos** de comida (para calcular macros) y las de máquinas.
  - Las **rutinas y las dietas sí las puede generar la IA**, pero a partir del sondeo inicial y siempre ceñidas a los criterios profesionales: diseño correcto de la rutina, distribución de macros, sintomatología y patologías, superseries, biseries, triseries y circuitos solo cuando se recomiendan, isometría, tensión muscular y el glosario de los documentos del dueño. Las reglas profesionales validan lo que proponga la IA.
- **Mejoras pedidas (después de G8):**
  - Elegir el músculo a desarrollar o al que se le da protagonismo en la rutina.
  - Registro de pesos completo también para avanzados.
  - Guías por nivel (principiante, intermedio y avanzado).
  - Subir una hoja con medidas.
  - Pausar un periodo (vacaciones, lesión, descanso).
  - Ilustraciones de ejercicios propias en dos posiciones (inicio y final, con transición), hechas con el modelo 3D de FitBase y con un estilo distinto al de IronFit.
  - **No** poner la lista de músculos en una columna lateral como IronFit.
- **Libros del dueño:** se estudian y se resumen en `docs/20_CONOCIMIENTO_PROFESIONAL.md` (fórmulas, criterios y citas). No se copian textos ni tablas completas a la app (derechos de autor) y no se suben al repositorio.
- **Al terminar** se le entrega al dueño la forma de abrir FitBase para revisar los cambios.
