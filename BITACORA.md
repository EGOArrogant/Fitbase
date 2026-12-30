# Bitácora de avances de FitBase

Registro en español de todo lo hecho, decidido y pendiente. Se actualiza al terminar cada versión, análisis o decisión (regla del dueño). Lo más reciente va primero.

## 30 de diciembre de 2026: versión 2.294.0, «Cambiar» receta en Mi día, accesos en Inicio y ánimo en la ficha del entrenador
**«Cambiar» en cada comida de «Mi día»:**
- Cada comida tiene «Ver receta» y «Cambiar». «Cambiar» abre 3 o 4 opciones con sus kcal y proteína ya ajustadas a ese tiempo del plan. En desayuno y cena incluye una receta del otro tiempo marcada «de cena» o «de desayuno»; viene de la etiqueta «desayuno o cena» de la 2.293.0.
- **La receta elegida:**
  - reemplaza a la sugerida y queda marcada «elegida por ti»;
  - se recuerda solo por hoy; mañana vuelve la sugerencia del plan;
  - la primera opción del menú siempre es volver a la sugerida.
- El servidor solo acepta recetas compatibles con ese tiempo y con las alergias y la dieta del cliente; cualquier otra se rechaza.
- **El entrenador** ve en el día de su cliente la receta elegida, con la marca «elegida por el cliente», sin poder cambiarla.

**Accesos en Inicio:**
- Junto al botón principal («Empezar…» o «Registrar comida») hay un botón «Mi día».
- En la tarjeta del entrenamiento de hoy, «Registro rápido» queda al lado de «Empezar sesión».

**Ficha del entrenador, tarjeta nueva «Ánimo y descanso»:**
- Ánimo de los últimos 7 días con caras y el promedio.
- Si el ánimo estuvo bajo en 2 de los últimos 3 días, aparece un aviso amable: preguntarle cómo está y, si sigue así, sugerirle un profesional de salud mental (sin diagnosticar).
- Muestra cómo prefiere descansar y avisa si todavía no elige.
- Botón «Ver su día».

**Revisión de diseño:**
- Revisor: 0 hallazgos en /app, /mi-dia, /coach/cliente/2 y /coach/cliente/2/mi-dia, a 1280 y a 390 px.
- **A ojo, en las capturas:**
  - «Ver receta» y «Cambiar» no se veían como botones (blanco sobre blanco). Ahora tienen borde y fondo, y una flecha que indica si el menú está abierto;
  - la etiqueta de descanso de la ficha ocupaba dos renglones y se acortó.
- Comprobado en celular: el menú de opciones abierto y los botones de Inicio no se salen de la pantalla.

**Pruebas:** `qa/prueba_mi_dia.js` sube de 37 a **59** comprobaciones: el cambio de receta, el acceso de Inicio y lo que ve el entrenador.
- Todas las pruebas pasan sin fallas (navegación 464, máquinas 3D 1022). Diagnóstico: 30 pruebas, 0 fallas y 2 avisos. Paquete de 61.3 MB. La actualización desde la 2.293.0 y el actualizador de Go salen correctos.

**Fotos de platillos:**
- El dueño creó su cuenta gratuita y la clave se guardó en el formulario seguro.
- La clave funciona, pero hoy no tiene permiso para imágenes. El dueño debe activarlo en su cuenta (Keys → permisos → Image).
- El dueño activó el permiso de imágenes: el generador ya produce fotos realistas sin marca de agua. Se hicieron 4 de prueba (avena con frutos rojos, helado de plátano y cacao, pizza de coliflor y huevos con frijoles).
- En la de huevos salió un huevo estrellado en lugar de revueltos: cada foto se revisará contra su receta antes de entrar a la app.
- Todavía no se usa ninguna imagen en la app; se espera que el dueño apruebe el estilo.

## 30 de diciembre de 2026: versión 2.293.0, 22 recetas nuevas e intercambio entre desayuno y cena
**Pedido del dueño:** más recetas (proteína con frutos rojos, helados nutritivos, pizzas saludables) y comidas que sirvan de desayuno o de cena.

**22 recetas nuevas** (el catálogo pasa de 1,116 a 1,138):
- **Proteína con frutos rojos (8):** avena cremosa con proteína, frutos rojos y chía, overnight oats, hot cakes de avena y proteína con zarzamoras, pudín de chía con frambuesas, licuado post-entreno, smoothie bowl de arándanos, cottage con fresas y almendras, y yogur griego con frutos rojos y chía.
- **Helados nutritivos (7):** de plátano y cacao con proteína, de frutos rojos y yogur griego, paletas de yogur y fresa, de mango y proteína, de crema de cacahuate y plátano, sorbete de zarzamora y helado proteico de chocolate con requesón. Ninguno lleva azúcar añadida salvo una cucharadita de miel en algunos.
- **Pizzas saludables (7):** base de coliflor con pollo, tortilla integral con pavo y champiñones, pan pita con atún, pizza de desayuno de avena y claras, pizzetas de calabacita, margarita en pan pita integral y camarón en tortilla integral.
- Todas llevan medida casera, pasos y consejos, con ingredientes de la base de alimentos (fuentes USDA y SMAE). Las kcal y los macros se calculan solos. Ejemplo: la avena cremosa con proteína tiene 432 kcal y 39.6 g de proteína.
- Etiquetas nuevas para buscarlas: «frutos rojos», «helado nutritivo» y «pizza saludable».

**Intercambio entre desayuno y cena:**
- Las recetas con la etiqueta «desayuno o cena» (8 de las nuevas) salen como opción en los dos tiempos: en el plan del día, en el menú semanal y en «Mi día».
- Las demás siguen solo en su tiempo.
- Prueba interna nueva del servidor `recetas_intercambio_test.go`: comprueba los dos sentidos y que las recetas sin la etiqueta no se mezclen.

**Fotos realistas de los platillos (investigación, sin cambios en la app):**
- **Generador gratuito sin registro (Pollinations):**
  - funciona, pero pone una marca de agua «pollinations.ai» aunque se pida sin ella;
  - permite una imagen cada 45 segundos por red;
  - el realismo es medio; se le mostró al dueño una foto de prueba.
- **Openverse (fotos con licencia libre):** pide registro.
- **Wikimedia Commons:** responde, pero pocas fotos coinciden exactamente con cada platillo.
- **Hugging Face:** pide una clave para generar.
- **No se usó ninguna imagen en la app.** El dueño decide entre:
  1. crear una cuenta gratuita en el generador para quitar la marca y el límite;
  2. una clave de Hugging Face;
  3. dejar la app sin fotos por ahora.
- La clave se guardaría en el formulario seguro, nunca por chat.

Revisión de diseño: la ficha de receta nueva se revisó en celular. Muestra la etiqueta «desayuno o cena», los alérgenos, las medidas caseras, la preparación y los consejos.

**Pruebas**
- **La prueba de recetas detectó 2 errores, ya corregidos:**
  - un nombre repetido: ya existía «Avena proteica con frutos rojos» y la nueva se llama «Avena cremosa con proteína, frutos rojos y chía»;
  - el sorbete de zarzamora estaba marcado «vegano» pero lleva miel: se quitó la etiqueta.
- También se quitó «sin azúcar añadida» de las recetas que llevan miel.
- Después de corregir: recetas 231/0, Mi día 37/0, comer y menú sin fallas, y prueba interna del servidor correcta. El resto de las pruebas pasó sin fallas (navegación 464, máquinas 3D 1022).
- Diagnóstico: 30 pruebas, 0 fallas y 2 avisos. Paquete de 61.3 MB. La actualización desde la 2.292.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.292.0, registro rápido de la sesión en el celular
**Pedido del dueño** (diseño aprobado): algo fácil para registrar la sesión en el celular cuando uno está cansado entre series, sin aburrir.

**Pantalla nueva «Registro rápido»:** botón principal arriba en la sesión, o en `/sesion/rapido`.
- **Un toque por serie:**
  - la pantalla ya trae el peso que conviene cargar hoy según la progresión y las repeticiones mínimas del rango;
  - si hizo otra cosa, corrige con botones grandes (−2.5, +2.5, −1, +1);
  - dice cómo se sintió con 3 caras: fácil (RIR 3), justa (RIR 2) o al límite (RIR 0);
  - atajos: «Repetir» guarda otra serie igual, «Otra cosa» lleva a la sesión normal y «Saltar» pasa al siguiente ejercicio.
- **El descanso empieza solo:**
  - cronómetro en anillo con el tiempo de descanso de cada ejercicio, ±30 s y «Ya estoy listo»;
  - vibra 10 s antes de terminar, donde el celular lo permite;
  - muestra la serie que sigue con un consejo: si fue fácil, sube 2.5 kg; si llegó al límite antes de su rango, mantener o bajar;
  - un consejo corto de técnica y «Deshacer» por si se equivocó.
- **Al terminar:** resumen con series, kg totales y minutos, la lista por ejercicio y un botón al cardio y la vuelta a la calma de la sesión completa.
- **Pantalla encendida** con Wake Lock mientras registra, si el navegador lo permite.
- **Dictado por voz** solo en los celulares compatibles («47.5 por 5, justa»). El botón no aparece donde no funciona.
- **Mismo lugar que la sesión normal:** las series quedan en la misma tabla. La sesión normal, el progreso y el entrenador (actividad y ficha) las ven igual, y el día queda como entrenado.
- **Nuevo dato del servidor:** el peso sugerido de cada ejercicio (subir, mantener, bajar 5 %, primera vez o semana de descarga). Antes solo existía el último peso cargado.

**Revisión de diseño:**
- Revisor: 0 hallazgos en /sesion/rapido y /sesion, a 1280 y a 390 px.
- **A ojo, en las capturas:**
  - el peso grande no coincidía con la sugerencia (102.5 contra «sube a 107.5»). Ahora se precarga el sugerido;
  - «Serie 1 de 3» se partía junto a la sesión anterior. La sesión anterior va debajo y más corta;
  - había dos botones de regresar y quedó uno;
  - el consejo terminaba en punto y coma.
- Comprobado: al bajar hasta el final, la barra inferior del celular no tapa nada en registro rápido, Mi día, chat y sesión. La barra de avance del resumen llega al 100 %.

**Prueba nueva** `qa/prueba_registro_rapido.js`: **24/0**. Revisa:
- el botón en la sesión, el peso sugerido precargado, ± y un toque;
- que la serie se guarde con peso, repeticiones y RIR;
- el descanso automático, deshacer, la cara «fácil» con su +2.5 kg, «Ya estoy listo», «Repetir» y «Saltar»;
- el resumen con su botón, el día entrenado, que la sesión normal vea las series y las validaciones.

Archivos:
- `servidor_go/sesion_rapido.go`, `plantillas/sesion_rapido.html`, `static/js/rapido.js`, `static/css/rapido.css` y `modulos/sesion_rapido.py`;
- cambios en `entrenamiento.go` (peso sugerido), `main.go`, `vistas.go` y `plantillas/sesion.html`.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: registro rápido 24, Mi día 37, sesión completa 24, chat 27, navegación 464 y máquinas 3D 1022.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.291.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.291.0, «Mi día» con los horarios del cliente
**Pedido del dueño** (ejemplo aprobado): el día completo con los horarios del cliente. Incluye desayuno, colaciones, pre-entreno, movilidad, calentamiento, sesión, cardio, preparación para descansar, post-entreno, Zen y cena, adaptado con el sondeo y cuidando también lo emocional sin salir de lo legal.

**Pantalla nueva «Mi día»** (menú Tu día › Mi día). Arriba, tres contadores: comidas registradas, kcal de hoy y ejercicios hechos. Debajo, una línea de tiempo en orden de hora:
- **Al despertar:** movilidad de 3 minutos y agua.
- **Comidas del plan del día:** de 3 a 6 tiempos según su sondeo, con receta, kcal y proteína, y ✓ cuando ya está en el diario. La receta cambia cada día.
  - Una nota arriba recuerda que cualquier receta se puede cambiar por otra del mismo tiempo o de otro.
- **Pre-entreno:**
  - la comida que cae 45 min a 3 h antes de entrenar hace de pre-entreno; si no hay, se agrega uno 75 min antes;
  - si entrena al poco de despertar, va 10 min después de despertar y es algo ligero;
  - **sin cafeína** si quedan menos de 6 h entre el entrenamiento y la hora de dormir.
- **Entrenamiento (día que toca en su programa):** movilidad, calentamiento, sesión (con «Empezar» o «Continuar»), cardio final y vuelta a la calma. Sale de la sesión completa de la 2.290.0.
- **Día de descanso:** descanso activo con caminata y enlace a Zen.
- **Post-entreno:** si la cena cae hasta 2 h después de terminar, la cena es el post-entreno; si no, hay colación post-entreno cuando su reparto la tiene.
- **Zen**, 50 min antes de dormir, según lo que prefiere para descansar (yoga suave, meditación, respiración, movilidad, caminar o lectura). Si su estrés de los últimos días está alto, se lo dice.
- **Preparar el descanso** (30 min antes, con su meta de sueño) y **dormir**.

**Panel lateral:**
- **«Mis horarios»:**
  - despertar, desayuno, colación, comida, colación de la tarde, entreno, cena y dormir;
  - si no los ha ajustado, salen del sondeo (desayuno, comida y cena), de suplementación (hora de entrenar) y del registro de sueño;
  - se guardan en `perfil.mi_dia`; **el sondeo original no se modifica**.
- **«Para descansar prefiero»** (varias opciones).
- **«¿Cómo te sientes hoy?»:**
  - cinco caras;
  - se guarda en `registros.animo`, la misma del registro diario;
  - un consejo amable según la respuesta;
  - el aviso legal y la Línea de la Vida (800 911 2000) siempre a la vista.

**El entrenador lo ve:**
- botón «Mi día» en la ficha del cliente;
- abre el mismo día del cliente, sin poder editarlo, con sus horarios, su ánimo y su sesión;
- solo su entrenador puede abrirlo.

**Revisión de diseño:**
- **El revisor encontró:** una proteína con decimales de sobra («P 39.400000000000006 g») que además se salía del recuadro. Se redondea a un decimal.
- **A ojo, en las capturas:**
  - en «Mis horarios» las etiquetas quedaban encima de los campos y la hora no cabía. Ahora son dos columnas parejas;
  - en «Para descansar prefiero» y en «Tu cardio» de la sesión las casillas salían enormes por el estilo general de formularios. Ya se ven como las demás;
  - en celular un título se partía a media palabra («Enfrijolada / s»). La etiqueta de kcal va debajo del título;
  - la nota de cambiar recetas se repetía en cada comida. Ahora sale una sola vez;
  - las kcal llevan separador de miles.
- Resultado: 0 hallazgos en «Mi día» y en la vista del entrenador, a 1280 y a 390 px.

**Prueba nueva** `qa/prueba_mi_dia.js`: **37/0**. Revisa:
- día de entrenamiento con todas sus partes en orden, pre-entreno, cena post-entreno y sin cafeína;
- cambio de horarios (el entrenamiento se mueve, la colación pasa a pre-entreno, se quita el aviso de cafeína y el pre-entreno no cae antes de despertar);
- Zen según preferencia, ánimo guardado con consejo y aviso legal;
- día de descanso;
- la vista del entrenador y los permisos.

Archivos:
- `servidor_go/midia.go`, `plantillas/mi_dia.html` y `modulos/mi_dia.py` (solo declara las rutas);
- cambios en `main.go`, `vistas.go`, `coach_cliente.go`, `navegacion.py` y `static/css/app.css`.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: Mi día 37, sesión completa 24, chat 27, navegación 464 y máquinas 3D 1022.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.290.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.290.0, sesión completa con cardio final elegido para cada cliente
**Pedido del dueño:** toda rutina con movilidad, calentamiento, sesión y preparación del cuerpo para descansar. Al terminar las pesas, un cardio elegido según dolores, fracturas, dificultades, objetivo y tiempo.

**La sesión ahora tiene 5 fases**, con una franja arriba que lleva a cada una: Movilidad · Calentamiento · Pesas · Cardio · Vuelta a la calma.
- **Antes de las pesas:**
  - 3 ejercicios de movilidad elegidos por los músculos del día (cadera y tobillo en pierna; torácica y hombro en empuje; gato-vaca y colgarse en tirón), repartidos si el día mezcla grupos;
  - el calentamiento, con enlace al calentamiento completo.
- **Cardio final**, con enlace a la ficha del aparato (su animación 3D), minutos, intensidad, cómo hacerlo sin molestias, dos opciones más y «ⓘ Por qué este cardio».
  - **Molestias** (del sondeo y de «Tu cardio»):
    - rodilla: sin escaladora ni saltos;
    - espalda baja: sin remo;
    - hombro: sin remo ni golpes;
    - cadera: sin escaladora;
    - tobillo o pie: solo bicicleta;
    - muñeca: sin remo ni golpes.
  - **Fractura o cirugía reciente:** aviso de hacerlo solo con autorización del médico o fisioterapeuta.
  - **Condiciones:**
    - embarazo: moderado y sin saltos;
    - hipertensión: sin intervalos;
    - masa ósea baja: caminar y sin saltos;
    - diabetes: aviso de llevar algo dulce;
    - PAR-Q+ con «Sí»: moderado.
  - **Si caminar 10 minutos le cuesta:** empieza sentado, en bicicleta.
  - **Objetivo:**
    - perder grasa: 20 min moderados; intervalos opcionales solo si es intermedio o avanzado, sin molestias ni condiciones;
    - ganar músculo: 10 min suaves, para no frenar su progreso (Schumann 2022);
    - otros: 12 min moderados.
  - **Equipo:** en casa, caminata rápida, boxeo de sombra o saltos de tijera.
  - **Tiempo:** toda sesión cierra con cardio. Si no cabe en su duración, se acorta hasta un mínimo de 10 min y se le dice cuánto se alarga; si no tiene tiempo, se sugiere una caminata en otro momento del día.
- **Vuelta a la calma:** hasta 4 estiramientos suaves de lo que trabajó, respiración 4-6 durante 2 min y el botón «Terminé · recuperación».
- **«Tu cardio»** (plegable): molestias extra (tobillo, muñeca y las del sondeo), fractura o cirugía reciente, lo que no puede o no quiere hacer y lo que prefiere.
  - Se guarda en `perfil.cardio_pref`. **El sondeo original no se modifica.**
- **El entrenador lo ve:** la ficha del cliente tiene una tarjeta «Cardio y molestias» con:
  - el cardio que le toca;
  - las molestias que reportó;
  - fractura;
  - lo que evita y lo que prefiere;
  - el porqué.
- Fuentes de los criterios: ACSM, Guidelines for Exercise Testing and Prescription, 11.ª ed. (2021); Schumann et al., Sports Med 2022;52:601-612. Se presenta como recomendación educativa que no sustituye la valoración médica.

**Revisión de diseño:**
- En celular, «Movilidad» y «Calentamiento» no cabían en la franja de fases y se encimaban. En celular ahora dicen Calentar y Calma.
- El revisor tiene una regla nueva: **texto que se sale del recuadro que lo contiene**. Se comprobó que detecta el caso viejo.
- Con esa regla, en toda la app apareció un error más: «Descanso» se salía 10 px de la celda del día en el calendario de Inicio. Se corrigió.
- La ficha del entrenador decía 20 min cuando al cliente se le acortaba a 10. Ahora dice «hasta N min» y aclara que se acorta.
- Resultado: 0 hallazgos en toda la app.

**Prueba nueva** `qa/prueba_sesion_completa.js`: **24/0**. Revisa:
- 5 fases, movilidad y vuelta a la calma;
- rodilla, espalda, tobillo, fractura;
- ganar músculo, en casa, embarazo;
- el formulario «Tu cardio» (guarda y cambia el cardio, sin tocar el sondeo) y la ficha del entrenador.

Archivos:
- `servidor_go/sesion_fases.go` (nuevo);
- cambios en `sesion_resumen.go`, `entrenamiento.go`, `coach_cliente.go`, `plantillas/sesion.html`, `plantillas/coach_cliente.html`, `static/css/app.css` y `qa/revisor_diseno.js`.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: sesión completa 24, chat 27, navegación 464 y máquinas 3D 1022.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.289.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.289.0, chat entre entrenador y cliente con videollamada inmediata
**Pedido del dueño:** chat de entrenador a cliente y videollamadas que funcionen. Además, que el entrenador vea todo lo del cliente.

**Lo que ya existía:**
- Videollamada 1 a 1 desde la Agenda, con WebRTC. FitBase solo conecta a los dos y el audio y el video van directo entre ellos.
- Tiene un chat durante la llamada.

**Lo que faltaba:**
- Una conversación de ida y vuelta.
- Antes, el entrenador mandaba avisos o comentarios y el cliente respondía desde «Mi equipo».

**Chat nuevo** (menú Tu día › Chat):
- **Cliente:** entra directo a la conversación con su entrenador.
- **Entrenador:** ve la lista de sus clientes, ordenada por el último mensaje, con la vista previa y el número de mensajes sin leer.
- **Funcionamiento:**
  - los mensajes llegan sin recargar: se piden cada 3 segundos, o cada 15 si la pestaña está en segundo plano;
  - ✓ enviado y ✓✓ leído;
  - Enter envía y Shift+Enter hace un renglón nuevo;
  - el otro recibe **un solo aviso** en la campana mientras tenga mensajes sin leer de esa persona, y al abrir la conversación el aviso se marca leído.
- **«Videollamada ahora»:**
  - crea una cita de video confirmada que empieza en ese momento, con la misma sala de la Agenda;
  - lleva al que la pidió a la sala, y el otro ve en el chat el botón «Entrar a la videollamada» y recibe un aviso.
- **Accesos:**
  - botón «Chat» como acción principal en la ficha del cliente que ve el entrenador;
  - en el inicio del cliente, «Mensaje de tu entrenador» muestra el último mensaje del chat, y «Responder» abre la conversación.
- **Permisos:** solo el cliente y su entrenador (usuarios.coach_id) ven la conversación. Cualquier otra persona recibe «no encontrado», también en la ruta de mensajes nuevos.
- **Datos:** tabla nueva `chat_mensajes`. Se crea sola en las instalaciones existentes, sin tocar otros datos.
- **Sin servicios externos ni costos:** todo pasa por el servidor de FitBase.

**Videollamada en redes difíciles:** en algunas redes corporativas o de ciertas compañías de celular hace falta un servidor de relevo (TURN). FitBase ya acepta uno configurado, pero instalarlo o contratarlo queda **pendiente del dueño**; no se simula.

**Revisión de diseño:**
- En celular el nombre del entrenador se cortaba junto a «Videollamada ahora». Ahora el botón dice «Video» con un ícono de cámara.
- Los nombres de los clientes y las vistas previas se leen en hasta dos renglones.
- Se dejó espacio para que el botón «+» de la barra inferior no tape la caja de escribir.
- El revisor ahora solo mide la parte visible del texto en elementos que recortan lo que sobra.
- Resultado: 0 hallazgos en /chat y en la conversación, a 1280 y a 390 px, como cliente y como entrenador.

**Prueba nueva** `qa/prueba_chat.js`: **27/0**. Revisa:
- envío y recepción sin recargar, guardado en la base y un solo aviso;
- contador de sin leer y marcas de leído en los dos lados;
- botón Chat en la ficha y «Responder» del inicio;
- videollamada ahora (cita confirmada, sala para los dos);
- permisos y que no haya errores de JavaScript.

Archivos:
- `servidor_go/chat.go`, `plantillas/chat.html` y `static/js/chat.js`;
- cambios en `main.go`, `vistas.go`, `coach_cliente.go`, `hoy.go`, `dashboard.html`, `static/css/app.css`, `db.py`, `navegacion.py` y `modulos/chat.py` (solo declara las rutas).

**Siguiente:** que el entrenador vea en la ficha del cliente cada función nueva («Mi día», cardio, ánimo), conforme se vayan construyendo.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas, con la nueva del chat (27/0), navegación 464 y máquinas 3D 1022.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.288.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.288.0, revisión de diseño de toda la app
**Revisor de diseño** (`qa/revisor_diseno.js`, ya en el repositorio)
- Recorre todas las pantallas del buscador como cliente y como entrenador, a 1280 px (computadora) y a 390 px (celular). Busca:
  - páginas que se desbordan a los lados;
  - elementos que se salen de su tarjeta, celda o botón;
  - textos recortados con «…»;
  - textos encimados con otros textos o campos;
  - elementos fuera de la ventana.
- **Primera pasada:** 19 combinaciones de pantalla y ancho con hallazgos; las demás salieron limpias.

**Errores reales corregidos:**
- **Menú semanal:** en la lista de compras, la casilla quedaba encima del texto («jitomate, cala☐, espinaca»). Otra regla le quitaba su posición fija. Ahora tiene su propia columna a la derecha, centrada.
- **Panel del entrenador, en celular:** el motivo «PAR-Q+ con respuesta «Sí»…» se cortaba en seco y quedaba tapado por el botón «Escribir». En un contenedor flexible el «…» no se dibuja. Ahora parte en renglones y se lee completo.
- **Sesión, en celular:** «Elevaciones laterales con mancuernas» se cortaba con «…». Ahora el nombre se lee en hasta dos renglones.

**Falsas alarmas descartadas** (el revisor ya no las cuenta):
- textos solo para lectores de pantalla («Buscar», «pendiente»);
- campos de texto, como el enlace de invitación, que por naturaleza se desplazan;
- títulos de recetas recortados a propósito a dos renglones;
- tarjetas de Alimentos y Recetas fuera de la vista: usan `content-visibility:auto`, el navegador no las dibuja y sus medidas son provisionales. El revisor ahora las obliga a dibujarse antes de medir.

**Resultado:** segunda pasada completa con **0 hallazgos** en todas las pantallas, en computadora y en celular. Las capturas de las tres correcciones se revisaron a ojo.

Archivos: `static/css/escritorio.css` y `qa/revisor_diseno.js`.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.287.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: pedidos nuevos del dueño y ejemplos de diseño
**Pedidos (en orden de llegada):**
1. **Revisar errores de diseño en cada cambio:** nombres bien puestos, nada fuera de su cuadro.
   - Se creó un revisor automático que busca desbordes, elementos fuera de su cuadro, textos recortados y textos encimados. Se usa desde la 2.287.0.
2. **Toda rutina con su estructura completa:**
   - movilidad, calentamiento, sesión y vuelta a la calma;
   - recomendaciones para preparar el cuerpo y para el final del día (meditación, movilidad, sueño);
   - todo según el sondeo y las preferencias del cliente, para el progreso físico, alimenticio, emocional y psicológico;
   - siempre como recomendación educativa, sin diagnóstico, y sugiriendo consultar a un profesional.
3. **«Mi día» con los horarios del cliente:** desayuno, colaciones, pre-entreno, movilidad, calentamiento, sesión, descanso del cuerpo, post-entreno, Zen y cena. Debe registrar y adaptar la nutrición y la rutina.
4. **Más recetas:** proteína con frutos rojos, helados nutritivos y pizzas saludables. También comidas que sirvan para el desayuno y viceversa.
5. **Fotos realistas de los platillos,** no minimalistas.
   - El dueño autoriza un generador de imágenes.
   - Pendiente: falta un servicio gratuito o una clave. La clave la crea el dueño y se guarda en el formulario seguro; nunca por chat.
6. **Registro rápido de la sesión en el celular:** fácil cuando uno está cansado entre series, sin aburrir.

**Ejemplos de diseño entregados al dueño para su aprobación** (todavía no están en la app):
- **«Mi día»** en computadora y en celular, con una clienta ficticia. Lleva:
  - una línea de tiempo con sus horarios;
  - el pre-entreno que evita la cafeína si quedan menos de 6 horas para dormir;
  - la movilidad elegida según los músculos del día y el calentamiento RAMP con series de aproximación;
  - la vuelta a la calma, la cena como post-entreno, Zen según el sondeo y la preparación del descanso;
  - el panel «Mis horarios» y «Para descansar prefiero»;
  - «¿Cómo te sientes hoy?» con un aviso legal y la Línea de la Vida (800 911 2000).
- **Registro rápido en celular** (3 pantallas):
  1. Un toque por serie, con el peso y las repeticiones sugeridos, ± grandes y 3 caras para el RIR.
  2. Descanso automático con la siguiente serie y un consejo.
  3. Resumen con récord y botón directo a la vuelta a la calma.
- Los dos pasaron el revisor de diseño. Se corrigieron:
  - un número partido en celular;
  - «Serie 2 de 3» partido por la sugerencia;
  - un atajo en dos renglones;
  - una promesa que una app web no puede cumplir: el cronómetro en la pantalla bloqueada. Se cambió por mantener la pantalla encendida.

## 30 de diciembre de 2026: versión 2.287.0, la tabla de Mi programa cabe completa en computadora
**Problema:** en computadora, a 1280 px y con la columna lateral, la tabla de cada día vive en un espacio de 541 px pero medía de 854 a 889 px.
- Las columnas Reps máx, RIR, Descanso y los botones quedaban fuera de la vista y había que desplazar la tabla de lado.
- Cada columna numérica ocupaba 92 px para un número de 1 a 3 cifras.

**Solución:** cuando el espacio de la tabla mide menos de 700 px, cada ejercicio queda en una fila compacta.
- La fila lleva el nombre con su grupo muscular abajo, los cinco campos de 50 px y los botones de quitar y «Cambiar». Los encabezados van arriba.
- Se usa una consulta de contenedor: se decide por el ancho real de la tabla, no por el de la pantalla. Con una pantalla más ancha, donde la tabla sí cabe, se ve igual que antes.
- «Cambiar» se abre como una ventanita sobre la fila, sin empujar el resto.
- El celular conserva su diseño de tarjetas.

**Probado y descartado:** usar en computadora el diseño de tarjetas del celular. Todo cabía, pero la página crecía de unos 5,000 a 9,780 px.

**Comprobado:**
- A 1280 px las 4 tablas miden lo mismo que su espacio (541 px). La página mide 5,521 px y todos los campos quedan a la vista.
- A 390 px (celular) siguen las tarjetas de 3 columnas, sin desbordar.
- En el navegador: el menú «Cambiar» se ve, «Quitar» deja 27 de 28 filas y «Sustituir» cambia el ejercicio.
- Las miniaturas que parecían vacías en las capturas sí cargan: lo hacen al bajar la página. Las 28 cargan.

**Revisión de diseño (pedida por el dueño: nombres bien puestos, nada fuera de su cuadro):**
- Se escribió un revisor automático de diseño. Busca:
  - páginas que se desbordan a los lados;
  - elementos que se salen de su tarjeta, celda o botón;
  - textos recortados con «…»;
  - textos encimados con otros textos o campos;
  - elementos fuera de la ventana.
- En la fila compacta encontró **13 nombres de ejercicio encimados con el primer campo**. La causa era una regla de `escritorio.css` que obligaba a la primera columna a medir 230 px. Se corrigió: los nombres largos parten en renglones dentro de su columna.
- También se arregló:
  - «Reps mín», «Reps máx» y «Descanso (s)» se veían pegados o partidos a media palabra; ahora van en dos renglones completos;
  - la primera letra de «Ejercicio» quedaba tapada por la sombra de desplazamiento.
- **Resultado:** 0 hallazgos en Mi programa a 1280 px y a 390 px. Entrenar 29/0 y navegación 464/0 después de estos ajustes.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- La actualización desde la 2.286.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.286.0, hueco en Mi programa, fuentes plegadas en Zen y más cifras al día
Sigue la revisión de menos texto y equilibrio visual. Se tomaron capturas de página completa de Mitos, Zen, Hábitos, Mi programa y Evaluación.

**Mi programa: hueco de 900 px corregido**
- Entre «Guardar cambios» y «Agregar ejercicio» había un espacio en blanco de unos 900 píxeles.
- **Causa:** cada ejercicio tiene dos formularios ocultos (quitar y sustituir). La columna separa a sus elementos con 16 px, y con 28 ejercicios esos 56 formularios vacíos sumaban el hueco.
- Ahora van todos en un solo contenedor oculto. La página baja de 5,895 a 4,999 píxeles de alto.
- **Comprobado en el navegador:**
  - «Quitar» deja 27 de 28 filas.
  - «Sustituir» cambia «Remo con barra» por el sustituto elegido.
  - La prueba de Entrenar pasa: 29/0.

**Zen:** el aviso de seguridad («Muévete sin dolor…») sigue a la vista. La lista de fuentes, que ocupaba un párrafo largo al final, va plegada en «Fuentes». La página baja de 630 a 492 palabras.

**Cifras al día:**
- La bienvenida de Entrenar decía «más de 300 ejercicios animados»; ahora dice «más de 700».
- La Guía decía «Más de 200 artículos»; hay 1,237 y ahora dice «Más de 1,000». También se cambió en inglés y francés.

**Probado y descartado:**
- Plegar el checklist de 16 reglas en Hábitos dejaba la columna derecha muy corta junto al formulario: quedaba peor que antes. Se dejó abierto, como estaba.
- Mitos y Evaluación se quedan igual. En Mitos el texto es el contenido mismo, y Evaluación es un formulario de campos parejos.

Archivos: `servidor_go/plantillas/programa.html`, `zen.html`, `servidor_go/intro.go`, `guia.py`, `idiomas/en.json`, `idiomas/fr.json` y `static/css/app.css`.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.285.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.285.0, menos texto en Suplementación y Planes, y cifras al día
**Medición de todas las pantallas** (herramienta nueva `qa/medir_texto.js`)
- Mide las 72 rutas del buscador como cliente y como entrenador: palabras visibles, párrafos largos y altura.
- **Primera medición engañosa:** Dieta (12,366 palabras) y Diario (9,896) parecían las pantallas con más texto. En realidad eran las opciones de las listas desplegables de alimentos, que no se ven hasta abrirlas. Se corrigió la medición para no contarlas: las dos quedan en unas 550 palabras.
- Con la medición corregida, las que más texto tienen son la Guía de uso (1,073) y Artículos (1,070), que por su contenido lo llevan. Siguen Planes (862) y Mi suplementación (814).

**Mi suplementación:** de 814 a 665 palabras.
- El aviso de las casillas («Leí las advertencias…») se repetía completo en cada tarjeta. Ahora se dice una vez arriba de las recomendaciones, y cada casilla dice solo «Leí las advertencias». El texto completo sigue al pasar el cursor.
- El párrafo de detalle de cada suplemento va plegado en «Más detalles».
- Las advertencias de seguridad de cada suplemento siguen a la vista. El encabezado y el aviso general se acortaron sin quitar lo esencial (no es prescripción y a quién consultar).

**Planes:** de 862 a 547 palabras y de 3,892 a 2,335 píxeles de alto.
- La comparación detallada (32 filas) queda plegada en «Comparación detallada · Ver función por función». Arriba quedan las tarjetas de cada plan y «¿En qué se diferencian?».

**Cifras desactualizadas corregidas:**
- Planes y la Guía decían «150 ejercicios» y «312 recetas». Hoy hay 702 ejercicios y 1,116 recetas.
- Ahora dicen «más de 700 ejercicios» y «más de 1,100 recetas», en español, inglés y francés. Se usan cifras redondas para que el texto no quede viejo con cada ejercicio nuevo.
- Archivos: `app.py`, `guia.py`, `servidor_go/guia.go`, `idiomas/en.json` e `idiomas/fr.json`.

Archivos de pantalla: `servidor_go/plantillas/suplementacion.html`, `planes.html` y `static/css/app.css`.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.284.0 y el actualizador de Go salen correctos.

## 30 de diciembre de 2026: versión 2.284.0, brazos de palanca en 4 máquinas
**Por qué:** es la tarea abierta de las máquinas de palanca. Revisé los 16 ejercicios de máquina o Smith sin modelo 3D propio.
- **Los 8 de Smith ya estaban bien.** En sus videos se ve la Smith detallada y la barra va en las manos.
  - La hoja de revisión rápida no carga la máquina y hacía parecer que la barra quedaba en el piso. No era un error de la app.
- **En 4 de máquina las manos se movían sin nada que las sostuviera.** Ahora tienen brazo de palanca con agarradera, que gira en su eje y acompaña a la mano.
  - Tomé las medidas del codo, la mano y el hombro de la figura para poner cada eje donde lo pone la máquina real.
  - **Curl predicador en máquina:** eje junto al codo, a su altura. Tiene patrón propio, para no cambiar el curl predicador con barra ni el de mancuernas.
  - **Extensión de tríceps en máquina:** eje junto al codo.
  - **Pull-over en máquina:** eje a la altura del hombro; los brazos suben por encima de la cabeza y bajan al frente.
  - **Fondos en máquina (sentado):** brazos cortos a los lados del asiento, con el eje a la altura de la cadera.
    - El primer intento, con el eje abajo al frente, hacía que las barras parecieran bastones junto a las piernas y se descartó.
- Los 4, y el curl predicador con barra, pasan la medición de técnica y se volvieron a grabar.
- Siguen con accesorios genéricos, porque su forma sí corresponde: rotación de tronco, sentadilla sissy, press acostado y peso muerto rumano de palanca.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.283.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.283.0, revisión de accesorios en los ejercicios ya publicados
**Revisión** (pendiente anotado en la 2.247.0: ejercicios sin su accesorio)
- Revisé en hojas de cuadros los 46 ejercicios con banda, bosu, silla, pared o cuerda.
- **Ya estaban bien:**
  - paredes, cuerda para saltar, balón del lanzamiento a la pared y cajón de la lagartija inclinada;
  - bosu (lagartija, plancha, sentadilla y equilibrio);
  - bandas de manos a pies, de rodillas y de tobillos, y bandas ancladas a un poste.
- **Dos ejercicios no tenían banda** y se movían en el aire. Se corrigieron:
  - **Press de pecho con banda:** las bandas salen de dos postes detrás de la persona, por fuera de los hombros, y pasan junto a la axila.
    - El primer intento con un solo poste al centro hacía que la banda atravesara el pecho.
    - Tiene patrón propio, para no cambiar el «Pase de pecho con balón», que usa el mismo movimiento.
  - **Rotación externa de hombro con banda:** la banda va entre las dos manos, con los codos a 90°.
- Los dos pasan la medición de técnica, igual que el pase de pecho con balón, y se volvieron a grabar.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.282.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.282.0, tanda 35 (eversión de tobillo)
**Ejercicio nuevo** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Eversión de tobillo con banda:** sentado con la pierna estirada y la banda alrededor del pie, anclada hacia adentro; la planta gira hacia afuera sin mover la rodilla.
  - **La figura no tenía este movimiento.** Se agregó un giro nuevo del pie sobre su eje largo («ev»), solo en la figura realista.
  - Toda pose lleva ahora ese valor en cero, así que los demás ejercicios no cambian. La sentadilla con barra y los círculos de tobillo se volvieron a medir y siguen pasando.
  - **Comprobado en el video ampliado:** sin eversión la planta mira al frente; con eversión el pie rota sobre su eje largo y la planta se orienta hacia afuera.
  - El ángulo quedó en 30°, un poco por arriba del rango típico (15° a 25°), para que se note en la animación. La cámara va cerca del pie.
- Pasa la medición de técnica y la revisión de cuadros.
- **Cobertura:** 707 de 711 nombres (99 %); faltan 4.
  - Cambio de cadera 90-90 y balanceo de rana: intentados varias veces.
  - Sentadilla hack inversa y press Smith a una mano de lado: necesitan girar la figura sobre el eje vertical.
- El catálogo llega a 702 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.3 MB. La actualización desde la 2.281.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.281.0, tanda 34 (salto largo con regreso caminando)
**Ejercicio nuevo** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Salto largo:**
  - contramovimiento con los brazos atrás;
  - despegue con el cuerpo inclinado y los brazos lanzados al frente;
  - vuelo con las rodillas al frente;
  - caída en cuclilla a 1.05 m;
  - de pie y regreso caminando hacia atrás.
  - El regreso hace que el ciclo cierre sin que la figura brinque de vuelta a su lugar. Era el motivo por el que no se había hecho.
  - **Primer intento:**
    - en el contramovimiento los pies se hundían de 3 a 5 cm y se deslizaban 8 cm;
    - en el despegue los pies se despegaban antes de tiempo;
    - al ponerse de pie se deslizaban 8 cm.
  - **Medido después de ajustar:**
    - los pies quedan en su lugar en el contramovimiento y se despegan justo al saltar;
    - en el vuelo suben a 55 cm;
    - la caída y la llegada coinciden a 1.05 m;
    - en cada paso hacia atrás el pie que se mueve se levanta de 13 a 24 cm.
- Pasa la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 706 de 711 nombres (99 %); faltan 5. El catálogo llega a 701 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.2 MB. La actualización desde la 2.280.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.280.0, tanda 33 (lagartija pliométrica con kettlebell)
**Ejercicio nuevo** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Lagartija pliométrica con kettlebell:** una mano en el asa de la pesa rusa, fija en el piso, y la otra en el piso. De un impulso, el cuerpo pasa de lado sobre la pesa y cae con la otra mano en el asa.
  - **Visor:** ahora acepta pesas rusas fijas en el piso, que no se mueven con la mano y llevan el color de pesa en el estilo de catálogo.
  - **Ajustes medidos:**
    - al principio la mano quedaba en el piso detrás de la pesa;
    - inclinar solo el cuerpo hacia la pesa exigía rodar el tronco unos 40° y levantaba un pie;
    - la combinación final es el cuerpo inclinado 14°, el codo del lado de la pesa doblado 64° y la pierna del lado alto acercada al centro.
  - **Medido:** la mano queda sobre el asa a 25 cm y a 6 cm del centro, la otra en el piso y los pies a 4 cm de diferencia. Los dos lados son espejo.
  - Tiene ritmo propio de ejercicio explosivo.
  - Un valor negativo mal sustituido («--8») lo detectó la revisión de sintaxis antes de compilar.
- Pasa la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 705 de 711 nombres (99 %); faltan 6. El catálogo llega a 700 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.2 MB. La actualización desde la 2.279.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.279.0, tanda 32 (lagartija inclinada con caída)
**Ejercicio nuevo** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Lagartija inclinada con caída (depth push-up):** arriba con las manos abiertas sobre dos cajones bajos; empuja, cae con las manos en el piso entre los cajones, baja el pecho y sube de un impulso de regreso a los cajones. Los pies quedan apoyados.
  - **Primer intento:** un solo cajón al centro. Al bajar, el pecho habría chocado con él, así que se cambió por dos cajones a los lados.
  - **Medido:**
    - arriba, las manos quedan sobre la tapa de los cajones (28 cm);
    - en el vuelo suben 16 cm más;
    - abajo caen al piso a 18 cm del borde de los cajones y el pecho baja a 32 cm;
    - al bajar y al subir, la mano pasa por fuera del borde interior.
  - Tiene ritmo propio de ejercicio explosivo.
- Pasa la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 704 de 711 nombres (99 %); faltan 7. El catálogo llega a 699 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.2 MB. La actualización desde la 2.278.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.278.0, tanda 31 (remo Meadows y burpee en TRX)
**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Remo Meadows** (recuperado; se había dejado fuera en la 2.265.0 porque el extremo de la barra chocaba con la pierna de adelante).
  - Ahora la persona queda de costado a la barra: el anclaje está a la derecha y el disco queda entre la mano y el anclaje, por fuera y lejos de la pierna.
  - El pie izquierdo va adelante y el antebrazo izquierdo descansa sobre el muslo; la mano derecha rema el extremo de la barra.
  - En el primer intento el pie de adelante flotaba 27 cm. Con la cadera y la rodilla de adelante a 30° y la pierna de atrás a −15°, los dos pies quedan en el piso.
  - La cámara va en diagonal para que se vean la inclinación y la postura escalonada.
- **Burpee en TRX:** el pie derecho en la correa, cuclilla con las manos al piso, salto a la plancha con los dos pies suspendidos y regreso.
  - Medido: la cuclilla adelantaba el pie de apoyo 25 cm, y al saltar atrás ese pie barría el piso.
  - Se agregaron una media cuclilla y una fase de salto. El pie de apoyo queda en su lugar (8 a 14 cm de altura del tobillo), pasa por el aire a 23-54 cm al saltar, y las manos llegan al piso.
- **Balanceo de rana:** se intentó otra vez y se dejó fuera. Con el apoyo sobre antebrazos, la altura del cuerpo se reacomoda y las muñecas atraviesan el piso hasta 15 cm.
- Los 2 pasan la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 703 de 711 nombres (99 %); faltan 8. El catálogo llega a 698 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.1 MB. La actualización desde la 2.277.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: resumen de la etapa «ampliación del catálogo con los nombres de MoveKit» (2.259.0 a 2.277.0)
**Lo hecho**
- El catálogo pasó de 481 a **696 ejercicios**, todos animados con la figura realista y con la técnica medida.
- De los 711 nombres de la lista pública de MoveKit hay **701 cubiertos (99 %)**. Solo se tomó el nombre; la ficha, la técnica y la pose son propias.
- **Recursos nuevos del visor:**
  - palancas que siguen la mano, para la bicicleta de aire y las máquinas de palanca;
  - cajas giradas de lado;
  - mancuerna sobre el empeine;
  - manijas y agarre corto;
  - zancada caminando en el lugar;
  - fondos en la máquina asistida;
  - hip thrust en su máquina.
- **Correcciones a ejercicios ya publicados:**
  - giro de las mancuernas en 97 ejercicios;
  - ritmo de 20 cíclicos y explosivos;
  - agua translúcida en natación;
  - carrera de verdad en «Correr».

**Lo que falta (10 nombres, los más difíciles)**
- Sin resolver después de varios intentos:
  - **cambio de cadera 90-90:** la transición barre los pies o la IK no baja las rodillas;
  - **balanceo de rana:** el apoyo sobre antebrazos reacomoda la altura y las muñecas atraviesan el piso; se intentó en la 2.264.0 y en la 2.278.0;
  - **remo Meadows:** el extremo de la barra choca con la pierna.
- Necesitan girar la figura sobre el eje vertical, algo que el visor no hace hoy: sentadilla hack inversa y press Smith a una mano de lado.
- Otros pendientes:
  - burpee en TRX;
  - salto largo y depth jump desde lagartija inclinada, que piden desplazamiento;
  - lagartija pliométrica con kettlebell, que pide cambiar de mano en el aire;
  - eversión de tobillo, que el modelo no tiene como movimiento.

**Lo que sigue**
- Intentar los 10 que faltan cuando haya una forma correcta de mostrarlos; si no se logra, se quedan fuera, como dice la regla de técnica.
- Volver a las tareas abiertas: máquinas de palanca (ya hay palancas en el visor) y menos texto con más equilibrio visual en la app.

## 29 de diciembre de 2026: versión 2.277.0, tanda 30 (hip thrust en figura cuatro, recuperado)
**Ejercicio nuevo** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Hip thrust en figura cuatro con talones elevados y mancuerna** (recuperado; se había dejado fuera en la 2.266.0 porque la pierna cruzada no quedaba sobre la rodilla).
  - **Medido en el primer intento:** la rodilla derecha iba hacia adentro y el tobillo colgaba 25 cm bajo la rodilla izquierda.
  - **En figura cuatro,** la rodilla de la pierna cruzada se abre hacia afuera y la rotación externa lleva la espinilla sobre la otra rodilla. Se probaron 6 combinaciones.
  - **La que funciona:** cadera derecha a +10°, 15° de abducción y 90° de rotación externa. El tobillo queda de 8 a 10 cm sobre la rodilla izquierda durante todo el recorrido, alineado de lado y a menos de 7 cm de profundidad.
- Pasa la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 701 de 711 nombres (99 %); faltan 10. El catálogo llega a 696 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.1 MB. La actualización desde la 2.276.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.276.0, tanda 29 (hip thrust en la máquina real)
**Ejercicio nuevo** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Hip thrust en máquina** (recuperado; desde la 2.265.0 solo existía la ficha de la máquina).
  - La máquina ya tenía modelo 3D: respaldo, plataforma, agarraderas y palanca con cojín y discos. No se grababa con ella porque su único ejercicio era «Hip thrust con barra», que lleva la barra.
  - Ahora el ejercicio propio, «Hip thrust en máquina», se graba en la máquina, y el cojín sube y baja con la cadera.
  - El hip thrust con barra no cambia; se revisó en la hoja de 5 cuadros.
- Pasa la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 700 de 711 nombres (98 %); faltan 11. El catálogo llega a 695 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.0 MB. La actualización desde la 2.275.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.275.0, tanda 28 (2 máquinas de palanca con discos)
**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Press de pecho acostado en máquina de palanca:** el press en banco con las manos en palancas que pivotan detrás de la cabeza.
  - En el primer intento el pivote iba abajo y en la bajada la palanca parecía cruzar la cara y rozar los hombros. Se movió por fuera de los hombros y más alto.
- **Peso muerto rumano en máquina de palanca:** la bisagra de cadera con las manos en palancas que pivotan en el piso, al frente.
- Los dos usan las palancas del visor (varilla con agarradera que sigue la mano), igual que la bicicleta de aire.
- Los 2 pasan la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 699 de 711 nombres (98 %); faltan 12. El catálogo llega a 694 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 61.0 MB. La actualización desde la 2.274.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.274.0, tanda 27 (bicicleta de aire y silla romana lateral)
**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Bicicleta de aire** (recuperada; se había dejado fuera en la 2.268.0 porque las manijas flotaban).
  - Las manos ahora van en palancas que pivotan junto al ventilador. Es la misma varilla con agarradera que usan las máquinas de palanca.
  - Pedalea mientras los brazos empujan y jalan alternados.
- **Flexión lateral en silla romana a 45°:** de costado, con la cadera sobre el cojín y los pies trabados abajo; el tronco baja hacia el piso y sube un poco más allá de la línea del cuerpo.
  - Medido: con el giro lateral a 45°, la cabeza va hacia la derecha de la figura y la cadera derecha queda abajo.
  - El cojín y los apoyos de los pies se calcularon con esas cifras.
  - Las cajas del visor ahora aceptan un giro de lado (octavo valor), para cojines inclinados hacia un costado.
- Los 2 pasan la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 697 de 711 nombres (98 %); faltan 14. El catálogo llega a 692 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 60.9 MB. La actualización desde la 2.273.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.273.0, tanda 26 (2 ejercicios en máquina)
**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Fondos asistidos en máquina:** de rodillas en la plataforma, que sube y baja con el cuerpo, con las manos en las paralelas.
  - Se ajustó la máquina de dominadas y fondos asistidos: cuando las manos quedan bajas, la barra de dominadas va arriba (2.15 m) y las paralelas se ponen donde quedan las manos.
  - Las dominadas asistidas no cambian; se revisaron en la hoja de 5 cuadros.
- **Encogimientos en máquina de pantorrilla de pie:** los hombros bajo los cojines; solo suben los hombros y el carro de la máquina sube con ellos.
  - Al principio las manos flotaban 22 cm frente al pecho, porque la máquina no tiene agarraderas ahí. Ahora los brazos van sueltos a los lados.
- Los 2 pasan la medición de técnica y la revisión de 5 cuadros.

**Se dejó fuera otra vez: el cambio de cadera 90-90**
- Con los pies libres, cada pie viajaba 70 cm por el piso de una pose a otra y se metía en él.
- Con los pies fijos por cinemática inversa, las rodillas no bajan: la cinemática inversa no toma la rotación de la cadera.
- La pose final 90-90 sí quedó bien: las dos rodillas abajo, a 16-18 cm del piso, una al frente y otra al lado. Falta resolver la transición.

- **Cobertura:** 695 de 711 nombres (98 %); faltan 16. El catálogo llega a 690 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 (con el cambio en la máquina asistida) y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 60.9 MB. La actualización desde la 2.272.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.272.0, tanda 25 y corrección del ritmo de 20 ejercicios ya publicados
**Error encontrado y corregido** (lo encontré yo, al revisar por qué un ejercicio nuevo se quedaba quieto)
- El visor da a los ejercicios de fuerza un ritmo 1.5 veces más lento y sostiene la pose inicial 0.8 s, salvo a los que están en la lista de ejercicios rápidos o tienen la marca de cíclicos.
- A 18 patrones les faltaba esa marca. La medición de técnica no revisa el ritmo, así que no lo detectó.
- **Ejercicios afectados:**
  - **Carrera** (2.262.0): Correr, intervalos de carrera, carrera a ritmo, carrera larga, enfriamiento trotando, carrera en sendero y repeticiones en subida. Se detenían 0.8 s en cada zancada.
  - **Saltos de zancada** (2.270.0): tenían la misma pausa.
  - **Cíclicos:** círculos de brazos, de hombros sentado, de cadera y de tobillo, y la caminata de puntas y talones. Se paraban en cada vuelta.
  - **Zancada caminando** (2.269.0), en sus 4 variantes: la pausa larga caía solo en la primera zancada y el ritmo quedaba disparejo.
  - **Explosivos:** devil press, lagartija pliométrica y salto al cajón se veían 1.5 veces más lentos.
- **Corrección:** se agregaron a la lista de ritmo propio, como ya estaban los levantamientos olímpicos. Se volvieron a grabar los 20 ya publicados.
- **Comprobación:** en las hojas de 5 cuadros, la carrera ya muestra 5 fases distintas; antes los 3 primeros cuadros eran iguales.

**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Elevación de tibial con mancuerna** (recuperada; se había dejado fuera en la 2.265.0 porque la pesa no seguía la punta del pie).
  - Usa un objeto nuevo: una mancuerna sobre el empeine que sigue la orientación del tobillo.
  - En la hoja se ve sobre el pie y sube con la punta.
- **Saltos a una pierna con ciclo de carrera:** la pierna de apoyo hace el ciclo de la carrera y la otra va doblada al frente.
  - Medido: apoyo del 25 % del ciclo y el pie sube hasta 68 cm en el vuelo.
- **Zancada a sprint:** desde la zancada abajo, arranca subiendo la rodilla de atrás hasta que el muslo queda paralelo al piso, con un pequeño salto.
  - La zancada base fija los dos pies con cinemática inversa y anulaba los ángulos de la pierna de adelante, así que este ejercicio usa la cadera en posición fija.
  - Se agregó una pose intermedia de subida para que los dedos del pie de atrás no rocen el piso.
- Los 3 pasan la medición de técnica, igual que los 20 regrabados (23 de 23).
- **Cobertura:** 693 de 711 nombres (97 %); faltan 18. El catálogo llega a 688 ejercicios.

**Pruebas**
- En la corrida completa fallaron estudio (42 de 43) e ilustraciones (54 de 56). La elevación de tibial se grabó cuando esas pruebas ya habían corrido, porque al principio no estaba en la lista para grabar.
- Repetidas, las dos pasan: 43 de 43 y 56 de 56.
- Las demás pruebas pasan sin fallas: navegación 464, máquinas 3D 1022 y las otras.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 60.8 MB. La actualización desde la 2.271.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.271.0, tanda 24 (4 ejercicios, dos de ellos recuperados)
**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Dominada asistida con los pies** (recuperada; se había dejado fuera en la 2.268.0).
  - Ahora usa una barra baja, de 1.63 m. Abajo cuelga en cuclilla con los brazos estirados y arriba la cabeza pasa la barra con las piernas casi estiradas.
  - Medido: los pies quedan en el piso todo el recorrido (arriba el talón sube 7 cm) y la cabeza llega 13 cm sobre la barra.
- **Man maker con mancuernas:**
  - en plancha sobre las mancuernas rema con cada brazo, y cada remo sube la mancuerna unos 25 cm;
  - salta con los pies junto a las manos, sube las mancuernas a los hombros y las empuja arriba;
  - usa las mismas fases del devil press, con la cargada a los hombros.
- **Salto al cajón (50 cm):** contramovimiento, vuelo, caída en cuclilla sobre el cajón, de pie y bajada con un paso, sin saltar hacia abajo.
  - Medido: en el vuelo los pies pasan 20 cm sobre el borde y caen sobre el cajón.
  - Para bajar un paso desde 50 cm, la rodilla de apoyo se dobla unos 130°. El pie que baja llega al piso 25 cm frente al cajón, sin rozarlo.
  - Se agregó una media cuclilla para que los pies no se hundan al volver al contramovimiento.
- **Sentadilla a extensión de piernas** (recuperada; se había dejado fuera en la 2.266.0).
  - La pose de arriba estaba mal: con la cadera a 92° y las rodillas estiradas, la figura quedaba sentada en el piso con las piernas al frente.
  - Ahora es una flexión de pie, con las piernas casi verticales, el tronco doblado y las manos en los tobillos.
- Los 4 pasan la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 690 de 711 nombres (97 %); faltan 21. El catálogo llega a 685 ejercicios.

**Pruebas**
- En la corrida completa fallaron dos pruebas que esta versión no toca:
  - avisos del diario: 7 de 8;
  - gestión de clientes: se detuvo al agotarse un tiempo de espera de 30 s, con 14 de 15.
- Corridas solas, las dos pasan: avisos del diario 8 de 8 y gestión de clientes 31 de 31. Fue lentitud de la máquina con todas las pruebas juntas, no un error de la app.
- Las demás pruebas pasan sin fallas: navegación 464, máquinas 3D 1022 y las otras.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 60.9 MB. La actualización desde la 2.270.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.270.0, tanda 23 (4 ejercicios de potencia)
**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Muscle-up en barra:** colgado, jalón alto, el pecho pasa sobre la barra y termina arriba con los brazos estirados; baja por el mismo camino.
  - Las manos quedan fijas en la barra.
  - Las cifras del primer intento mostraron que a mitad de la subida el pecho cruzaba la barra. Se agregó un «jalón alto» con el cuerpo detrás de la barra y, en el paso, la cadera va atrás y el tronco se inclina 40°.
  - Medido: el frente del cuerpo queda a unos 5 cm de la barra cuando la cruza, y arriba los hombros quedan 54 cm sobre las manos (brazos estirados).
- **Devil press con mancuernas:** de la plancha sobre las mancuernas, salto con los pies junto a las manos y las mancuernas hasta arriba de la cabeza de un solo impulso.
  - Abajo, las manos quedaban a 30 cm del piso. Se hizo la cuclilla más profunda y ahora las manos quedan sobre las mancuernas, en el mismo lugar que en la plancha.
  - Al subir, los pies se deslizaban hasta 28 cm. Con las fases de rodilla y tirón el deslizamiento bajó a unos 8 cm.
- **Lagartija pliométrica:** las manos despegan de 13 a 18 cm del piso y los pies no se mueven (el cuerpo gira sobre los tobillos). Cubre la prueba de lagartija pliométrica de la lista.
- **Saltos de zancada (bounds):** carrera de zancadas largas, con más vuelo y rodilla alta.
- Los 4 pasan la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 686 de 711 nombres (96 %); faltan 25. El catálogo llega a 681 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 60.7 MB. La actualización desde la 2.269.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.269.0, tanda 22 y la zancada caminando (12 ejercicios nuevos)
**Zancada caminando resuelta** (pendiente técnico desde hace varias versiones)
- Se hace en el lugar, como la carrera, en cuatro fases: zancada con la izquierda adelante, la derecha pasa al frente, zancada con la derecha y vuelta.
- **Primer intento:** fijaba la altura de la cadera, pero a mitad del paso el cuerpo bajaba más rápido de lo que se doblaba la pierna de atrás y los dedos se metían 7 cm en el piso.
- **Ahora:** el visor apoya los pies en cada instante.
- **Medido:**
  - el pie de apoyo queda en el piso todo el ciclo;
  - abajo, la rodilla de atrás llega a 15 cm del piso y la de adelante a unos 90°.
- Destraba 4 nombres: con peso corporal, con mancuernas, con kettlebells y con barra en la espalda.

**Otros ejercicios nuevos**
- **Con equipo:**
  - patada de glúteo en polea sobre banco (pierna estirada);
  - press antigravedad en banco inclinado, con una barra ligera: la barra olímpica tapaba a la figura con sus discos;
  - elevación frontal a pull-over acostado;
  - curl predicador en máquina, con las manijas nuevas.
- **Sin equipo:**
  - barridos de isquios;
  - retracción de cuello sentado;
  - bajada del escalón a equilibrio (termina con la rodilla arriba);
  - estiramiento de aductores en zancada lateral.
- **Equivalencias nuevas:**
  - la elevación lateral inclinada a una mano cubre su variante en banco;
  - la elevación de talones en prensa cubre la máquina horizontal de pantorrilla.
- **Corrección antes de grabar:** en los barridos de isquios el pie de adelante flotaba a 28 cm. Se bajó la flexión de esa cadera y ahora los dos pies quedan en el piso, con la rodilla de adelante a 176°.
- Los 12 pasan la medición de técnica y la revisión de 5 cuadros.
- **Cobertura:** 682 de 711 nombres (96 %); faltan 29. El catálogo llega a 677 ejercicios.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 60.5 MB. La actualización desde la 2.268.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.268.0, tanda 21 de la ampliación (16 ejercicios nuevos)
**Ejercicios nuevos** (de la lista pública de MoveKit se toma solo el nombre; la ficha, la técnica y la pose son propias)
- **Estiramientos de abdomen:** boca abajo (cobra), de pie, de rodillas y acostado.
- **Movilidad de tobillo:** círculos de tobillo sentado y caminata de puntas y talones.
- **Máquinas:**
  - pull-over;
  - extensión de tríceps, con un agarre corto nuevo;
  - fondos sentado, con manijas nuevas que siguen los nudillos;
  - rotación de tronco;
  - sentadilla sissy con mancuerna al pecho.
- **TRX:** curl de bíceps invertido, aperturas divididas y press de reloj.
- **Otros:**
  - sentadilla frontal con los talones sobre una cuña y mancuernas;
  - curl predicador a una mano.
- Equivalencia nueva: la lagartija con los pies elevados queda cubierta por la lagartija declinada.
- **Cobertura:** 668 de 711 nombres (94 %); faltan 43. El catálogo llega a 665 ejercicios.

**Revisión**
- Los 16 pasan la medición de técnica y la revisión de 5 cuadros.
- Correcciones antes de grabar:
  - las manijas salían como mancuernas, porque el kit de detalle cambia todo objeto de tipo mancuerna; ahora tienen un tipo propio;
  - en la rotación de tronco los antebrazos apuntaban hacia arriba; ahora abrazan los cojines frente al pecho, a la altura de los hombros;
  - el 90-90 metía el pie en el piso.

**Se dejaron fuera** (no lograron una técnica correcta)
- **Cambio de cadera 90-90:** las dos rodillas no caen juntas hacia el mismo lado y un pie atraviesa el piso.
- **Dominada asistida con los pies:** con los pies en el piso, la barbilla no llega a la barra sin que los pies se despeguen 16 cm. Necesita los pies sobre un banco de unos 55 cm.
- **Bicicleta de aire:** las manijas flotan sin las palancas de la máquina.
- Sus poses siguen en el visor, sin usarse, por si se retoman.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 60.0 MB. La actualización desde la 2.267.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.267.0, las mancuernas giran con la mano (97 ejercicios regrabados)
**Corrección del visor** (pendiente técnico resuelto)
- **Antes:** la mancuerna se ponía siempre de lado, alineada con el mundo y no con la mano. Con agarre neutro (curl martillo, press neutro, remos y elevaciones) se veía atravesada en la mano. Con el brazo extendido de lado, su dirección quedaba indefinida.
- **Ahora:** la mancuerna sigue la línea de los nudillos de la figura (del índice al meñique), perpendicular al antebrazo de la figura, así que queda en el puño tal como se sostiene.
- **Para hacerlo:** la figura informa la línea de sus nudillos y su agarre, y el antebrazo se mide con el codo de la figura y no con el del maniquí.
- **Comparación medida:**
  - curl martillo: antes, la mancuerna de lado; ahora, vertical al subir y hacia el frente abajo;
  - curl normal y press: se mantienen de lado como deben.
- **Se volvieron a grabar los 97 ejercicios con mancuerna** (una o dos). Todos pasan la medición de técnica.
- **Diferencia que queda:** en el press de hombro con mancuernas, abajo, la mano izquierda de la figura queda más girada que la derecha y la mancuerna la sigue. Es la mano de la figura, no la mancuerna.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 59.5 MB. La actualización desde la 2.266.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.266.0, tanda 20 (649 ejercicios animados)
**Mejoras del visor**
- **Palo** entre las manos para el pase de hombros y **banda** entre las manos para las dislocaciones.
- **Mochila** colgada de las manos.
- **Balón de estabilidad** bajo los pies, que sigue a los talones.
- **Bandas** del piso a los extremos de la barra.
- **TRX en un solo pie.**

**Tanda 20 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 17 ejercicios.
- Movilidad y pruebas:
  - prueba de Thomas;
  - apertura de hombro en la pared;
  - pase de hombros con palo y dislocaciones con banda;
  - estiramiento de isquios en TRX.
- Balón: curl femoral con balón y lagartija con pies en balón.
- Fuerza:
  - pull-over con banda acostado;
  - deslizamiento lateral de aductores;
  - sentadilla con barra y bandas;
  - sentadilla a una pierna con barra;
  - hip thrust con talones elevados y mancuerna;
  - press declinado en Smith;
  - curl y remo con mochila;
  - lagartija plus;
  - jalar el trineo.
- Cobertura de la lista: **651 de 711 (92 %)**.

**Revisión de técnica**
- **Tres ejercicios se dejaron fuera** porque no pasaron con técnica correcta. Quedan pendientes:
  - **Mariposa sentado:** los pies atravesaban el piso con la cadera rotada; tres ajustes no lo corrigieron.
  - **Sentadilla a extensión de piernas:** el antebrazo atravesaba el piso abajo.
  - **Hip thrust en figura cuatro:** la pierna cruzada no quedaba sobre la rodilla.
- **Hip thrust con talones elevados:** el disco quedaba 45 cm delante de los pies. Se midió el pie y se puso bajo los talones.
- Animaciones: 649, en unos 25 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 59.4 MB. La actualización desde la 2.265.0 y el actualizador de Go salen correctos.

**Lo que sigue:** corregir el giro de las mancuernas en todos los ejercicios. La mancuerna seguirá el eje de los nudillos de la figura, así que con agarre neutro (curl martillo, elevaciones laterales y otros) ya no se verá atravesada. Después, volver a grabar los ejercicios con mancuerna.

## 29 de diciembre de 2026: versión 2.265.0, tanda 19 (632 ejercicios animados)
**Mejoras del visor**
- **Levantamientos olímpicos** armados con posiciones clave enlazadas:
  - salida del piso o de colgado;
  - la barra pasa la rodilla pegada a la pierna;
  - triple extensión de puntas con los hombros encogidos y un pequeño vuelo;
  - recepción en media sentadilla o completa (barra en los hombros) o con los brazos arriba;
  - bloqueo.
- **Rodillo de muñeca:** el palo en las manos y la cuerda con el disco colgando.

**Tanda 19 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Con barra:
  - cargada de potencia, de colgado y de potencia de colgado, y cargada con sentadilla;
  - envión de empuje y con tijera;
  - cargada y envión, y cargada y press;
  - arranque, arranque de potencia, de colgado y de fuerza;
  - jalón de arranque y jalón alto con agarre de arranque.
- Con mancuerna o kettlebells: arranque a una mano, cargada y press a una mano, y cargada y press con dos kettlebells.
- Otros:
  - press tras nuca y press Bradford;
  - bandera del dragón;
  - rodillo de muñeca;
  - remo con toalla en el marco de una puerta, curl isométrico con toalla y colgarse con toallas;
  - lagartija inclinada con agarre invertido.
- La cargada con sentadilla no está en la lista de MoveKit, pero completa la familia de cargadas.
- Cobertura de la lista: **634 de 711 (89 %)**.

**Revisión de técnica**
- **Remo con toalla:** heredaba el cable alto del TRX y en la vuelta los brazos subían sobre la cabeza. Se rehízo con sus dos posiciones: brazos estirados al frente y codos atrás.
- Los 25 pasan la medición automática.
- Animaciones: 632, en unos 24 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 58.8 MB. La actualización desde la 2.264.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.264.0, tanda 18 (607 ejercicios animados)
**Mejoras del visor**
- **Lastre:** un disco colgado del cinturón, entre las piernas.
- **Banda de la barra a las rodillas** para la dominada asistida.
- **Prensa a una pierna:** la plataforma sigue solo al pie que empuja.

**Tanda 18 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Máquinas de palanca y selectorizadas, cada una con su máquina 3D:
  - press de pecho iso-lateral;
  - press inclinado en máquina;
  - press inclinado a una mano;
  - remo iso-lateral (también a una mano);
  - remo alto (también a una mano);
  - jalón abierto;
  - remo con agarre supino;
  - remo T con apoyo de pecho;
  - prensa a una pierna.
- Otros:
  - peso muerto rumano sumo en Smith;
  - press declinado en polea;
  - aperturas inclinadas con giro;
  - dominadas con lastre y dominada asistida con banda;
  - sentadilla con elevación de talones;
  - sentadilla hack con barra;
  - peso muerto rumano a una pierna en déficit con kettlebell;
  - boxeo de sombra;
  - ergómetro de esquí;
  - escalador vertical;
  - empuje de trineo;
  - gateo de oso;
  - prueba de rodilla a la pared.
- **Equivalencias con ejercicios que ya existían** (mismo movimiento y misma máquina):
  - jalón en máquina = jalón al pecho;
  - prensa a una pierna;
  - remo T con apoyo de pecho;
  - press militar en máquina = press de hombro en máquina;
  - face pull en máquina = face pulls;
  - elevación de talones en prensa horizontal;
  - prensa horizontal = prensa de piernas.
- Cobertura de la lista: **610 de 711 (86 %)**.

**Revisión de técnica**
- **Cambio de ejercicio:** el hip thrust en máquina se dejó fuera. Esa máquina solo tiene ficha y no modelo para animar, así que se habría visto como un hip thrust en banco. En su lugar entró la prueba de rodilla a la pared.
- **Correcciones medidas:**
  - **Peso muerto rumano sumo:** los pies se movían de 3 a 6 cm. Ahora las rodillas quedan fijas y un poco dobladas, y la apertura es menor.
  - **Empuje de trineo:** las puntas atravesaban el piso 10 cm; se subió la cadera.
  - **Press inclinado:** el brazo subía casi hasta la vertical; se bajó.
  - **Prueba de rodilla a la pared:** las manos atravesaban la pared. Ahora van en la cadera y la rodilla llega a la pared.
- **Error propio, corregido antes de grabar:** otra vez un comentario en medio de una línea tapó código, ahora en la plataforma de la prensa. Lo detectó la revisión de sintaxis. Desde ahora cada paso del proceso se detiene si falla el anterior.
- Animaciones: 607, en unos 23 MB.

**Prueba del actualizador corregida**
- La revisión «los datos del usuario no se tocan» falló por primera vez. Comparaba los bytes del archivo de la base.
- Al arrancar, el servidor llena su biblioteca en la base: unos 4 MB, que crecen con cada tanda. Con esta versión se pasó el límite en que SQLite traslada ese diario al archivo principal, así que los bytes cambiaron aunque los datos del usuario seguían intactos.
- Se comprobó con la 2.263.0 y la 2.264.0 sobre la misma base. Las filas de usuarios eran iguales; solo cambiaron la biblioteca y los sondeos que el servidor agrega.
- Ahora la prueba compara los datos de cada usuario (sin la hora del último acceso, que cambia al iniciar sesión, que la prueba hace a propósito) y revisa que la base siga íntegra.
- Si una actualización reemplazara la base por la del paquete, la prueba sigue fallando. Con el cambio, las dos versiones salen correctas.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 57.8 MB. La actualización desde la 2.263.0 sale correcta y el actualizador de Go también, con la revisión corregida.

## 29 de diciembre de 2026: versión 2.263.0, tanda 17 (582 ejercicios animados)
**Mejoras del visor**
- **TRX con los pies en las asas:** una correa va del anclaje a cada tobillo, con su estribo. Era la idea pendiente de varias tandas.
- **Zancada hacia adelante:** el pie de atrás queda fijo y el de adelante da el paso, baja y regresa. Era un pendiente técnico.
- **Cuello:** la pose puede doblar el cuello hacia el pecho, hacia atrás o de lado.
- **Corrección de dos ejercicios existentes:** en el estilo del catálogo, el agua se volvía un bloque blanco opaco que tapaba al nadador. Ahora es translúcida. Se volvieron a grabar «Natación» y «Caminata en agua (aquaeróbics)».

**Tanda 17 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 26 ejercicios.
- TRX con los pies en las asas:
  - plancha alta;
  - rodillas al pecho;
  - pica;
  - escalador;
  - lagartija;
  - lagartija atómica;
  - press de hombro invertido;
  - sierra;
  - plancha lateral;
  - puente de cadera con talones.
- TRX con las manos: zancada cruzada con equilibrio.
- Piso: sierra con deslizadores.
- Zancada hacia adelante: sin peso, con barra (también cubre la «zancada con barra»), alterna con mancuernas, goblet y con disco.
- Cuello: flexión acostado, extensión boca abajo y flexión lateral sostenida.
- Natación: espalda, pecho, mariposa, ejercicio de patada, ejercicio de brazada e intervalos de velocidad.
- Cobertura de la lista: **578 de 711 (81 %)**.

**Revisión de técnica**
- **Sierra con deslizadores:** el antebrazo atravesaba el piso 2 a 3 cm al ir atrás. Se subió el cuerpo y se cerró un poco el hombro.
- **Cuello, medido en la cabeza:**
  - flexión acostado: sube 25 cm, de colgar atrás a la barbilla al pecho;
  - extensión boca abajo: sube 23 cm;
  - inclinación lateral: 11 cm hacia el lado.
- Animaciones: 582, en unos 22 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 56.9 MB. La actualización desde la 2.262.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.262.0, tanda 16 (556 ejercicios animados)
**Mejoras del visor**
- **Saltos:** una pose puede llevar «vuelo». El cuerpo sube después de apoyar los pies, así que los dos pies dejan el piso. La figura realista también sube su piso de apoyo.
- **Carrera:** se hizo en cuatro fases (contacto y apoyo medio de cada pierna), con vuelo entre una pisada y la otra.
- **Corrección de un ejercicio existente:** «Correr» usaba la animación de caminar. Ahora usa la de carrera y se volvió a grabar.

**Tanda 16 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Saltos y pliometría:
  - sentadilla con salto;
  - salto con rodillas al pecho;
  - salto vertical;
  - saltos de tobillo (pogo);
  - saltos a una pierna;
  - salto con caída a una pierna;
  - caída rápida a posición atlética;
  - sentadilla con salto asistida en TRX;
  - prueba de saltos laterales;
  - saltos de patinador.
- Carrera: intervalos, carrera a ritmo, carrera larga, enfriamiento trotando, carrera en sendero, repeticiones en subida y senderismo.
- Bicicleta: calentamiento, enfriamiento, sprint y pedaleo continuo.
- Remo ergómetro: intervalos y sprint.
- Otros: entrenador de arco y arranque de velocista en TRX.
- Las sesiones de cardio usan el mismo movimiento, cambiando el ritmo. En la ficha se explica cómo hacer cada sesión (duración, intensidad y repeticiones).
- Cobertura de la lista: **551 de 711 (77 %)**.

**Revisión de técnica**
- **Remo ergómetro rápido:** en los intervalos y el sprint, el talón rozaba el piso al estirar las piernas. Se subió la cadera 2 cm.
- **Desplazamientos laterales medidos:**
  - prueba de saltos laterales: el pie se mueve 30 cm de lado a lado;
  - saltos de patinador: la cadera se mueve 90 cm y en el vuelo los pies suben 25 cm.
- Animaciones: 556, en unos 21 MB.
- **Error propio, corregido antes de publicar:** al agregar el vuelo se comentó por accidente la instrucción que centra el cuerpo sobre los pies, porque quedó en la misma línea después de un comentario. Se detuvieron las pruebas, se corrigió la línea, se revisó que no hubiera otros casos y se volvieron a medir y grabar los 26 ejercicios de la tanda.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 56.1 MB. La actualización desde la 2.261.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.261.0, tanda 15 (531 ejercicios animados)
**Mejoras del visor**
- **Landmine:** la barra va del anclaje en el piso a las manos (o a una mano) y el disco queda cerca del extremo.
- **Barra hexagonal:** las agarraderas en las manos, a los lados del cuerpo, con el marco alrededor y los discos afuera.
- **Barra en el pliegue de los codos** para la sentadilla Zercher. La figura ahora informa dónde están sus codos.
- **Mancuerna sujeta entre los pies** para el curl femoral con mancuerna.
- **Banda o polea al tobillo izquierdo**, no solo al derecho.
- **Barra al frente o en la espalda** también en las subidas al cajón.

**Tanda 15 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Landmine: press, press a una mano, remo T (también cubre el remo landmine con barra) y remo a una mano.
- Barra hexagonal: peso muerto, encogimientos y caminata.
- Otros:
  - sentadilla Zercher y press JM;
  - subidas al cajón: alto con mancuernas, y con barra en la espalda o al frente con impulso de rodilla;
  - bajada lenta de escalón a una pierna;
  - sentadilla dividida con pie delantero elevado;
  - sentadilla búlgara con kettlebell al frente;
  - curl femoral acostado en polea a una pierna y curl femoral con mancuerna;
  - extensión de tríceps cruzada en polea;
  - remo en polea con supinación;
  - remo alto a una mano sentado;
  - elevación excéntrica de tibial y movilización de tobillo con banda;
  - círculos de cadera de pie;
  - prueba de rotación de cadera sentado;
  - pájaros a una mano en máquina.
- También se registró como equivalente el remo en banco con barra recta, que es el remo foca con barra que ya existía.
- Cobertura de la lista: **526 de 711 (74 %)**.

**Revisión de técnica**
- **Cambios de ejercicio:**
  - El remo Meadows se dejó fuera: con la barra de lado, el extremo chocaba con la pierna de adelante. En su lugar entraron los círculos de cadera.
  - La elevación de tibial con mancuerna se dejó fuera: la pesa no sigue el movimiento de la punta del pie. En su lugar entró la prueba de rotación de cadera.
- **Correcciones:**
  - **Sentadilla Zercher:** la barra quedaba a la altura del cuello, porque usaba los codos del maniquí. Ahora usa los codos de la figura.
  - **Rotación de cadera:** el pie no se movía, porque el maniquí no gira el muslo. Ahora la pierna la mueve la figura (se separa hasta unos 50 cm de lado a lado).
  - **Subida a escalón alto:** el pie de atrás quedaba 7 cm sobre el piso; ahora apoya.
  - **Barra hexagonal, landmine y mancuerna entre los pies:** se dibujaban blancos como un aparato; ahora se ven oscuros como las demás pesas.
- Animaciones: 531, en unos 21 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 55.6 MB. La actualización desde la 2.260.0 y el actualizador de Go salen correctos.

## 29 de diciembre de 2026: versión 2.260.0, tanda 14 (506 ejercicios animados)
**Mejoras del visor**
- **Kettlebell sobre el antebrazo** (pendiente técnico resuelto): en los press, la bola descansa por fuera del antebrazo con el asa en la mano. Antes colgaba de la mano aunque el brazo apuntara hacia arriba, así que los press con kettlebell no se podían mostrar bien.
- **Agarre que cambia durante el movimiento:** una pose puede girar la muñeca (curl Zottman, pronación y supinación) y la mancuerna gira con la mano.
- **Banco declinado e inclinado alto (60°):** medidos con la figura para que la espalda quede apoyada en el cojín.

**Tanda 14 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Kettlebell: press de banca, press de piso, press inclinado, press de hombro sentado, push press, thruster y press militar a una mano.
- Banco declinado: press con barra, press con mancuernas, aperturas, press francés, crunch, abdominal completo y crunch con mancuerna tras la cabeza.
- Banco inclinado alto: press con barra y press con mancuernas en agarre neutro.
- Otros:
  - dominadas con agarre neutro (con agarraderas paralelas);
  - curl Zottman;
  - lagartija pica;
  - puente de glúteo con pies elevados y mancuerna;
  - plancha Copenhague;
  - sentadilla sissy;
  - pronación y supinación de antebrazo;
  - hiperextensión a una pierna;
  - elevación de rodillas en silla del capitán.
- Cobertura de la lista: **499 de 711 (70 %)**.

**Revisión de técnica**
- Medición automática y revisión de cuadros:
  - **Banco declinado:** la espalda quedaba unos 15 cm sobre el cojín. Se midió la figura y se ajustó el banco.
  - **Lagartija pica:** la cabeza rozaba el piso abajo; ahora queda justo encima.
  - **Puente con pies elevados:** se subió la cadera arriba.
  - **Silla del capitán:** los pies tocaban el piso; se subió el aparato.
  - **Dominada neutra:** se agregaron las agarraderas paralelas a la anchura de los hombros.
  - **Press inclinado alto neutro:** las mancuernas ahora giran con el agarre.
- Animaciones: 506, en unos 20 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 54.7 MB. La actualización desde la 2.259.0 y el actualizador de Go salen correctos.

**Pendiente técnico nuevo:** las mancuernas de los demás ejercicios con agarre neutro (curl martillo, press neutro) todavía se dibujan atravesadas. Se puede corregir con el mismo giro y volver a grabar esos ejercicios.

## 29 de diciembre de 2026: versión 2.259.0, tanda 13 (481 ejercicios animados)
**Mejoras del visor**
- El cuerpo se puede desplazar de lado, como en la lagartija arquero.
- En la zancada hacia atrás con el pie de adelante sobre un escalón, el pie de atrás baja hasta el piso. Antes se quedaba a la altura del escalón.

**Tanda 13 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- TRX: rollout hincado, espantapájaros, remo con giro a una mano, press de pecho a una pierna, estiramiento de pecho y rotación resistida.
- Lagartijas y remos:
  - lagartija declinada (pies en un banco);
  - lagartija arquero;
  - lagartija cerrada sobre mancuernas;
  - remo invertido bajo una barra fija;
  - remo renegado con kettlebells.
- Movilidad y pruebas:
  - estiramiento del hombre araña;
  - zancada profunda con giro y brazo arriba;
  - prueba de flexión de hombro boca arriba;
  - rango de movimiento de rodilla;
  - apertura de pecho, círculos de hombros e inclinación pélvica sentado;
  - estiramientos de flexores y extensores de muñeca.
- Otros: diagonal D2 y rotación interna con banda, elevaciones laterales boca abajo, hiperextensión inversa en banco y zancada hacia atrás con déficit.
- También se registró la subida a escalón sin peso, que ya existía.
- Cobertura de la lista: **474 de 711 (67 %)**.

**Revisión de técnica**
- Medición automática:
  - **Balanceo de rana:** las rodillas se movían 12 cm y los dedos de los pies atravesaban el piso. Se dejó fuera de esta tanda y en su lugar entró la lagartija cerrada sobre mancuernas.
  - **Hombre araña:** la rodilla de atrás atravesaba el piso. Se ajustó la profundidad hasta que las manos tocan el piso sin que nada lo atraviese.
  - **Zancada con déficit:** no bajaba lo suficiente; ahora es más honda.
  - **Rotación resistida en TRX:** el giro deja los brazos a distinta altura, así que se definen por separado.
- Animaciones: 481, en unos 19 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 53.8 MB. La actualización desde la 2.258.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 14 (faltan 237 nombres). Una idea es el TRX con los pies en las asas (plancha, rodillas al pecho, pica y escalador), que necesita cables a los dos tobillos.

## 29 de diciembre de 2026: versión 2.258.0, tanda 12 (456 ejercicios animados)
**Mejora del visor**
- Pie fijo de lado: en la zancada lateral y la sentadilla cosaca, el pie de apoyo no se mueve ni al frente ni de lado, la cadera va sobre él y el otro pie queda fijo con IK. Antes solo se podía fijar al frente.

**Tanda 12 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Pierna:
  - sentadilla pistola;
  - zancada lateral, sin peso, con mancuerna y asistida en TRX;
  - sentadilla cosaca, sin peso y con mancuerna;
  - zancada con el pie en el TRX;
  - hip thrust a una pierna con mancuerna;
  - patada de glúteo en polea;
  - curl femoral boca abajo con banda.
- Curl Jefferson (sin peso, mancuernas, barra y kettlebell), de pie sobre un escalón y con la columna enrollada. Va marcado como flexión cargada para quien tenga dolor lumbar.
- Tronco y movilidad: extensión de columna boca abajo, enhebrar la aguja, teaser y sirena de pilates, abdominal con press de disco y estiramiento de flexor de cadera en TRX.
- Otros: press de piso con barra, press Tate, rodillas altas, cuerdas de batalla y extensión de tríceps hincado en TRX.
- Cobertura de la lista: **448 de 711 (63 %)**.

**Revisión de técnica**
- Medición automática:
  - Curl Jefferson: las manos no bajaban del nivel de los pies; se dobló más la cadera y la columna.
  - Press de piso: los codos no llegaban al piso.
  - Hip thrust con mancuerna: el revisor pedía el pie derecho apoyado, pero esa pierna va estirada; se marcó como ejercicio a una pierna.
- Revisión a ojo. Se corrigió:
  - Sirena de pilates: con las piernas cruzadas, las rodillas quedaban bajo el piso y la figura se levantaba en cuclillas. Ahora va sentada con las piernas al frente.
  - Hip thrust con mancuerna: arriba, la mancuerna se iba al pecho; ahora se queda en la cadera.
- Animaciones: 456, en unos 18 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 53.0 MB. La actualización desde la 2.257.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 13 (faltan 263 nombres).

## 29 de diciembre de 2026: versión 2.257.0, tanda 11 (431 ejercicios animados)
**Mejoras del visor**
- Cables cruzados: en los pájaros en polea, cada mano toma el cable del lado contrario.
- Tobillera: el cable puede ir al tobillo (abducción de cadera en polea).
- Banco dentro de la máquina: en la sentadilla búlgara en Smith se ve el banco del pie de atrás. Antes la máquina escondía los cajones.
- Piernas libres: la figura puede seguir los ángulos de las piernas sin la IK al tobillo. En el curl nórdico, esa IK levantaba las rodillas 9 cm del piso.

**Tanda 11 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Polea:
  - encogimientos;
  - press de hombro, press de pecho de pie, press de banca y press inclinado;
  - aperturas de abajo arriba y en banco;
  - pájaros de pie;
  - face pull hincado y sentado;
  - remo de pie con barra;
  - pull-through;
  - abducción de cadera;
  - rotación externa;
  - curl bayesiano.
- Banda: pull-through, jalón con brazos rectos, jalón hincado y abducción de cadera de pie.
- Otros: curl nórdico (sin ayuda y asistido con banda), remo foca con barra, remo gorila con kettlebells, sentadilla búlgara en Smith y rotación torácica en cuadrupedia.
- Además, tres nombres de la lista que ya existían en FitBase con otro nombre (extensión con cuerda sobre la cabeza, aperturas en cruce de poleas y curl inverso en polea) y cuatro nombres repetidos que se registraron en su ejercicio.
- Cobertura de la lista: **422 de 711 (59 %)**.

**Revisión de técnica**
- Medición automática:
  - Curl nórdico: las rodillas se levantaban del piso; se corrigió con las piernas libres.
  - Pull-through: las manos se separaban 19 cm de las piernas; se acercaron.
  - Rotación torácica: el brazo de apoyo copiaba al de la mano en la cabeza; ahora sigue apoyado.
  - Curl bayesiano: se mide con el criterio de una mano.
- Revisión a ojo. Se corrigió:
  - Búlgara en Smith: el pie de atrás quedaba en el aire porque no se veía el banco.
  - Encogimientos en polea: la columna quedaba entre las piernas; ahora la cámara está en diagonal.
- Animaciones: 431, en unos 17 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 51.9 MB. La actualización desde la 2.256.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 12 (faltan 289 nombres). Muchos de los que quedan son de máquinas de palanca, levantamientos olímpicos, saltos, cardio y pruebas de movilidad; se irán haciendo los que se puedan mostrar con técnica correcta.

## 29 de diciembre de 2026: versión 2.256.0, tanda 10 (406 ejercicios animados): tronco de lado y ejercicios a una mano
**Dos mejoras del visor que destraban varios nombres de la lista**
- **Inclinación lateral del tronco:** antes el tronco solo se doblaba al frente y giraba. Ahora también se inclina de lado, en el maniquí y en la figura realista. Solo cambian los ejercicios que la usan; las animaciones ya publicadas quedan igual.
- **Cable a una mano:** en polea o TRX, el cable y su agarre pueden ir a una sola mano. Antes siempre iban al punto medio entre las dos.

**Tanda 10 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Tronco: flexión lateral con mancuerna y en polea, molino con mancuerna y con kettlebell, abdominal bicicleta, leñador en polea de arriba abajo y de abajo arriba, corte diagonal semihincado, leñador con banda y zancada con giro de tronco.
- A una mano en polea:
  - extensión de tríceps con cuerda;
  - remo sentado (agarre neutro y supino);
  - jalón;
  - extensión sobre la cabeza;
  - patada de tríceps;
  - elevación lateral inclinado;
  - press de pecho;
  - apertura;
  - remo para deltoide posterior.
- A una mano en TRX: remo, press de pecho y curl.
- Otros: elevación lateral a una mano con banda y elevación lateral inclinado a una mano con mancuerna.
- Cobertura de la lista: **391 de 711 (55 %)**. Dos nombres repetidos de la lista se registraron en el ejercicio que les corresponde («standing cable chop» y el remo a una mano con agarre neutro).

**Revisión de técnica**
- Molino: el brazo de la pesa quedaba 55 cm delante del hombro porque el tronco se doblaba al frente.
  - Se rehízo con el tronco inclinado de lado y el brazo vertical.
  - Ahora la pesa queda sobre el hombro y la mano libre baja de la rodilla.
  - El revisor ahora dice hacia dónde se separa la pesa, para ajustarla más rápido.
- Revisión a ojo. Se corrigió:
  - Patada de tríceps en polea: la cámara quedaba del lado del brazo libre.
  - Jalón a una mano: la máquina del jalón ponía su barra larga en una sola mano. Ahora lleva asiento y cojín propios, con el cable a la mano.
- Animaciones: 406, en unos 16 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 51.1 MB. La actualización desde la 2.255.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 11 (faltan 320 nombres). Con el cable a una mano y la inclinación lateral se pueden hacer varios más de la lista (polea a una mano, giros y laterales).

## 29 de diciembre de 2026: versión 2.255.0, tanda 9 (381 ejercicios animados) y más de la mitad de la lista
**Tanda 9 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Peso muerto: rumano a una pierna (sin peso y con mancuernas), con pie de apoyo, cruzado con mancuerna, rumano rápido, rumano con déficit (barra y mancuernas), con déficit, sin peso y bisagra de cadera de práctica.
- TRX asistido: zancada hacia atrás, sentadilla a una pierna, bisagra de cadera y peso muerto a una pierna; además, sentadilla pistola sujeto a un poste.
- Otros: equilibrio a una pierna con alcance, pájaros sentado, elevación de talones de burro, levantamiento turco con mancuerna, curl de muñeca en polea, curl y extensión de muñeca excéntricos, squat thrust, hip thrust en posición B y curl femoral deslizando los talones.
- Dos nombres de la lista que ya existían en FitBase y solo faltaba registrar: rodillo de espuma en la espalda alta y pase de pecho con balón.
- Cobertura de la lista: **364 de 711 (51 %)**.

**Revisión de técnica**
- Medición automática: la elevación de talones de burro no cargaba por un error en la pose, y en el hip thrust en posición B el pie izquierdo quedaba 8 cm en el aire. Se corrigieron los dos. Al final, los 25 cumplen.
- Revisión a ojo. Se corrigió:
  - Peso muerto sin peso: la cámara quedaba por detrás; ahora es de lado.
  - Sentadilla pistola asistida: las manos no llegaban al poste.
  - Squat thrust: ahora pasa por las cuclillas con las manos en el piso; antes iba directo de plancha a de pie.
- Animaciones: 381, en unos 15 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 50.3 MB. La actualización desde la 2.254.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 10 (faltan 347 nombres) y la zancada hacia adelante y caminando, que destrabaría unos 10 nombres.

## 29 de diciembre de 2026: versión 2.254.0, tanda 8 (356 ejercicios animados)
**Tanda 8 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- Barra: dominada en L y pies a la barra.
- Pantorrilla: elevación de talones a una pierna, sin peso y con mancuerna.
- Hombro: halo con mancuerna, push press con mancuernas, sostén sobre la cabeza, sentadilla con mancuernas sobre la cabeza y elevación lateral completa sentado.
- Movilidad: balanceo de pierna adelante y atrás, balanceo lateral, círculos de brazos, abrazo de rodilla al pecho, balanceo del flexor de cadera y rotación en libro abierto.
- Polea: elevación frontal y remo al mentón, con barra y con cuerda.
- Banco: press de banca con agarre abierto y con agarre supino, en el banco con soportes.
- Piso: abdominal en V, puente de rana, plancha lateral con mancuerna y con elevación lateral.
- Brazo: curl araña con el pecho apoyado.
- Cobertura de la lista: 336 de 711 (47 %). Dos nombres de la lista («open book rotation» y «open book rotations») son el mismo ejercicio.

**Revisión de técnica**
- Medición automática: al final, los 25 cumplen. El press supino bajaba la barra 33 cm hacia la cadera; se ajustó a la parte baja del pecho.
- Revisión a ojo con cuadros grandes. Se corrigió:
  - Abrazo de rodilla: las manos quedaban a la altura del pecho; ahora abrazan la rodilla.
  - Pies a la barra: los pies no llegaban a la barra; ahora sí.
  - Abdominal en V: arriba, los brazos apuntan a las espinillas.
  - Ejercicios de polea: se quitaron de la estación de dos torres, donde el cable salía de un lado, y ahora tienen su columna con el cable atrás (elevación frontal) o al frente (remo al mentón).
  - Puente de rana: cámara en diagonal para que se vean las rodillas abiertas.
- **Defecto encontrado en una animación publicada:** en la «Almeja con banda» (2.251.0), la cámara de frente escondía las caderas y rodillas dobladas y parecía una patada lateral con las piernas rectas. Medí la figura y las rodillas sí estaban a 90°. Subí la cámara, y ahora se ven las rodillas al frente y cómo se abre la de arriba. Se volvió a grabar, igual que la rotación en libro abierto.
- Animaciones: 356, en unos 14 MB.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 49.2 MB. La actualización desde la 2.253.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 9 (faltan 375 nombres). Hay dos nombres de la lista que ya existen en FitBase y solo falta registrarlos: el rodillo de espuma en la espalda alta y el pase de pecho con balón.

## 28 de diciembre de 2026: versión 2.253.0, tanda 7 (331 ejercicios animados) y selector de hora más claro
**Tanda 7 de la lista de MoveKit** (solo el nombre; la ficha, la técnica, la pose y la animación son propias): 25 ejercicios.
- TRX: curl, curl inverso, press de pecho, aperturas, extensión de tríceps, face pull, aperturas en T y en W, elevación en I y sentadilla con remo.
- Piso y acostado de lado: superman con mancuernas, abdominal con mancuerna, dead bug con mancuernas, giro ruso sin peso, elevación lateral y pájaros acostado de lado.
- Otros: remo para deltoide posterior con barra, extensión de muñeca, extensión de tríceps sobre la cabeza a una mano, paseo de maleta con kettlebell, curl goblet con kettlebell, zancada cruzada (goblet y con kettlebell), equilibrio a una pierna y sentadilla dividida isométrica.
- Cobertura de la lista: 310 de 711 (44 %).

**Revisión de técnica**
- Medición automática: al principio el curl en TRX (normal e inverso) fallaba porque los codos se movían 10 cm. Se dejaron fijos arriba y ya pasa. Al final, los 25 cumplen.
- Revisión a ojo de 5 cuadros por ejercicio. Se corrigió:
  - Curl goblet: la kettlebell colgaba de una sola mano. Ahora las dos manos la sujetan juntas al frente.
  - Equilibrio a una pierna: la rodilla casi no se levantaba y el pie quedaba junto al otro tobillo. Ahora sube al frente hasta la cadera.
  - El mismo defecto estaba en el «Equilibrio a una pierna en bosu» ya publicado; se corrigió y se volvió a grabar.
  - Zancada cruzada: se cambió la cámara para que se vea el cruce de la pierna.
- Animaciones: 331, en unos 13 MB.

**Selector de hora (mejora de la 2.252.0)**
- El campo de hora ahora se ve como un botón con la hora escrita («10:30 p. m.») o «Elegir hora» si está vacío. Antes se veía «--:-- --».
- «Otra hora» para una hora exacta quedó en su propia línea, junto a su etiqueta.
- Revisado en el navegador: al elegir 10:30 p. m. el botón lo muestra y el formulario guarda 22:30.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: estudio 43, ilustraciones 56, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 48.4 MB. La actualización desde la 2.252.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 8 de la lista (faltan 401 nombres).

## 28 de diciembre de 2026: versión 2.252.0, cucharadas en las recetas y selector de hora con un clic
Pedidos del dueño: «modifica los aceites, azúcares, haz la equivalencia a cucharadas ya que en gramos es difícil, más que nada para las recetas» y «los horarios también, una pequeña pestaña para ponerlos con el clic».

**Cuántas recetas hay:** 1,116.

**Cucharadas en lugar de gramos**
- Aceites, mieles, azúcares, mermelada, cremas de cacahuate y de almendra, mantequilla, mayonesa, cacao en polvo, coco rallado, semillas (chía, linaza, ajonjolí, cáñamo, girasol), salsa de soya, vinagre, mostaza y catsup se muestran en cucharadas o cucharaditas, con los gramos debajo.
  - Ejemplo: aceite de oliva 8 g → «2 cucharaditas (8 g)»; miel 21 g → «1 cucharada».
  - Las equivalencias usan el peso de una cucharada de 15 ml de cada alimento (aceite 13.5 g, miel 21 g, azúcar 12.5 g, crema de cacahuate 16 g, chía 12 g, cacao 5.5 g, etc.). 1 cucharada = 3 cucharaditas.
  - Menos de una cucharadita se redondea a cuartos (¼, ½, ¾), como los juegos de cucharas medidoras.
- Dónde se ve: la ficha de la receta, su PDF, el menú semanal, la lista de compras, el plan del día y su PDF, y el editor de dieta.
- La medida casera que se había escrito a mano se reemplaza en esos ingredientes por la calculada, para que no aparezcan dos cantidades distintas (había casos como «1 cucharaditas» o «unas gotas»).
- Hay una prueba automática nueva con 15 casos de equivalencias.

**Selector de hora con un clic**
- Al tocar cualquier campo de hora se abre una pestaña pequeña con las horas cada 30 minutos en formato de 12 horas (por ejemplo, «7:30 a. m.»). Un clic elige la hora y la pestaña se cierra.
- La lista se abre cerca de la hora típica: desayuno 8:00, comida 14:00, cena 20:00, dormir 22:30, despertar 6:30 y entrenar 18:00.
- Abajo tiene un campo para una hora exacta (por ejemplo, 7:45), un botón para borrar y otro de «Listo».
- Se usa con el teclado (flechas, Enter y Escape) y en el celular no abre el teclado.
- Dónde se ve: horarios de comida del sondeo, hora de dormir y de despertar en Hábitos, hora de síntomas y hora de entrenar en Suplementación.
- Revisado en el navegador: elegir 10:30 p. m. en Hábitos y 7:30 a. m. en el desayuno guarda la hora correcta, sin errores.

**Pruebas**
- Todas las pruebas de la app pasan sin fallas: recetas 231, menú 12, Hoy 58, navegación 464, máquinas 3D 1022 y las demás.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre.
- Paquete de 47.7 MB. La actualización desde la 2.251.0 y el actualizador de Go salen correctos.

**Lo que sigue:** tanda 7 de ejercicios (TRX, acostado de lado, zancada cruzada, equilibrio y otros).

## 28 de diciembre de 2026: versión 2.251.0, 50 ejercicios más (306 en total) y 40 % de la lista cubierta
**Tandas 5 y 6 de la ampliación (50 ejercicios):** con ficha, técnica, pose y animación propias; de la lista solo se toma el nombre.
- **Tanda 5:**
  - zancadas hacia atrás (peso corporal, mancuernas, barra y goblet), con el paso del pie derecho y el apoyo en la punta;
  - lagartijas inclinadas con agarre abierto y cerrado;
  - abdominal completo, posición hueca y elevación de piernas acostado;
  - pull-over con mancuerna y con barra;
  - patada de tríceps con mancuernas y con banda;
  - curl predicador martillo e inverso;
  - remo al mentón con barra EZ y remo con agarre neutro;
  - peso muerto desde soportes y con agarre de arranque;
  - thruster con barra y con mancuernas;
  - halo con kettlebell;
  - elevación de talones con rodillas dobladas;
  - sentadilla goblet con pausa y sentadilla frontal a tempo.
- **Tanda 6:**
  - lagartija con rodillas apoyadas;
  - curl martillo alterno y cruzado, y curl con barra a tempo;
  - press militar alterno, press de hombro a una mano, press de banca a una mano y remo al mentón a una mano;
  - con pecho apoyado en banco inclinado: remo, pájaros y elevaciones Y-T;
  - peso muerto con piernas rígidas con mancuernas;
  - puente de glúteo con banda y almeja con banda (banda dibujada sobre las rodillas);
  - encogimientos con barra por detrás;
  - en paralelas: soporte, elevación de rodillas, L-sit y piernas estiradas;
  - elevación lateral y frontal, y elevación frontal en banco inclinado;
  - press Z y press cubano;
  - elevación de talones con bajada lenta;
  - abducción de cadera de pie.
- **Cobertura de la lista:** 284 de 711 (40 %), incluidas 11 equivalencias de ejercicios que ya existían.
- **Técnica medida:** los 50 pasan sus criterios.
  - Hay criterios nuevos para la lagartija con rodillas (línea hombro-rodilla), los ejercicios alternados y los de un solo brazo, la patada de tríceps y el thruster.
  - La lagartija con rodillas se ajustó dos veces: la cadera quedaba arriba de la línea y luego las rodillas no apoyaban.
- **Pruebas:** todas las de la app, sin fallas (navegación 464, máquinas 3D 1022, recetas 231, estudio 43, ilustraciones 56, gimnasio 73 y las demás). Diagnóstico con 30 pruebas, 0 fallas y 2 avisos de siempre.
- **Animaciones:** 306, en 11.75 MB. Paquete de 47.7 MB; la actualización desde la 2.250.0 y el actualizador de Go salen correctos.
- **Lo que sigue:**
  - tanda 7: ejercicios con TRX, acostado de lado, zancada cruzada y equilibrio;
  - después, las tandas siguientes hasta completar la lista (faltan 427 nombres).

## 28 de diciembre de 2026: versión 2.250.0, 50 ejercicios más (256 en total), agarres corregidos y miniaturas más ligeras
**Pedido del dueño:** continuar con los ejercicios de la lista de MoveKit.

**Tandas 3 y 4 de la ampliación (50 ejercicios):** con ficha, técnica, pose y animación propias; de la lista solo se toma el nombre.
- **Tanda 3 (polea, máquina Smith, kettlebell y variantes sentadas):**
  - curl sentado, a una mano, martillo a una mano, con kettlebells, con agarre abierto y cerrado;
  - extensión con barra en V, extensión sobre la cabeza con barra en polea y pull-over con cuerda;
  - jalón con agarre neutro;
  - remo con kettlebell a una mano, remo en Smith, remo Pendlay y remo Yates;
  - encogimientos con kettlebells y sentado con mancuernas;
  - elevación de talones con kettlebells y en prensa;
  - elevación frontal con kettlebell y elevación lateral sentado;
  - sentadilla frontal, press militar de pie y sentado, y press cerrado en Smith;
  - press Arnold.
- **Tanda 4 (peso corporal, barra alta, piso y pierna):**
  - sentadilla frontal con mancuernas, dividida goblet, búlgara con barra y búlgara goblet;
  - buenos días e hiperextensión con mancuerna;
  - curl concentrado y curl de arrastre;
  - lagartijas diamante, plancha alta y escalador;
  - dominadas con agarre supino y abierto, dominada escapular, colgarse de la barra y elevación de rodillas colgado;
  - saltos de tijera, superman y sentadilla isométrica en la pared;
  - hidrante y patada de glúteo en cuadrupedia;
  - giro ruso con mancuerna y paseo de maleta;
  - fondos en banco y crunch inverso.
- Se descartaron 4 de kettlebell (press de banca, inclinado, sentado y el curl predicador en máquina): el visor todavía no apoya la pesa sobre el antebrazo y la máquina de predicador solo tiene barra. Se cambiaron por variantes con técnica segura.
- **Cobertura de la lista:** `data/ampliacion_cobertura.py` registra qué nombre de la lista equivale a qué ejercicio de FitBase. Van **219 de 711 (31 %)**.

**Agarres corregidos** (la figura gira el antebrazo según el patrón):
- curl martillo, martillo a una mano, inclinado martillo y martillo con cuerda: palmas enfrentadas;
- curl inverso con barra y en polea: palmas abajo;
- extensión de tríceps con barra recta (palmas abajo), con agarre inverso (palmas arriba) y con barra en V;
- remo con agarre supino.

**Equipo correcto:**
- la sentadilla goblet, las variantes goblet, los buenos días y la hiperextensión con mancuerna usan una mancuerna vertical (antes se veía una kettlebell);
- los ejercicios con disco usan un disco; en la sentadilla con disco al frente, el disco va a la altura del pecho.

**Máquinas:** los ejercicios de polea, Smith y prensa de la ampliación se graban dentro de su máquina 3D (cruce de poleas, polea alta, polea baja, Smith y prensa).

**Peso:** la miniatura del catálogo ahora es una imagen fija (el video se reproduce al estar a la vista). Pasa de ~35 KB a ~2 KB por ejercicio; las 256 animaciones pesan unos 10 MB.

**Revisor de técnica:** si una animación no carga o tiene un error de JavaScript, ahora cuenta como falla. Antes reutilizaba la medida anterior. Así se encontró un comentario que rompía una línea del visor antes de grabar.

**Medición:** los 75 ejercicios nuevos o cambiados de esta versión pasan sus criterios. Se corrigieron en el camino:
- remo Pendlay: tronco más paralelo al piso;
- press Arnold: inicio con las mancuernas frente a los hombros;
- elevación frontal con kettlebell: manos juntas;
- curl de arrastre: codos atrás;
- fondos en banco: manos en el borde y codo a 90° abajo;
- sentadilla con disco: disco a la altura del pecho y hombros sobre el pie;
- escalador: la rodilla va al pecho con el pie en el aire.

**Pruebas:**
- **App (todas sin fallas):** Hoy 58, Comer 23, recetas 231, menú 12, navegación 464, recorrido 16, Entrenar 29, estudio 43, ilustraciones 56, artículos 64, guías 23, Clientes y Admin 16, cerrar 6, Progreso 14, alimentos 17, avisos 8, gimnasio 73, gestión 31, rechazos 12, IA 19 y máquinas 3D 1022.
- **Diagnóstico:** 30 pruebas, 0 fallas y 2 avisos de siempre.
- **Actualización:** la prueba desde la 2.249.0 y la del actualizador de Go salen correctas.
- **Paquete:** 48.0 MB; antes, 49.8 MB. Pesa menos aunque tiene 50 ejercicios más, gracias a las miniaturas fijas.

**Lo que sigue:**
- más tandas, hasta completar la lista (faltan 492 nombres);
- apoyar la kettlebell sobre el antebrazo para los press con kettlebell.

## 28 de diciembre de 2026: versión 2.249.0, figura realista en todas las animaciones, técnica revisada y 50 ejercicios nuevos
**Resumen:**
- Las **206 animaciones** se grabaron con la figura realista (MakeHuman, CC0) después de revisar la técnica de cada una: medición automática más revisión a ojo de 5 cuadros por ejercicio.
- Son la animación principal de la ficha y del catálogo (`static/ilustraciones/anat/gif/`, 13.9 MB, dentro del límite de 15 MB).
- **Ampliación del catálogo** (pedido del dueño: los ejercicios de la lista de MoveKit):
  - **50 ejercicios nuevos** en dos tandas de 25: de 156 a **206**;
  - fichas, técnica, poses y animación propias;
  - de MoveKit solo se tomó el nombre.
- Faltan unos 660 de la lista: siguen en tandas de 25 por versión.

**Figura realista** (`?figura=mh` en el visor y `FIGURA=mh` en el generador; las animaciones grabadas ya la usan):
- `static/js/figura_mh.js`: misma interfaz que la figura anatómica.
  - Cada segmento copia la rotación del esqueleto del visor, con una corrección de reposo (los brazos de MakeHuman están en «A»).
  - IK de brazos: las manos conservan su posición respecto al hombro, escalada al largo del brazo. Colgado de la barra, las manos quedan fijas en ella.
  - Manos de apoyo planas en el piso (lagartija, plancha).
  - IK de piernas fuera de la postura de pie (prensa, banco, hip thrust).
  - Puño cerrado alrededor de la barra o la mancuerna, y pies planos en el piso.
- `scripts/anatomia/figura_mh.py`:
  - hombre atlético (músculo 1.0, peso 0.25, proporciones ideales, definición por región);
  - sombreado de surcos horneado;
  - 19 regiones musculares calculadas con reglas anatómicas (hueso dominante, altura, lado y orientación).
  - Se pintan en rojo con borde suave.
- Cámara por detrás en dominadas, jalón y peso muerto (`vista=auto`). Sin sombras dentadas del equipo sobre la piel.
- **Técnica de dominadas** (referencia del dueño):
  - cuelga con piernas casi rectas, juntas y puntas relajadas, con los pies lejos del piso;
  - la barra se subió a 2.32 m;
  - las manos no se mueven de la barra.
- Créditos de MakeHuman (CC0) en /creditos y en `static/anatomia3d/CREDITOS.txt`.
- Grabadas las 206 con la figura realista (`FIGURA=mh FONDO=catalogo`).

**Revisión de técnica pedida por el dueño** («verifica las animaciones, veo malas técnicas»; comparar con MoveKit):
- Los videos de cada ejercicio de MoveKit están protegidos (su servidor niega la descarga) y **no se intenta saltar esa protección**. Se compara con:
  - sus 2 muestras gratuitas;
  - los criterios profesionales (NSCA, ACSM y los libros del dueño);
  - una medición automática sobre la figura que se ve.
- `qa/tecnica_animaciones.js` mide ahora la figura realista (`FIGURA=mh`):
  - articulaciones y punto de agarre;
  - punto más bajo de la piel y qué parte del cuerpo es;
  - pies fijos al estar de pie;
  - rodillas respecto a la línea cadera-tobillo (valgo).
- `gifs_visor.js` con `HOJA=1` saca 5 cuadros de cada ejercicio para revisarlos a ojo.
- **Corregido:**
  - **Pose equivocada:**
    - curl inclinado (estaba de pie): ahora sentado en banco inclinado, con los brazos detrás del tronco;
    - puente de glúteo y puente de hombros (se hacían sobre banco): ahora en el piso;
    - plancha lateral (era una plancha normal): ahora de costado sobre el antebrazo;
    - lagartija inclinada (iba en el piso): ahora con las manos en un banco de 45 cm;
    - bicicleta reclinada (usaba la vertical): ahora con asiento bajo y respaldo.
  - **Apoyos:**
    - lagartijas: manos y pies fijos (las manos se deslizaban 11 cm), palma plana en el piso;
    - plancha sobre antebrazos: antes flotaba 12 cm;
    - dedos de manos y pies ya no se hunden en el piso: se gira la muñeca o el tobillo y, si no alcanza, se sube el tobillo;
    - el cuerpo se sube solo si el tronco atraviesa el piso.
  - **Brazos:** con equipo que sigue a la mano ya no se corrige el brazo, así que el codo se extiende completo al final del curl y del jalón.
  - **Recorrido:**
    - hiperextensión: la cabeza ya no baja al piso;
    - sentadilla búlgara: más profunda;
    - press militar con mancuernas: abajo, la mancuerna a la altura del hombro;
    - elevación lateral: arriba, la mano a la altura del hombro.
  - **Equipo que faltaba:**
    - bosu en la lagartija, la plancha y la sentadilla;
    - silla en la sentadilla a la silla;
    - cuerda para saltar;
    - banda elástica en el curl, el remo y la caminata lateral;
    - discos en la pinza;
    - en las aperturas se quitó la barra cargada del rack que estorbaba.
  - **Segunda ronda:**
    - dominadas asistidas: las manos no se sueltan de las agarraderas y la barbilla pasa la barra;
    - press inclinado en Smith: arriba, la barra queda sobre los hombros;
    - sentadilla goblet: hombros sobre el medio del pie;
    - press de hombro con mancuernas y con kettlebell: abajo, la carga a la altura del hombro;
    - elevaciones laterales: arriba, la mano a la altura del hombro;
    - planchas y postura del niño: los dedos ya no atraviesan el piso (se gira la muñeca).
  - **Zancadas y sentadilla dividida:**
    - el pie de atrás se levantaba del piso al bajar; ahora queda fijo y en la punta (IK de la pierna de atrás);
    - cámara de tres cuartos para que se vea.
  - **Subida al escalón:** el pie de atrás quedaba a la altura del cajón; ahora está en el piso.
  - **Rodillo de espuma en la espalda alta:**
    - el rodillo queda bajo los omóplatos, con las manos detrás de la cabeza y los codos al frente;
    - los pies vuelven al piso.
  - **Burpees:** los pies ya no atraviesan el piso al regresar a la plancha. Si el tobillo de la pose queda bajo el piso, se sube.
  - **Levantamiento turco:**
    - antes pasaba de acostado a de pie como una tabla rígida;
    - ahora va por fases: al codo y a la mano, puente alto, media rodilla, de pie y de regreso;
    - el pie derecho queda fijo y la pesa siempre vertical.
  - **Elevación de talones en máquina Smith:** su patrón había quedado dentro de un comentario desde la 2.248.0 y la Smith se armaba sin barra (error en el visor). Corregido.
- **Medición:**
  - de 100 de 155 ejercicios sin fallas al inicio a 146 en la segunda ronda;
  - **medición final: 200 de 206 sin fallas.** Las 6 alertas que quedan:
    - 4 son ejercicios que mueven un pie a propósito: caminata lateral, patada de glúteo, estiramiento de pantorrilla y guerrero II, al entrar en la postura. El revisor ya no los marca;
    - en el slam y la pinza con discos los pies se deslizan 3 a 4 cm (el límite es 2.5).
  - el revisor ahora también comprueba que los dos pies sigan apoyados todo el ciclo al estar de pie, medido sobre su apoyo (piso, plataforma o bosu).

**Respuesta al dueño («¿qué necesitas para algo como MoveKit?»):** el nivel de MoveKit viene de tres cosas que no se logran solo con código:
1. un modelo anatómico profesional esculpido a mano;
2. movimiento capturado de personas reales;
3. render de cine con tarjeta gráfica.

Se le propusieron dos rutas y se espera su decisión:
- **comprar MoveKit:** 319 USD hasta el 30 de diciembre. Hay que hacer privado el repositorio o servir los videos desde un servidor, porque su licencia prohíbe que se descarguen los originales;
- **ruta propia:**
  - un modelo profesional con licencia comercial (100 a 300 USD);
  - grabaciones con el celular convertidas a movimiento con una app de captura por video;
  - render en Blender en una computadora con tarjeta gráfica.

**Decisión del dueño: ruta propia.** Preparado:
- `docs/23_GUIA_GRABACION_EJERCICIOS.md`: cómo grabar (dos tomas, 3 repeticiones, ropa, luz y nombres de archivo) y piloto de 5 ejercicios.
- `scripts/movimiento/extraer_pose.py`: extrae el movimiento de un video con MediaPipe (Apache 2.0, gratis, sin cuentas) y calcula los ángulos de las articulaciones.
  - Se probó con una animación propia (curl): detectó la figura en los 93 cuadros y midió el codo de 91° a 155°. Con video del celular a 1080p será más preciso.
  - Si no alcanza, Rokoko Vision (desde 10 USD al mes) queda como respaldo.
- Modelo recomendado para comprar: «Muscle Anatomy – Ecorche Rigged» (Alexander Lashko, Blender, esqueleto con IK/FK y cada músculo por separado).
  - Licencia estándar de 99 USD (una obra comercial, hasta 2,000 ventas o 20,000 vistas al mes) o extendida de 499 USD (sin límite), según ArtStation.
  - No se pudo leer el texto de la licencia (las páginas bloquean la lectura automática): el dueño debe confirmar que permite mostrar los videos renderizados en una app de paga.
- El modelo y los videos no van al repositorio público.

**Ajuste del dueño: sin presupuesto, todo gratis.** No se compra nada:
- **Cuerpo:** modelos libres que FitBase ya tiene. La figura realista de MakeHuman (CC0) y la figura de músculos human-muscle-rig (CC BY 4.0, con su crédito), mejoradas con el render de Blender (gratis, ya instalado).
- **Movimiento:** videos del dueño grabados con su celular, convertidos con MediaPipe (gratis).
- **Render:** en el servidor de trabajo (más lento, en tandas) o en la computadora del dueño si la conecta.
- **Lo único que se pide al dueño:** grabar los 5 videos piloto y pasarlos conectando su computadora a la sesión (Remote Control, sin costo).

**Ampliación del catálogo** (pedido del dueño: «acuérdate de añadir los casi 800 ejercicios que tiene MoveKit»):
- **De dónde salen los nombres:** de la lista pública de su sitio (711 ejercicios). **Solo se toma el nombre.** La ficha la escribe FitBase con los criterios del glosario profesional:
  - músculos (el principal primero), equipo y mecánica;
  - claves de técnica;
  - pose del visor y animación.
- `data/ejercicios_ampliacion.py`: cada tanda tiene su ficha, su patrón del visor y sus atributos para la selección segura (carga axial, sobre la cabeza, suelo, equilibrio, rodilla profunda).
- **Tanda 1 (25):**
  - remos con mancuernas a dos manos y con barra supina;
  - encogimientos con barra;
  - remo al mentón con barra y con mancuernas;
  - press de hombro con agarre neutro y elevación frontal con barra;
  - aperturas en banco inclinado;
  - press francés con mancuernas;
  - curl inverso con barra y curl martillo con cuerda;
  - extensión de tríceps con agarre inverso;
  - sentadilla con mancuernas y sentadilla sumo;
  - sentadilla dividida con mancuernas y con barra;
  - peso muerto con mancuernas;
  - peso muerto rumano con mancuernas y con kettlebell;
  - peso muerto sumo con kettlebell;
  - buenos días con barra;
  - hip thrust con kettlebell;
  - puente de glúteo con barra y a una pierna;
  - elevación de talones con mancuernas.
- **Tanda 2 (25):**
  - curl de muñeca, curl predicador y curl inclinado martillo con mancuernas, y curl inverso en polea;
  - extensión con cuerda en polea y press francés con barra EZ;
  - jalón con agarre abierto y remo en polea con agarre abierto;
  - encogimientos en Smith y con banda;
  - press de banca con mancuernas en agarre neutro;
  - lagartijas con agarre abierto;
  - sentadilla con peso corporal, con pausa, a cajón y con banda;
  - subida al cajón con mancuernas;
  - peso muerto con piernas rígidas;
  - peso muerto rumano y buenos días con banda;
  - hip thrust a una pierna;
  - elevación lateral y press de hombro con banda;
  - press de hombro sentado con mancuernas y press militar sentado con barra.
- **Poses nuevas del visor:**
  - sentadilla con mancuernas;
  - sentadilla sumo;
  - sentadilla con peso corporal (brazos al frente como contrapeso);
  - sentadilla con pausa (1.5 s abajo);
  - sentadilla a cajón (muslo paralelo y tronco más inclinado);
  - buenos días (bisagra con barra en la espalda);
  - peso muerto con piernas rígidas;
  - puente a una pierna;
  - hip thrust a una pierna;
  - aperturas inclinadas;
  - remo al mentón (rotación interna del brazo, la barra pegada al cuerpo);
  - lagartija abierta;
  - press de hombro sentado y press militar sentado (con respaldo).
  - Cada una se midió con criterios propios: por ejemplo, en el remo al mentón las manos no pasan el hombro y los codos van más altos que las manos.
- **Cómo aparecen:**
  - en el catálogo, la búsqueda y para agregarlos a mano a una rutina;
  - marcados «biblioteca»: el generador automático de rutinas no los elige todavía, para no cambiar las rutinas de nadie;
  - solo llevan la animación de la figura realista: las ilustraciones fijas y el estilo estudio son de los 156 originales.
- **Catálogo y ficha:**
  - el catálogo de ejercicios tiene el estilo nuevo **«Figura»** por omisión (figura realista sobre blanco); «Estudio» e «Ilustración» siguen disponibles;
  - la ficha muestra primero la animación de la figura;
  - en los ejercicios nuevos no aparece el 3D interactivo, que el dueño pidió quitar.

**Pruebas de la 2.249.0:**
- **Pruebas de la app (todas sin fallas):**
  - Hoy 58, Comer 23, recetas 231, menú 12;
  - navegación 464, recorrido 16, Entrenar 29;
  - estilo estudio 43, ilustraciones 56, artículos 64, guías 23;
  - Clientes y Admin 16, cerrar 6, Progreso 14, alimentos 17, avisos del diario 8;
  - gimnasio 73, gestión de clientes 31, rechazos 12, IA 19, máquinas 3D 1022.
- **Diagnóstico:** 30 pruebas, 0 fallas y 2 avisos de siempre (traducciones y datos del responsable legal).
- **Actualización:** la prueba desde la 2.248.0 y la del actualizador de Go salen correctas.
- **Paquete:** 49.8 MB; antes, 37.5 MB. La diferencia son las animaciones nuevas.
- **Pruebas ajustadas al cambio:** la animación principal ahora es la de la figura; en la gestión de clientes se espera la página de resultados de las invitaciones.

**Lo que sigue:**
- tanda 3 de la ampliación (25 variantes de polea, máquinas y kettlebell) y las siguientes, hasta completar la lista;
- revisar los deslizamientos de 3 a 4 cm del slam y la pinza con discos;
- contenido continuo;
- NOM-043 pendiente;
- dominio y Stripe al final.

## 28 de diciembre de 2026: versión 2.248.0, recetas con filtros combinados y pre-entreno, 26 recetas para entrenar, flecha «Atrás», primeros pasos guiados y técnica medida
**Pedido del dueño:**
- Las animaciones deben verse como las presenta Gymvisual, con FitCron como referencia visual porque Gymvisual bloquea el acceso: figura con volumen, pero sin acabado de render.
- Por encima del modelo anatómico, la técnica debe ser correcta en todos los ejercicios. Lo que más pesa es dónde quedan los pies y las manos, y que el recorrido sea natural, como el de una persona con buena técnica.

**Revisión de técnica medida** (`qa/tecnica_animaciones.js`, herramienta nueva):
- **Qué mide:** cada animación en 24 instantes del ciclo, en el visor real. Registra manos, codos, hombros, cabeza, pecho, pelvis, caderas, rodillas y tobillos.
- **Criterios por movimiento:**
  - por dónde viaja la barra respecto al medio del pie;
  - profundidad de la sentadilla;
  - ángulo del tronco;
  - codos fijos en el curl;
  - recorrido recto en los press y la barra libre de la cara;
  - agarre;
  - en el jalón, la barra al pecho y por delante de la cara;
  - rodilla de atrás en la zancada;
  - cuerpo recto en la lagartija y la plancha;
  - extensión de cadera en el hip thrust.
- **Criterios generales:** ninguna parte del cuerpo atraviesa el piso, y simetría de los brazos.
- **Resultados:** las medidas quedan en `qa/salida/tecnica/medidas.json` y el informe en `qa/salida/tecnica/informe.md`.
- **Primera pasada:** 124 de 156 cumplen todo; 32 tienen fallas.

**Corregido hasta ahora** (los 13 cumplen todos sus criterios):
- **Peso muerto y peso muerto con kettlebell:**
  - la barra bajaba 27 cm por delante del pie: las rodillas se doblaban 109° y se adelantaban;
  - ahora las espinillas van casi verticales y la barra viaja pegada a las piernas, a no más de 10 cm del medio del pie en todo el recorrido;
  - al bajar, la cadera va atrás primero; al subir, primero se extienden las rodillas con la espalda en el mismo ángulo.
- **Peso muerto rumano:**
  - el tronco se doblaba sin llevar la cadera atrás y la barra quedaba 50 cm por delante;
  - ahora es una bisagra real: cadera atrás, rodillas suaves y brazos un poco atrás (dorsales activos), con la barra rozando los muslos hasta la rodilla.
- **Peso muerto sumo:** espinillas casi verticales y barra pegada a las piernas al bajar y al subir.
- **Press militar con mancuernas y press de hombro con kettlebell:**
  - a media subida los codos se adelantaban y las manos pasaban 33 cm por delante de la cara;
  - ahora suben en línea recta sobre el hombro (±6 cm) y terminan con los brazos extendidos sobre los hombros.
- **Press militar con barra** (pose propia):
  - usaba la pose de mancuernas, con las manos a 1.2 m;
  - ahora el agarre va justo por fuera de los hombros (61 a 71 cm);
  - la barra sale de la clavícula, pasa pegada a la cara y termina sobre los hombros;
  - los ángulos se calcularon con una búsqueda numérica sobre el mismo esqueleto.
- **Ejercicios en banco** (press de banca, cerrado, con mancuernas, en Smith, aperturas y press francés): en la 2.246.0 los pies quedaron 5 cm hundidos en el piso; ahora el tobillo queda a 9 cm, con la espinilla vertical y el pie plano.

**Estilo de catálogo** (parámetros `fondo=blanco` y `exhibidor=0`; en el generador, `FONDO=blanco`):
- fondo blanco puro;
- solo la figura y el equipo que se usa, sin exhibidores de mancuernas, pesas rusas ni árbol de discos detrás;
- el músculo trabajado en rojo y la marca FitBase.
- Se envió al dueño un ejemplo de 6 ejercicios, y 3 en GIF, para su aprobación.

**Pendiente** (fallas medidas):
- **Alguna parte atraviesa el piso:** postura del niño y perro boca abajo (manos), gato-vaca, bird-dog, burpees, levantamiento turco, patada lateral, pelota de masaje, estiramiento de flexores de cadera, crunch en polea y respiración diafragmática.
- **Detalles menores:** rodilla de atrás en la sentadilla búlgara y la barra arriba en el press inclinado en Smith.
- Después de corregir, se regrabarán las 156 con el estilo aprobado.

**Pedidos del dueño en esta versión (lista con 3 capturas) y cómo quedaron:**
- **Agua sin recargar la página:** el vaso se suma al momento en Hoy, Nutrición e Hidratación; también los hábitos. Sale un aviso breve («Vaso registrado»). Mecanismo general: formularios con `data-sin-recarga` en `static/js/app.js`; si algo falla, se envía normal.
- **Recetas:**
  - **filtros combinables:** tiempo de comida + varias etiquetas a la vez (por ejemplo desayuno + alta proteína + económica). Antes «económica» y «alta proteína» estaban en la misma lista y solo se podía elegir una;
  - **se aplican solos** al tocar una ficha o al escribir, sin botón «Filtrar», con una transición suave; la dirección se actualiza para poder compartirla;
  - **categoría «Pre-entreno»:** recetas de 150–500 kcal con carbohidratos como fuente principal (≥ 25 g y ≥ 45 % de la energía) y poca grasa (≤ 12 g);
  - al elegir Pre-entreno o Post-entreno aparece una **guía con cantidades según el peso del cliente**: antes, 0.5–1 g/kg de carbohidratos y unos 0.3 g/kg de proteína, de 1 a 3 h antes; después, 0.3–0.4 g/kg de proteína y 0.5–1 g/kg de carbohidratos en las 2 h siguientes, más agua;
  - **etiquetas rediseñadas** con fondo de color sólido suave, borde y texto oscuro (o claro en tema oscuro), un color por etiqueta.
- **26 recetas nuevas para entrenar** (lote 2.248.0, `scripts/recetas/recetas_ar.py` y `construir_ar.py`): 15 para antes y 11 para después.
  - Criterios que se verifican solos (si una receta no cumple, no se guarda nada):
    - antes: 180–450 kcal, carbohidratos ≥ 30 g y ≥ 55 % de la energía, proteína ≥ 8 g, grasa ≤ 10 g y fibra ≤ 7 g;
    - después: proteína 25–45 g de fuentes completas, carbohidratos 40–95 g y al menos 1.2 veces la proteína, grasa ≤ 15 g.
  - Base: lo que se resumió de los libros del dueño (colación de después de entrenar con hidratos rápidos y poca grasa, y unos 40 g de proteína por comida principal) y la postura de la ISSN sobre el momento de los nutrientes (Kerksick 2017).
  - **No se encontró en el proyecto un documento aparte del dueño sobre pre y post entreno.** Si lo tiene, se puede volver a enviar para ajustar los criterios.
  - Ejemplos: pan tostado con plátano, miel y yogur griego; licuado de plátano, dátil y whey; parfait de yogur griego, granola y mango; bowl de arroz, pollo y piña; picadillo de soya texturizada con arroz y elote (vegano).
  - La app llega a **1,116 recetas**.
- **Lista de compras del menú semanal, compacta:** sale de la dieta que el cliente tiene hoy (equivalentes por día × 7), con la cantidad aproximada por grupo y 2 a 4 ejemplos, más 5 compras extra recomendadas que respetan alergias y tipo de dieta. La lista por receta queda plegada (`servidor_go/compras_dieta.go`).
- **Explicaciones de cada sección con más contraste:** texto más grande y más oscuro en el recorrido de cada sección, y un gris más legible en los textos de apoyo de toda la app (claro y oscuro).
- **Flecha «Atrás» en todas las páginas** (menos en Hoy): regresa a la página anterior de FitBase; si se llegó desde fuera, va a la página principal de la sección.
- **Primeros pasos guiados con bloqueo temporal:** la primera vez que hay que registrar algo, la pantalla se oscurece y queda iluminado solo lo que hay que tocar, con una explicación breve:
  - en Hoy: «Registra tu primera comida» (paso 1 de 3) y después «Registra tu agua»;
  - en Registrar: «Escríbelo aquí» (paso 2 de 3);
  - en la sesión de entrenamiento: «Registra tu primera serie».
  - «Entendido» cierra el aviso; «Saltar la guía» lo apaga para siempre. No se encima con la guía general de bienvenida (`servidor_go/primeros_pasos.go`).
- **Orden y espacios vacíos en todas las secciones** (`qa/auditoria_espacios.js`, herramienta nueva): visita todas las páginas de cliente y profesional a 1440 px y busca huecos de 220 px o más junto a otra columna.
  - Se pasó de 36 páginas con huecos a 14. La app reparte sola las tarjetas entre columnas cuando una queda mucho más alta, y la columna corta se queda fija al bajar.
  - Las 14 que quedan se revisaron a ojo. Son huecos naturales del contenido: un día sin comidas en el diario, la lista de medidas de una sola categoría junto a la figura, y el formulario de calculadoras más alto que su resultado. No hay desorden.
- **Ficha de ejercicio, pestañas nuevas:** se quitó «3D interactivo». La animación que había pasa a la pestaña «3D», y «Animación» queda reservada para los GIF nuevos, que se mostrarán cuando estén grabados.

**Gymvisual, MoveKit y Exercise Animatic (consulta del dueño):**
- **Gymvisual por medio de FitCron, gratis:** no se hace. Sus GIF tienen derechos de autor; la vía legal es comprar su licencia.
- **Exercise Animatic:** solo 4 muestras gratis, sin una licencia clara para uso comercial. El catálogo de paga (1,650 a 2,000 videos) tiene licencia única que permite apps de paga, marca propia y no pide crédito; prohíbe que el usuario final descargue los archivos y el entrenamiento de IA. No publica el precio.
- **MoveKit** (movekit.com):
  - 711 ejercicios en su lista pública;
  - paquete completo de 711 en oferta a 319 USD hasta el 30 de diciembre (precio normal 399); paquete de gimnasio de 484 por 263 USD;
  - licencia: apps de paga, sin crédito, se puede editar y convertir; prohíbe que el usuario descargue los archivos originales y el entrenamiento de IA; una licencia por marca.
  - **Comprar es legal y copiar no.** Se estudiaron sus 2 muestras gratuitas solo para la técnica (no se publican).
- **Lo que se midió en las muestras de MoveKit:**
  - aperturas: abre en unos 1.6 s, se queda 1 s en el estiramiento, cierra en 1.6 s y descansa 1 s arriba;
  - dominadas: sube en unos 2.4 s, pausa breve arriba y baja en unos 2.8 s, con 1 s quieto al inicio y al final.
  - Nuestro ritmo, con el factor general de 1.5, ya es parecido: dominada 1.9 s de subida y 2.5 s de bajada; aperturas 2.4 s de bajada. La diferencia grande está en la figura, no en el ritmo.

**Figura realista nueva (en desarrollo, para la siguiente versión):**
- Pedido del dueño: «logra algo igual de impresionante que MoveKit y después agrega cada ejercicio de su catálogo con la técnica y la animación nuestras».
- Se encontró **MakeHuman**: malla humana, formas de cuerpo y esqueleto con pesos, todo con licencia **CC0** (uso comercial libre, sin crédito obligatorio).
- `scripts/anatomia/figura_mh.py` (nuevo) arma un cuerpo masculino atlético con piel lisa y esqueleto de 163 huesos: 13,380 vértices, 1 MB. Ya se probó girando los brazos con su esqueleto.
- **Falta:**
  - más definición muscular;
  - conectar sus huesos con las poses del visor;
  - resaltar en rojo el músculo trabajado;
  - corregir la técnica de cada ejercicio tomando MoveKit como referencia de manos, pies, torso, recorrido y ritmo, sin calcar sus cuadros;
  - grabar de nuevo.
- La grabación con el estilo de líneas se detuvo en 21 de 156 porque se va a rehacer con la figura nueva. Esas 21 no se publican.

**Pruebas de esta versión:** ver HISTORIAL. `qa/prueba_recetas.js` usa ahora el programa indicado en FITAPP_BIN, y su revisión de la lista vegana lee el texto aunque la tarjeta esté fuera de la pantalla.

## 28 de diciembre de 2026: versión 2.247.0, revisión de las 156 animaciones, estación de dominadas y programa con menos texto
**Revisión visual de las 156 animaciones:**
- Se armaron 7 hojas con dos cuadros de cada animación (inicio y mitad del movimiento) para buscar fallas a simple vista.
- **Corregido en esta versión:**
  - **Dominadas y elevación de piernas colgado:** la barra flotaba en el aire. Ahora va sobre una estación con dos postes y patas en el piso.
  - **Escenario de los ejercicios con equipo de mano:** el generador ponía el exhibidor de mancuernas, de barras o de pesas rusas como si fuera una máquina, y eso ocultaba el banco o el apoyo del ejercicio. Ejemplo: en el remo con mancuerna a una mano, la rodilla y la mano se apoyaban en el aire. Ahora esos ejercicios dibujan su propio escenario junto al exhibidor.
  - **Animaciones desactualizadas:** se regrabaron las 156 con el visor actual. Algunas no tenían correcciones que el visor ya traía.
- **Pendiente** (fallas vistas que necesitan más trabajo):
  - **Falta el accesorio:** bosu en lagartija, plancha y sentadilla sobre bosu; banco o pared en lagartija inclinada; silla en sentadilla a la silla; pared en el lanzamiento a la pared; cuerda en saltar la cuerda; banda en los ejercicios con banda.
  - **Pose:** la plancha lateral se ve como plancha normal; la bicicleta reclinada es igual a la estática; en hiperextensiones la cabeza baja casi al piso.
- Archivos: `static/js/visor3d.js` (estación de dominadas) y `scripts/anatomia/gifs_visor.js` (escenario con equipo de mano).

**Programa con menos texto:**
- **Revisión profesional** (programa y dieta): arriba solo lo que hay que corregir o revisar. Las reglas que se cumplen quedan plegadas en «Ver las reglas que se cumplen» y la explicación va detrás de «ⓘ».
- **Volumen semanal por músculo:** cada músculo ocupa dos líneas en vez de tres («Pecho 12 · 2×/sem» con su barra). El detalle sale al pasar el cursor; la fórmula y las citas van detrás de «ⓘ».
- **Rutina propuesta por la IA** y **Músculo protagonista:** una línea cada uno; el detalle va detrás de «ⓘ».
- Pruebas:
  - guías y revisión profesional: 23/0;
  - Entrenar: 29/0;
  - IA: 19/0.
  - Esas tres pruebas usan ahora el programa indicado en FITAPP_BIN.

## 28 de diciembre de 2026: versión 2.246.0, piernas correctas en los ejercicios acostados en banco
Primera corrección de técnica después del piloto en Blender.
- **Antes:** en el press de banca, las aperturas y el press francés, los muslos bajaban 35° y las rodillas se doblaban 95°. Los pies quedaban metidos bajo el final del banco y las piernas parecían colgar.
- **Ahora:** los muslos van casi horizontales y abiertos a los lados (cadera −20° y 24° de apertura), con la rodilla a 72°. La espinilla baja casi vertical y los pies quedan **apoyados en el piso a los lados del banco**, como se enseña para tener base firme. Las medidas de la figura son muslo 48 cm y espinilla 45 cm, con la cadera a 60 cm del piso.
- **Se regrabaron 6 animaciones:** press de banca (barra, mancuernas, cerrado y en máquina Smith), aperturas con mancuernas y press francés con barra.
- El material de animaciones queda en 13.66 MB (límite: 15 MB).
- Archivo: `static/js/visor3d.js` (press_banca, aperturas y press_francés).

## 28 de diciembre de 2026: versión 2.245.0, artículos con menos texto, y resultado del piloto de animaciones en Blender
**Artículos:**
- La lista mostraba los 527 artículos con su resumen completo: una página de más de 52 mil píxeles de alto, con 188 párrafos largos. Era la página con más texto de la app según una medición de todas las rutas: palabras, párrafos largos y altura.
- Ahora muestra **24 a la vez** con el resumen en dos líneas. Un botón «Ver más artículos» agrega otros 24 y conserva la búsqueda, la categoría y el nivel de evidencia.
- La página baja a unos 3,600 píxeles.
- El encabezado se acorta a «527 artículos · con fuentes y en PDF».
- Archivos: `articulos.go` y `articulos.html`.
- Prueba: `qa/prueba_articulos.js` usa ahora el programa indicado en FITAPP_BIN y tiene una revisión nueva (24 a la vista y «Ver más»): 64/0.

**Piloto de animaciones en Blender (3 ejercicios):**
- Qué se hizo: cada cuadro de la animación del visor (figura con su pose y la máquina) se exporta a Blender y se renderiza con luz de estudio de tres lámparas, sombra suave en el piso, oclusión ambiental entre músculos y fondo blanco. Lleva la marca «FitBase» abajo a la derecha. Todo es material propio: no se usa ninguna imagen ni modelo de terceros.
- **Cabeza clara, corregida.** Los huesos, los tendones y la cabeza del modelo comparten un material blanco que en el estudio claro se veía como una mancha. Ahora pasan a un gris oscuro (0.16), parejo con el cuerpo.
- Resultado: sentadilla con barra, press de banca y jalón al pecho, a 480 px; de 40 a 80 KB cada uno en mp4 o webp. Se le enviaron al dueño junto con una lámina comparativa (actual contra nuevo).
- **Evaluación honesta:**
  - El render mejora la luz, las sombras y el volumen.
  - La **técnica (las poses) es la misma del visor**, y es lo que el dueño criticó. Ejemplo: en el press de banca las piernas cuelgan al final del banco en vez de apoyar los pies a los lados.
  - Para llegar al nivel de Gymvisual hay que corregir primero las poses, ejercicio por ejercicio (con capturas de FitCron solo como referencia visual), y después renderizar.
- **Costo de rehacer los 156:**
  - unos 7 a 8 minutos por ejercicio con 4 núcleos, es decir, unas 20 horas de cómputo;
  - en tandas, sin pasar de 15 MB en total.
- **Siguiente paso:** espera la opinión del dueño sobre el estilo. Mientras tanto se corrigen las poses con más fallas.

## 28 de diciembre de 2026: versión 2.244.0, tablero del gimnasio, último respaldo y «Cerrar FitBase»
Con esta versión quedan aplicadas las 8 pantallas del rediseño aprobado.

**Gimnasio · Tablero:**
- Cuatro indicadores con ícono, como en el prototipo:
  - ingresos del mes, con los gastos;
  - socios vigentes, con los nuevos;
  - entradas de hoy, con los ingresos del día;
  - **vencen esta semana**, que lleva a la lista «Por vencer».
- La utilidad y el ingreso recurrente quedan en una línea debajo; la utilidad sale en rojo si es negativa.
- La gráfica de ingresos y gastos (6 meses) y «De dónde viene el dinero» van en dos tarjetas del mismo tamaño.
- Por vencer, Vencidos e Inventario bajo van en tres tarjetas parejas. Antes eran una columna larga junto a una angosta.
- Recepción (personal sin acceso al dinero) ve los mismos indicadores sin los montos.
- Archivos: `gimnasio.go` y `gimnasio.html`.

**Administración:** la tarjeta de versión muestra el **último respaldo de datos** (la copia más reciente en `respaldos/`), como pedía el prototipo.

**«Cerrar FitBase» (pendiente desde la 2.242.0):**
- Quien abre FitBase con FitBase.exe no ve ninguna ventana y no tenía cómo apagarlo.
- Ahora, en «Yo → Preferencias → Programa», aparece el botón **Cerrar FitBase**. Solo se muestra cuando FitBase corre con el lanzador y desde la misma computadora; desde otro equipo de la red la ruta responde 403.
- Al usarlo, el servidor guarda, muestra «FitBase se cerró» y se apaga. Después, el lanzador termina.
- Archivo: `servidor_go/cerrar.go`.

**Prueba antigua corregida:**
- La prueba del gimnasio fallaba desde la 2.241.0: el botón «Entendido» del recorrido por módulo también coincide con «form button.pri» y la prueba lo presionaba en lugar de «Crear mi gimnasio».
- Ahora la prueba marca el recorrido como visto antes de empezar y pasa 73 de 73 (72 de antes y 1 nueva).

**Pruebas:**
- Gimnasio: 73/0. La revisión nueva confirma que «Vencen esta semana» coincide con la lista.
- Clientes y Administración: 16/0, con la revisión nueva del respaldo.
- «Cerrar FitBase»: prueba nueva `qa/prueba_cerrar.js` con 6 revisiones. Sin el lanzador, el botón no aparece y la ruta da 403. Con el lanzador, el botón aparece, la página confirma el cierre, el servidor termina con código 0 y deja de responder.

## 28 de diciembre de 2026: versión 2.243.0, Entrenar, Progreso, Yo, Clientes y Administración como en el rediseño aprobado
Se siguen aplicando, pantalla por pantalla, el rediseño aprobado (prototipo «FitBase rediseño») y la regla de menos texto y filas parejas. No se quitó ninguna función.

**Entrenar · Sesión de hoy:**
- Arriba, en dos tarjetas:
  - el modelo anatómico con los músculos de la sesión, su resumen («Pecho, espalda, hombro, bíceps y tríceps») y la duración estimada;
  - la lista de ejercicios con palomitas redondas (meta, carga sugerida y series hechas), un anillo «N de M ejercicios» y el botón «Empezar» o «Continuar sesión», que lleva al primer ejercicio pendiente. Al terminar todo, el botón lleva a recuperación.
- **Esta semana:** barras con las series de cada día.
- **Menos texto:**
  - el calentamiento y la técnica de cada ejercicio, y la explicación de RIR, e1RM y tempo, van detrás de «ⓘ»;
  - el cambio de fecha y día queda plegado en «Cambiar día».
- Archivos: `servidor_go/sesion_resumen.go`, `entrenamiento.go` y `sesion.html`.

**Progreso, en filas parejas:**
- Encabezado corto, con los dos PDF como botones.
- Peso a todo lo ancho, con **selector de periodo** (1 semana, 1 mes, 6 semanas o 90 días) y la fórmula detrás de «ⓘ».
- **Cuatro tarjetas iguales:**
  - cintura, cadera y brazo con su cambio desde la primera medida (de las mediciones; la cintura también del registro diario);
  - retos con anillo de completados y logros.
  - Sin datos, cada tarjeta invita a medir o a ver retos; no se inventa nada.
- Fuerza a todo lo ancho: 6 ejercicios a la vista y «Ver los N ejercicios».
- Tonelaje y la gráfica de fuerza en dos tarjetas del mismo tamaño. Así desaparece la columna alta junto a una tarjeta corta.
- Etiquetas de los días en fichas, con su explicación detrás de «ⓘ».
- Archivos: `servidor_go/progreso_tarjetas.go`, `progreso.go` y `progreso.html`.

**Yo:**
- Tarjeta de perfil en una fila: avatar, «nivel · objetivo», lo que falta (con enlace) y un anillo «Perfil completo al X %».
  - El porcentaje sale de 8 partes: datos básicos, objetivo, nivel, días, salud, medidas, alimentación y equipo.
- **Tus datos:** filas con ícono de color, el valor actual (objetivo, nivel, días por semana, alimentación, sexo del modelo y sondeo) y una flecha para cambiarlo.
- Archivos: `servidor_go/yo_resumen.go`, `navegacion.go` y `yo.html`.

**Clientes (modo profesional):**
- Tres indicadores arriba: clientes, por atender y en línea ahora.
- **Prioridad de hoy:** hasta 5 clientes que necesitan atención. Cada uno muestra el motivo (alerta de salud, días sin registrar o aviso del plan) con un punto rojo o ámbar, la barra de adherencia y un botón «Escribir» que abre directamente el formulario para escribirle.
- Los filtros, la búsqueda y las fichas de siempre quedan debajo, sin cambios.
- Archivos: `servidor_go/coach_prioridad.go`, `coach_panel.go`, `coach.html` y `coach_cliente.html`.

**Administración:**
- Encabezado corto («Todo desbloqueado · versión X»), con la explicación detrás de «ⓘ».
- **Estado en tres tarjetas:**
  - el último diagnóstico con semáforo (verde, ámbar o rojo, y aviso si es de otra versión);
  - los pendientes (transferencias, ARCO, comentarios, errores y datos legales), cada uno con enlace;
  - la versión instalada, que lleva a Actualizaciones.
- Las 11 herramientas pasan de una fila de botones a un **mosaico con ícono**.
- Los 7 indicadores van en una sola fila.
- Se corrigió el ícono del encabezado de Administración: salía un cuadro blanco.
- Archivos: `servidor_go/admin_resumen.go`, `admin.go`, `navegacion.go` y `admin.html`.

**Pruebas:**
- Clientes y Administración: prueba nueva `qa/prueba_clientes_admin.js` con 15 revisiones. Revisa indicadores, prioridad con motivo, que «Escribir» llegue al formulario, estado, que las 11 herramientas abran, indicadores en una fila, ícono del encabezado y el celular sin desplazamiento.
- Entrenar: 8 revisiones nuevas. Una fila por ejercicio; cada fila lleva a su ejercicio; barras de 7 días. Al completar las series del primer ejercicio, se marca su palomita, el anillo dice «1 de N» y «Continuar» salta al siguiente.
- Progreso: prueba nueva `qa/prueba_progreso.js` con 14 revisiones, sin datos y con datos. Revisa periodo, medidas con su cambio (−3.5 cm y +1.0 cm), retos 1 de 1, fuerza plegable, tarjetas de la misma altura por fila y el celular sin desplazamiento.

## 28 de diciembre de 2026: versión 2.242.0, FitBase compacto, sin Python y con instalador .exe
Pedido del dueño: entregar FitBase de forma compacta y limpia, con versiones sin tanto peso ni tantos archivos, sin lo que ya no depende de Python, sin la basura de versiones anteriores, y con un `.exe`.

**¿Qué depende todavía de Python?** Nada para usar FitBase: desde la 2.75.0 todo lo atiende el servidor Go. Python solo queda en el equipo de desarrollo (generadores de contenido, constructores de recetas y artículos, pruebas). Ya no viaja a la computadora del dueño.

**Paquete compacto** (`scripts/crear_paquete.py`):
- Solo lleva lo necesario para funcionar: `VERSION`, `static/`, `idiomas/`, los iniciadores e instaladores y `LEEME.md`. El servidor ya trae dentro sus plantillas y datos.
- Antes: 2,673 archivos y 41.7 MB. Ahora: **1,940 archivos y 35.7 MB**. Casi todo lo que pesa son las animaciones de los ejercicios.
- Trae `fitbase.paquete`, la marca del paquete compacto, y un `servidor_go/main.go` mínimo para que los actualizadores anteriores (2.241.0 y antes) lo acepten.
- Trae `retirar.txt` con lo que el paquete viejo traía y ya no se usa: 26 archivos de Python sueltos, `templates/`, `data/`, `modulos/`, `scripts/`, `qa/`, `docs/`, el código fuente de Go, `requirements*.txt` y el entorno `.venv`.

**Limpieza al arrancar** (`servidor_go/limpieza.go`):
- Borra lo que lista `retirar.txt`. Nunca toca la base, las fotos, los comprobantes, los respaldos de la base, la clave secreta ni la configuración.
- Deja solo los **2 respaldos de código más recientes**. Antes cada actualización guardaba uno de unos 40 MB y nunca se borraban.
- No corre en el equipo de desarrollo (marca `.desarrollo`).
- El programa ya no necesita `app.py` para encontrar su carpeta: busca `VERSION` y `static/`.

**Iniciadores e instaladores sin Python:** `iniciar_*` e `instalar_*` ya no crean ni usan el entorno de Python de respaldo.

**`.exe` para Windows:**
- **`FitBase.exe`:**
  - abre FitBase con doble clic, sin la ventana negra, y abre el navegador;
  - si FitBase ya está abierto, solo abre el navegador;
  - tras una actualización se reinicia solo;
  - lo que escribe el servidor queda en `respaldos/fitbase.log`.
- **`FitBase-Instalador.exe`:** un solo archivo de unos 59 MB que trae todo (el paquete, el servidor y `FitBase.exe`).
  - Instala sin internet y sin permisos de administrador en `%LOCALAPPDATA%\FitBase`.
  - Crea los accesos «FitBase» en el Escritorio y en el menú Inicio, y abre FitBase.
  - Si ya hay una instalación, actualiza el programa y deja los datos como están.
- Se probó la misma lógica compilada para Linux: instalación nueva, arranque con el lanzador y reinstalación conservando fotos y base. **No se pudo probar en Windows real** desde aquí.

**Publicación y peso del repositorio:**
- El repositorio de GitHub ya pesa 12.3 GB porque cada versión guardó en el historial su zip y sus 5 programas. El historial no se reescribe: las reglas del proyecto prohíben borrar datos históricos.
- Se intentó publicar como Release de GitHub para no guardar archivos pesados en el historial, pero la sesión no tiene permiso para crear Releases (403). `scripts/publicar_release.py` queda listo por si el dueño las habilita.
- Mientras tanto se sigue publicando en el repositorio: el zip compacto (más chico) en `versiones/` y los programas en `binarios/`.
- `FitBase-Instalador.exe` queda en `binarios/` con un enlace fijo y solo se vuelve a subir cuando cambie el instalador o en versiones importantes. Instalado, FitBase se actualiza solo a la versión más reciente.

**Pruebas:**
- **Actualización real desde la 2.241.0 con su programa viejo: CORRECTA.** Se retiraron los archivos viejos, incluido `.venv`; los datos sembrados (fotos, comprobantes, clave, `legal.json`, `pagos.json` y el respaldo de la base) siguieron intactos; quedaron 2 respaldos de código; `/app` y `/recetas` respondieron desde Go.
- Actualizador Go: CORRECTA (su revisión de paquete ahora acepta el marcador compacto).
- Navegación 464/0 y diagnóstico 30 pruebas, 0 fallas y 2 avisos.

## 28 de diciembre de 2026: versión 2.241.0, Ejercicios en galería de GIF, «Mi plan» con menos texto y recorrido por módulo
Pedidos del dueño:
- «que no se vean tan amontonados», con el orden de fitcron.com/exercises y GIF como los de las páginas de referencia;
- menos texto y mejor equilibrio en toda la página;
- recetas sugeridas más visuales, con un color por tiempo de comida;
- un recorrido breve para las personas nuevas.

**Ejercicios: galería de GIF propios.**
- **Animaciones con fondo claro:** el generador (`scripts/anatomia/gifs_visor.js`) graba ahora por omisión con fondo blanco cálido, la figura gris y el músculo trabajado en rojo, como las referencias de Kovo y FitCron. Con `FONDO=negro` se graba el estilo estudio anterior.
  - El visor acepta `fondo=claro` solo en modo de captura y usa una paleta propia (gris #cfd1d6 y rojo #e2311d).
  - Se rehicieron las 156 animaciones con nuestro modelo y nuestras máquinas. No se copió ningún archivo de otras páginas.
- **Galería al estilo de catálogo:**
  - tarjetas iguales: 8 por fila en computadora grande y 4 en el celular;
  - en cada tarjeta, una franja de color por dificultad, el grupo muscular arriba, la animación cuadrada sobre fondo claro y solo el nombre abajo;
  - el equipo y los músculos secundarios siguen en la ficha de cada ejercicio;
  - se muestran 48 al entrar y un botón para ver todos.
- **Dificultad nueva**, calculada con los atributos del catálogo. Se filtra con botones y se conserva al cambiar de grupo.
  - Avanzado: técnica compleja (9 ejercicios).
  - Principiante: máquinas guiadas y aislamientos sin equilibrio, impacto ni carga sobre la columna (94).
  - Intermedio: el resto (53).
- **Menos renglones de botones:** dificultad y estilo de animación van en una sola fila. En el celular, el botón de filtros queda junto al buscador.

**«Mi plan» con menos texto y filas parejas:**
- Tus metas del día: 4 tarjetas con ícono de color, el dato grande y una línea.
- Ajuste semanal automático en una sola línea.
- Reparto y hábitos: 4 datos en fila con ícono; las citas van detrás de «ⓘ».
- Dieta SMAE a todo lo ancho; la explicación del semáforo va detrás de «ⓘ».
- **Recetas para tu reparto:** cada tiempo de comida con su color (desayuno ámbar, comida verde, colación rosa, posentreno naranja y cena índigo). Cada receta lleva:
  - el dibujo de su tiempo;
  - las kcal en grande y los minutos;
  - la barra de proteína, carbohidratos y grasa.
- El dibujo de las recetas se volvió una pieza compartida (`_receta_dibujo.html`), que usan Recetas y Mi plan.

**Decisiones del dueño sobre los GIF (28 de diciembre):**
- El dueño pidió copiar los GIF de FitCron con nuestra marca de agua. **No se hizo:** son obra de otros y ponerles nuestra marca los presentaría como propios. Eso expone a FitBase a reclamos y a que retiren la app.
- También decidió **no comprar licencias** y crear los nuestros parecidos. Eso sí es legal: se usan nuestro modelo, nuestras máquinas y nuestro render, con detalles propios (paleta, ángulos y marca de agua «FitBase»).
- El dueño considera que la técnica del modelo 3D del navegador no alcanza el nivel de Gymvisual.
- **Referencia visual:** el catálogo de FitCron (752 ejercicios) se estudia solo con capturas en el área temporal, para ver ángulos, posturas inicial y final y músculos marcados, y como lista de ejercicios por agregar (los nombres no tienen dueño). La página de Gymvisual bloquea las visitas automáticas (403).

**Piloto de render profesional en Blender (en curso):**
- Se instaló Blender 5.3.1 como módulo de Python (`bpy`) en el área temporal.
- **Camino:**
  1. Cada cuadro sale del visor real de FitBase: la figura ya posada y la máquina, exportadas a GLB.
  2. Blender lo renderiza con Cycles: luz de estudio de tres áreas, fondo blanco, sombra suave en el piso, oclusión ambiental en los surcos musculares y el rojo del músculo menos plano.
  3. Se compone sobre blanco con la marca de agua «FitBase» y se codifica en mp4 y webp.
- **Primera prueba (sentadilla):** la anatomía se marca y las sombras son suaves, al nivel de un render profesional; cerca de 11 s por cuadro de 480 px.
- **Siguiente:** piloto de 3 ejercicios completos para que el dueño compare. Si lo aprueba, se rehacen los 156 y se amplía el catálogo.

**Recorrido breve por módulo (nuevo, sin JavaScript):**
- La primera vez que alguien entra a Hoy, Entrenar, Comer, Progreso, Yo o al modo profesional, arriba aparece una franja de 3 pasos con íconos y el color del módulo: qué es, qué puedes hacer y cómo se usa.
- «Entendido» lo guarda en el perfil (`intro_vistos`) y regresa a la misma página.
- El botón «?», junto a la ubicación, lo vuelve a mostrar.
- También ofrece la guía completa.
- Archivos: `servidor_go/intro.go`, la ruta `POST /intro-visto` y `base.html`.

**Pruebas:**
- estudio 38/0 (6 revisiones nuevas de la galería), ilustraciones 56/0, recorrido por módulo 16/0 (prueba nueva `qa/prueba_intro.js`);
- Comer 23/0, Hoy 58/0, recetas 231/0, Entrenar 21/0, navegación 464/0 y máquinas 3D 1022/0;
- diagnóstico 30 pruebas, 0 fallas y 2 avisos;
- material de animaciones: 14.3 MB, bajo el límite de 15 MB.

## 28 de diciembre de 2026: versión 2.240.0, Comer y Hoy como en el rediseño aprobado
Primer paso para aplicar el rediseño aprobado en toda la app (ver la comparación más abajo). No se quitó ninguna función.

**Comer (Mi plan):** arriba de lo que ya tenía la página va la pantalla Comer del prototipo, con los datos reales del día:
- **Hoy:**
  - plato ilustrado y anillo grande con las kcal del día y la meta;
  - «Te faltan…» o «Pasaste tu meta»;
  - barras de proteína, carbohidratos y grasas consumidos contra su meta.
- **Comidas:** los tiempos del plan (3, 4 o 5 comidas) y cualquier otro que ya tenga algo registrado.
  - Con algo registrado: qué comiste y sus kcal.
  - Sin registrar: una receta sugerida para tu reparto y el botón **«Registrar»**, que abre Registrar comida con ese tiempo ya elegido (nuevo parámetro `?tiempo=`).
- **Agua:** los vasos de tu meta (con el tamaño de vaso que elegiste), los tomados en azul, **«+1 vaso»** sin salir de la página y un enlace a las demás opciones de agua.

**Hoy:** debajo del modelo y los anillos van las cuatro tarjetas del prototipo, en lugar de las listas de texto «Comidas de hoy» y «Pendientes»:
- **Agua:** vasos y «+1 vaso», que regresa a Hoy.
- **Comer:** plato, kcal y lo que falta, las tres barras de macros y los tiempos del día como fichas (verdes los registrados), con «Registrar comida».
- **Peso:** el último peso, el cambio en las últimas 6 semanas y su línea. Si no has registrado hoy, el botón «Registrar peso».
- **Sueño:** lo dormido anoche y las barras de los últimos 7 días. Si falta, el último registro y «Registrar sueño».
- Cada tarjeta muestra una palomita cuando lo del día ya está hecho.
- Siguen abajo «Entrenamiento de hoy» y, si lo hay, el mensaje del entrenador con «Responder».

**Archivos:**
- `servidor_go/comer_hoy.go` y `servidor_go/hoy_tarjetas.go` (nuevos);
- `nutricion.go`, `diario.go` y `hoy.go`;
- plantillas `nutricion.html` y `dashboard.html`;
- estilos en `escritorio.css`, en claro y oscuro, respetando «reducir movimiento» y sin imprimirse.

**Pruebas:**
- Comer: 6 revisiones nuevas (plato, anillo y macros; suma de kcal; comidas con sus kcal; «Registrar» con su tiempo; vasos; «+1 vaso»).
- Hoy: se actualizó a las cuatro tarjetas y revisa que «+1 vaso» regrese a Hoy.
- Resultados: Comer 23/0, Hoy 58/0, navegación 464/0, Entrenar 21/0, recetas 231/0 y diagnóstico 30 pruebas, 0 fallas y 2 avisos.

## 28 de diciembre de 2026: comparación del rediseño aprobado con la app y nuevos pedidos del dueño
**Rediseño aprobado (prototipo «FitBase rediseño», 2.96.0):** el dueño aclaró que el rediseño era para toda la app. Se compararon las 8 pantallas del prototipo con la app real (cuenta demo, computadora, tema claro).

**Sí se aplicó en toda la app:**
- barra lateral translúcida con cada sección en su color;
- encabezados, transiciones y entrada de tarjetas;
- inicio con el modelo anatómico, los cuatro anillos y el «% de tu día».

**Lo que falta, pantalla por pantalla:**

| Pantalla | Qué trae el prototipo y la app no tiene |
|---|---|
| Hoy | Debajo del modelo: tarjetas de agua (8 vasos y «+1 vaso»), comida (plato, kcal y macros), peso (línea de 6 semanas) y sueño (barras de 7 días). Hoy se ven listas de texto con «pendiente». |
| Entrenar | El modelo con los músculos de la sesión, la lista de ejercicios con palomitas redondas y un anillo «3 de 5 ejercicios», «Continuar sesión» y las barras de la semana. Hoy la sesión es de tarjetas con mucho texto. |
| Comer | Plato ilustrado, anillo grande de kcal, barras de proteína, carbohidratos y grasas, comidas del día con «Registrar» y vasos de agua. Hoy abre con números del plan y la dieta SMAE. |
| Progreso | Selector de periodo (1 semana, 1 mes, 6 semanas o todo), tarjetas de cintura, cadera y brazo con su cambio, y retos con anillo y nivel. Hoy: indicadores y gráfica de peso. |
| Yo | Tarjeta de perfil con «perfil completo al 80 %» en anillo y filas con ícono de color y el valor actual (objetivo, nivel, sondeo, alergias y sexo del modelo). Hoy: mosaico de botones sin valores. |
| Clientes | Tres indicadores (clientes, por atender y activos hoy) y la lista «Prioridad de hoy», con punto de prioridad, motivo, barra de adherencia y botón «Escribir». Hoy: panel grande de filtros y tarjetas extensas. |
| Gimnasio | Indicadores del mes (ingresos, socios vigentes, entradas de hoy, vencen esta semana) y gráfica de ingresos contra gastos de 6 meses. |
| Administración | Tarjeta de estado: versión instalada, «al día», diagnóstico 30 de 30, último respaldo, usuarios nuevos y avisos legales. Hoy: botones e indicadores. |

**Plan:** se aplica por versiones, sin quitar ninguna función:
1. Comer y las tarjetas de Hoy.
2. Ejercicios con el orden pedido.
3. Paquete compacto y `.exe`.
4. Entrenar, Progreso, Yo, Clientes, Gimnasio y Administración.

**Ejercicios (pedido del dueño):** los ve amontonados y quiere el orden de FitCron (fitcron.com/exercises). Se estudiaron capturas de esa página sin guardar ni usar nada suyo:
- rejilla de tarjetas iguales, 8 por fila en computadora y 4 en celular;
- el GIF grande sobre fondo claro, con el músculo que trabaja en rojo;
- una franja de color por dificultad, el grupo muscular arriba y solo el nombre abajo;
- buscador y filtros.

FitBase hará su versión con sus GIF propios. Copiar los GIF de FitCron, Kovo o Gymvisual no es legal sin licencia. Las opciones con licencia (de pago) se dejan a decisión del dueño: MoveKit, Envato Elements, WorkoutLabs (dibujos 2D) y Gymvisual.

**Paquete compacto y `.exe` (pedido del dueño):**
- **Python:** el programa ya no lo usa para funcionar desde la 2.75.0; todo lo atiende el servidor Go. Python solo queda como herramienta de desarrollo (generadores, constructores de recetas y artículos, pruebas), en el equipo de trabajo, no en el del dueño.
- **Qué pesa el paquete 2.239.0:** 2,673 archivos y 41.7 MB.
  - Animaciones e imágenes de ejercicios: 32 MB.
  - Archivos de desarrollo que no hacen falta para usar FitBase: 217 de Python, plantillas viejas, scripts, pruebas, documentación y código fuente.
- **Se hará:**
  - un paquete solo con lo necesario;
  - limpieza de esos archivos viejos al actualizar, sin tocar nunca la base de datos, las fotos ni la configuración;
  - un `FitBase.exe` para Windows.

## 28 de diciembre de 2026: versión 2.239.0, subida a escalón, remo a una mano, goblet, sumo, hip thrust y pies que no se deslizan

Con el mismo método de medición se encontraron cinco poses que no correspondían a su ejercicio y se corrigieron:
- **Subida a escalón:** usaba la pose de la zancada, sin escalón. Ahora el pie izquierdo queda fijo sobre un cajón de 45 cm (`pieY`). Desde el pie derecho en el piso, la pierna de adelante empuja hasta quedar de pie sobre el cajón y la rodilla derecha sube al frente. El visor, la figura y el generador de ilustraciones aceptan un pie de adelante sobre una altura.
- **Remo con mancuerna a una mano:** usaba el remo con barra a dos brazos. Ahora la rodilla y la mano izquierdas apoyan sobre el banco (a 0.44 y 0.43 m), con el tronco paralelo al piso. El codo derecho sube junto al cuerpo hasta llevar la mancuerna a la cadera, con una sola mancuerna en la mano derecha (accesorio nuevo `mancuerna_der`).
- **Sentadilla goblet (mancuerna y kettlebell):** heredaba los codos altos de la sentadilla frontal y la pesa quedaba a la altura de la cara. Ahora va al centro, pegada al pecho, con los codos abajo.
- **Peso muerto sumo:** usaba la pose del convencional. Ahora la postura es abierta con las puntas afuera, el tronco más erguido y las manos por dentro de las rodillas. La barra arranca desde el piso (23 cm) y los pies quedan fijos (0.46 m de apertura arriba y abajo).
- **Hip thrust (barra y Smith):** la barra flotaba 32 cm sobre la cadera, encima del abdomen. Ahora las manos la sostienen sobre el pliegue de la cadera.

**Mejoras del motor:**
- **Giro del muslo:** la figura y el generador de ilustraciones aceptan el giro del muslo (`hip[2]`). En la sentadilla (−10°) y el peso muerto (−9°), el muslo gira un poco hacia afuera al bajar. Antes el tobillo se cerraba 7 cm porque la espinilla se inclinaba hacia dentro; ahora el pie no se mueve y la rodilla queda sobre el tobillo.
- **Pies centrados:** en las poses de pie, la figura se centra para que sus pies apoyados queden donde el maniquí tiene los suyos. Ninguna diferencia entre las articulaciones de la figura y las del maniquí puede deslizar los pies; medido: z = 0 en todo el recorrido.
- Se rehízo el material de todos los ejercicios con esas poses.

**Contenido:**
- **20 desayunos nuevos** (lote 2.239.0, `scripts/recetas/recetas_aq.py`), en la categoría con menos recetas: shakshuka, tacos de tofu revuelto, sincronizada integral, tortilla española ligera, pan francés integral, tazones de yogur y de requesón, burrito de huevo, muffins de huevo, licuado, huevos a la mexicana, sope horneado, quesadillas integrales, huevo pochado y tostadas. Van de 266 a 429 kcal. Los macros y las etiquetas los calcula el constructor con los valores de la base. El constructor detectó y obligó a corregir cinco problemas antes de guardar: dos etiquetas de proteína que no llegaban al mínimo, un nombre repetido y dos ingredientes con valores distintos a la base. Ya son **1,090 recetas**.
- **10 artículos de Suplementos** (bloque 48, `data/articulos_inv47.py`):
  - preentrenos de varios ingredientes (Harty 2018);
  - azafrán y ánimo (Marx 2019);
  - vitamina D y testosterona (Lerchbaum 2017);
  - CBD en el deporte (McCartney 2020);
  - colágeno con vitamina C (Shaw 2017);
  - zinc y testosterona (Te 2023);
  - momento de la creatina (Ribeiro 2021);
  - magnesio para los calambres (Garrison 2020);
  - CLA con ejercicio (Liang 2023);
  - arginina (Viribay 2020).
  Se descartaron un estudio ya citado y uno que solo describía creencias. Las 10 citas se comprobaron en PubMed, sin avisos. Ya son **734 artículos**.

**Pruebas:**
- recetas 231/0, artículos 63/0, máquinas 3D 1022/0, estudio 32/0, ilustraciones 56/0, navegación 464/0 y Entrenar 21/0;
- diagnóstico 30 pruebas, 0 fallas y 2 avisos;
- material de animaciones dentro del límite de 15 MB;
- **auditoría completa: 0 hallazgos** en 420 páginas (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, con 344 enlaces revisados sin problemas. La anterior fue sobre la 2.232.

## 28 de diciembre de 2026: versión 2.238.0, lagartijas con las manos fijas, zancada estática y sentadilla búlgara con banco

Se midieron con el mismo método (posición de manos, codos, cadera, rodillas y tobillos al inicio, a la mitad y al final):
- **Lagartijas (piso, TRX, bosu y pared):** las manos iban 41 cm por delante de los hombros, se movían entre el inicio y el final y se hundían 4 cm en el piso. Ahora quedan fijas en el piso bajo los hombros (1 cm de diferencia entre arriba y abajo), con los pies en punta. El pecho baja hasta unos 20 cm del piso, con los codos a ~45° del tronco.
- **Zancada (con mancuernas y en Smith):** el cuerpo se deslizaba 19 cm, porque el visor centraba el punto medio entre los pies. Ahora el pie de adelante queda fijo (`pieZ`) y define la altura, y el de atrás queda en punta en el mismo lugar arriba y abajo (−0.56 y −0.55 m). La rodilla de atrás baja a 10 cm del piso. La regla nueva vale para el visor, la figura anatómica y el generador de ilustraciones.
- **Sentadilla búlgara:** usaba la pose de la zancada, con el pie de atrás en el piso. Ahora tiene su propia pose, con el empeine de atrás sobre un banco de 46 cm. Ese tobillo queda fijo a 0.55 m de alto, calculado con las medidas de la pierna (muslo 0.48 m y espinilla 0.45 m).
- **Peso muerto rumano:** ya estaba correcto (barra a 62 cm, bajo la rodilla, con la cadera atrás y las rodillas casi rectas).
- Se rehízo el material de 8 ejercicios.
- **Pendiente detectado:** la «Subida a escalón» usa la pose de la zancada y no tiene escalón.

**Pruebas:** máquinas 3D 1022/0, estudio 32/0, ilustraciones 56/0, navegación 464/0, entrenar 21/0 y diagnóstico 30/0.

## 28 de diciembre de 2026: versión 2.237.0, bancos dentro de la Smith, press inclinado en Smith y patada de glúteo en máquina

**Banco en la máquina Smith (error que ya existía).** En el press de banca en Smith y en el press inclinado en Smith la figura quedaba en el aire: la escena de la máquina oculta el banco genérico de la pose y la Smith no traía uno propio. Ahora, si la figura va acostada o reclinada (cadera por debajo de 0.8 m), la Smith pone el banco según el ángulo del tronco:
- banco plano de 1200 × 300 mm a 450 mm;
- o banco inclinado a 35°, con respaldo y asiento.

**Press inclinado en Smith.** Usaba la pose del press plano. Ahora tiene su propia variante del press inclinado. Como la barra de la Smith solo sube y baja en vertical, arriba las manos quedan sobre el mismo punto donde la barra toca la parte alta del pecho (hombro a 103°, medido).

**Patada de glúteo en máquina (ejercicio y equipo nuevos):**
- **Pose asimétrica:** tronco a 45° con los antebrazos horizontales sobre el cojín y la pierna izquierda de apoyo casi recta. La derecha empieza con la rodilla al frente y empuja hacia atrás y arriba hasta extender la cadera, sin arquear la espalda baja.
- **Equipo:** base de 1730 mm, cojín para los antebrazos con agarraderas, plataforma para el pie de apoyo y una palanca con plataforma para el pie y disco, que sigue el tobillo de la pierna que trabaja. Medidas de Titan Fitness Plate-Loaded Kickback (1727 × 991 × 1689 mm) y Precor Glutebuilder Pendulum Kickback (1730 × 1520 × 1400 mm).
- Ya son **46 equipos con modelo 3D**.
- Se rehízo el material de la patada de glúteo y de los dos press en Smith.

**Pruebas:** máquinas 3D 1022/0 (46 equipos), estudio 32/0, ilustraciones 56/0, navegación 464/0, entrenar 21/0 y diagnóstico 30/0.

## 28 de diciembre de 2026: versión 2.236.0, lote 3 de máquinas: sentadilla péndulo, belt squat, crunch en máquina y press declinado

**Ejercicios nuevos** (`data/ejercicios.py` y `data/animaciones.py`), cada uno con su pose, imágenes, videos y animación:
- **Sentadilla péndulo:** tronco recargado unos 20° y hombros que bajan casi en vertical, hasta pasar la paralela.
- **Sentadilla con cinturón (belt squat):** la carga va en la cadera, así que el tronco queda más erguido que con barra (55 % de la inclinación). Las manos sujetan la correa.
- **Crunch en máquina:** sentado, con las manos en las agarraderas junto a los hombros. La columna se enrolla y la cadera casi no se mueve.
- **Press declinado en máquina:** sentado, empuja hacia el frente y abajo; los brazos terminan unos 25° bajo la horizontal.

**Equipos en 3D**, con diseño propio y medidas de fichas públicas:

| Equipo | Largo × ancho × alto (mm) | Fichas |
|---|---|---|
| Sentadilla péndulo | 2410–2634 × 1140–1420 × 1670–2060 | Hammer Strength Pendulum-X, Nautilus, Skelcore y AlphaFit |
| Belt squat | 1100–1980 × 1250–1820 × 1030–1500 | Hammer Strength, Nautilus y Pro Series |
| Crunch en máquina | 1260–1330 × 1170–1190 × 1480–1620 | Life Fitness Insignia y Signature, Precor Resolute |
| Press declinado de palanca | 1000–1450 × 1630–1700 × 1680–1730 | Hammer Strength Iso-Lateral Decline y MTS |

**Cómo se mueve cada uno:**
- **Péndulo:** el brazo cuelga de un eje colocado a la misma distancia de la espalda arriba y abajo (mediatriz del recorrido), así que el respaldo y las hombreras acompañan la espalda en todo el arco. El visor ahora calcula también la posición de la espalda en el punto final (`espalda1`).
  - La primera versión copiaba la pose de la hack, que baja en línea recta, y el respaldo se separaba de la espalda; se rehízo la pose.
- **Belt squat:** la palanca sube y baja con la cadera y la correa llega al cinturón.
- **Crunch:** los brazos giran a la altura de la espalda baja siguiendo las manos y la pila sube.
- **Press declinado:** reutiliza el press de palanca con un eje más alto y una base más corta.

Ya son **45 equipos con modelo 3D**.

**Error atrapado por las pruebas:** al agregar el ancla de la espalda en el punto final, quedó en la misma línea que el ancla de la plataforma de la prensa de piernas y la anuló, así que la prensa no montaba. Se separaron las dos líneas antes de publicar.

**Pruebas:** máquinas 3D 1000/0 (45 equipos), estudio 32/0, ilustraciones 56/0, navegación 464/0, entrenar 21/0 y diagnóstico 30/0.

## 28 de diciembre de 2026: versión 2.235.0, press de banca hasta el pecho, press inclinado a la parte alta del pecho, aperturas y face pull

**Cómo se midió.** Se midió la superficie real del pecho de la figura acostada (vértices del esternón ya deformados por la pose, `pecho.js` en el área temporal) y se comparó con la altura de la barra en el punto más bajo. Se midieron también el hombro, el codo y las manos en seis poses más.

**Correcciones:**
- **Press de banca (barra, mancuernas, cerrado, Smith):** el pecho de la figura acostada está a 0.78 m. Antes, en el punto más bajo, la barra se quedaba unos 15 cm arriba del pecho y sobre el cuello (media repetición). Ahora toca la parte baja del pecho (barra a 0.80 m), con los codos bajo la línea del hombro, como en la referencia.
- **Press inclinado:** heredaba la pose del plano y, con el torso a 35°, la barra habría bajado al abdomen. Ahora tiene su propio punto bajo: la barra toca la parte alta del pecho, 5 cm bajo la línea de los hombros, a la misma altura sobre el torso que en el plano.
- **Aperturas:** las mancuernas iban 17 cm hacia la cabeza, sobre la cara. Ahora suben sobre el pecho y bajan en arco hasta la altura del pecho, sobre la línea de los hombros.
- **Face pull (polea y banda):** las manos terminaban 30 cm detrás del hombro. Ahora quedan junto a la cabeza, a la altura de los ojos, con los codos altos.
- **Ya estaban correctos:** el remo sentado (agarre al abdomen y codos 10 cm detrás del torso), los fondos (bajan 27 cm hasta el brazo paralelo) y la extensión de tríceps (codos fijos al costado).
- Se rehízo el material de los 10 ejercicios afectados.
- **Pendiente detectado:** el «Press inclinado en máquina Smith» usa la pose del press plano. Necesita un banco inclinado dentro de la Smith.

**Pruebas:** estudio 32/0, ilustraciones 56/0, máquinas 3D 912/0, navegación 464/0, entrenar 21/0 y diagnóstico 30/0.

## 28 de diciembre de 2026: versión 2.234.0, brazos medidos contra las referencias y 7 artículos de recuperación y sueño

**Técnica 3D (con el método de la 2.233.0).** Medimos en la figura la posición del hombro, el codo, la muñeca y los nudillos al inicio y en el punto final, y la comparamos con las referencias:
- **Curl con barra (y en polea):** la barra terminaba 8 cm por encima del hombro, a la altura de la barbilla. Ahora llega a la altura del hombro, con los codos junto al cuerpo.
- **Elevación lateral (y en polea):** las manos subían 9 cm por encima del hombro. Ahora llegan justo a la altura del hombro.
- **Press de hombro con mancuernas, barra o kettlebell:** al inicio la muñeca quedaba 17 cm por dentro del codo y, arriba, los brazos en «V». Ahora el antebrazo queda vertical abajo, con los codos un poco bajo el hombro, y arriba los brazos casi verticales, con las mancuernas juntas sobre la cabeza.
- **Jalón al pecho (abierto, cerrado y con banda):** la barra se quedaba 23 cm sobre el hombro, a la altura de los ojos. Ahora baja a la barbilla y la parte alta del pecho, con los antebrazos verticales y los codos abajo y atrás. Más abajo el antebrazo tendría que inclinarse, por el largo del brazo de la figura.
- **Ya estaban correctos:** la prensa (rodilla de 85° a 6°), la extensión de pierna (de 92° a 5°) y el hip thrust. El pie de atrás al inicio de la zancada se apoya en la punta, como en una postura abierta real.
- Se rehízo el material de los 15 ejercicios afectados.

**Artículos (bloque 47, Recuperación y sueño, la categoría con menos artículos).** Son 7 artículos nuevos y la app llega a 719:
- pesas y sueño (Kovacevic 2018);
- botas de compresión neumática (Overmayer 2018);
- cafeína y sueño según la dosis y la hora (Gardiner 2025);
- siestas en adultos mayores (Souabni 2022);
- horario regular para dormir (Chaput 2020);
- intervenciones de sueño en deportistas (Bonnar 2018);
- crioterapia de cuerpo entero (Rose 2017).

Se descartaron 13 estudios ya citados y 9 temas que repetían un artículo existente. Las 7 citas se comprobaron en PubMed con `scripts/articulos/revisar_articulos.py`, sin avisos.

**Pruebas:** artículos 62/0, estudio 32/0, ilustraciones 56/0, máquinas 3D 912/0, navegación 464/0, entrenar 21/0 y diagnóstico 30/0.

## 27 de diciembre de 2026: versión 2.233.0, técnica 3D al nivel de las referencias (pies, cadera, ritmo y encuadre) y auditoría completa

**Pedido del dueño:** analizar bien los modelos de FitCron y Kovo (pies, manos, cadera, movimientos suaves y realistas) para perfeccionar los nuestros. También: «verifica la posición de los pies, tiene los talones levantados en comparación con otros modelos».

**Cómo se analizó:** se compararon cuadro por cuadro 12 animaciones de referencia de Kovo con las nuestras: press de banca, sentadilla, peso muerto, jalón, remo en polea, press de hombro, curl, zancada, hip thrust, talones, remo inclinado y elevación lateral. Las referencias se descargaron solo para estudiarlas en el área temporal; no se suben al repositorio ni se usan en la app. Se midió:
- la postura en el inicio y en el punto final;
- el perfil de velocidad (diferencia entre cuadros);
- la altura del talón, de la punta del pie y de las manos en la figura 3D.

**Qué se encontró:**
1. **Pies:** la figura anatómica copiaba el ángulo del tobillo del maniquí antiguo, y sus articulaciones no están alineadas igual. Un ajuste de «equilibrio» además giraba el tobillo. Resultado: en el peso muerto el talón quedaba levantado unos 18°, en la sentadilla la punta subía unos 22° y, de pie, la planta quedaba de 4 a 10 cm bajo el piso.
2. **Espalda:** de pie, toda la inclinación del tronco salía de la columna con la pelvis vertical, así que la espalda se veía redondeada en el peso muerto, el remo y la sentadilla. En las referencias la pelvis gira sobre la cadera y la espalda queda neutra.
3. **Peso muerto:** la barra solo bajaba a 62 cm (sobre la rodilla). En la referencia arranca desde el piso.
4. **Zancada:** la espinilla de atrás quedaba inclinada hacia arriba y el pie flotaba 23 cm.
5. **Ritmo:** en las referencias cada fase dura unos 2.5 s, con una sola curva de velocidad en forma de campana y una pausa corta en cada extremo. Las nuestras subían en 0.8 s, como un golpe, y bajaban con dos o tres «jalones», porque cada tramo entre poses tenía su propia aceleración.
6. **Encuadre:** la figura ocupaba menos de la mitad del cuadro. Los controles no dejaban acercar la cámara a menos de 2 m y la caja de encuadre era la de la pose de reposo.

**Qué se corrigió:**
- **Pies planos** (`static/js/figura_anatomica.js` y `scripts/anatomia/pagina.js`). Cada pie que pisa (de pie, sentado en el banco, hip thrust, crunch) queda con la planta horizontal, y el cuerpo se sube para que la planta toque el piso. De pie, el pie que queda más alto (el de atrás en la zancada) se apoya en la punta con el talón arriba. Medido: planta a 23.8° del tobillo a los dedos en todas las poses, igual que en la pose de reposo, y altura mínima de la figura en 0.
- **Bisagra de cadera** (`movimiento()` en `static/js/visor3d.js`). En las poses de pie, el 70 % de la inclinación del tronco la gira la pelvis y la columna conserva el 30 %. El ángulo del tronco y de los muslos no cambia, pero la espalda queda neutra.
- **Peso muerto desde el piso.** Pose calculada con las medidas de la figura (muslo 48 cm, espinilla 45 cm, brazo 56 cm): las manos bajan a 24 cm y los discos apoyan en el piso.
- **Zancada:** la rodilla de atrás queda a unos 10 cm del piso y el pie de atrás en la punta.
- **Ritmo:** los ejercicios de fuerza van 1.5 veces más pausados (ciclos de 5 a 6 s). Los balísticos (swing, clean, slam, wall ball, burpee) y los cíclicos (caminar, cuerda, elíptica) conservan su ritmo. Cada fase es una sola curva de velocidad en forma de campana; las poses intermedias solo marcan el camino.
- **Encuadre de las animaciones** (`scripts/anatomia/gifs_visor.js`). Se proyectan las esquinas de cada pieza y la forma real de la figura en cada pose, y la cámara se acerca hasta que el conjunto ocupa el 84 % del cuadro. Se quitaron el límite de 2 m y la inercia de la cámara entre cuadros, y la duración máxima sube a 9 s para no cortar los ciclos.
- **Excepción:** en las poses donde el tobillo es el movimiento (elevación de talones de pie, sentado y en Smith, puntas, estiramiento de pantorrilla, saltar la cuerda) y en las cíclicas (caminar, bicicleta, elíptica, remo, escaladora), se respeta el ángulo del tobillo. La prueba de estudio lo detectó: la miniatura de la elevación de talones sentado pesaba menos de 3 KB porque casi no se movía.
- Se generaron de nuevo las ilustraciones, la vista anatómica, las miniaturas, los videos y las 151 animaciones.

- **Peso:** las miniaturas animadas pasan a 10 cuadros por segundo y q 55. El material de las animaciones queda en 13.3 MB, bajo el límite de 15 MB.

**Pruebas:** máquinas 3D 912/0, ilustraciones 56/0, estudio 32/0, navegación 464/0, entrenar 21/0 y diagnóstico 30/0.

**Auditoría completa** (`qa/auditoria_completa.js`, sobre la 2.232.0): **0 hallazgos**. Se revisaron 840 páginas en tres perfiles (cliente, profesional y público), computadora y celular, temas claro y oscuro, 1,491 apartados con contenido y 341 enlaces sin problema.

## 27 de diciembre de 2026: versión 2.232.0, tres poses corregidas y sus equipos: pantorrilla sentado, banco de hiperextensión y banco olímpico inclinado

**Qué se encontró:** tres ejercicios tenían en el visor 3D una pose que no correspondía a su máquina:
- la **elevación de talones sentado** se animaba de pie;
- las **hiperextensiones** eran una bisagra de pie;
- el **press inclinado con barra y con mancuernas** era plano.

Las animaciones antiguas ya tenían poses correctas, pero el visor y las fichas no las usaban.

**Qué se hizo:**
- **Poses nuevas en el visor** (`talones_sentado`, `hiperextension` y `press_inclinado`), las mismas que ya estaban ajustadas en `scripts/anatomia/pagina.js`. Los cuatro ejercicios se asignaron a ellas en `data/animaciones.py`. El press inclinado en Smith sigue en su máquina.
- **Pantorrilla sentado de palanca:** asiento bajo, escalón para las puntas, agarraderas y una palanca con cojín que sigue las rodillas y lleva discos a los dos lados. Medidas de Hammer Strength, Signature Series y EXCEED (1240–1475 × 765–840 × 845–1120 mm).
- **Banco de hiperextensión a 45°:** cojín de cadera, plataforma, rodillos para los talones, columna inclinada y agarraderas. Medidas de Body-Solid GHYP345 y Powertec (1267–1346 × 737–869 × 909–914 mm).
- **Banco olímpico inclinado:** respaldo a 35°, asiento, postes con ganchos a dos alturas detrás de la cabeza, reposapiés y porta discos. Entrega la barra olímpica detallada. Medidas de Precor DBR0410, Signature Series, Body-Solid Pro Clubline y Magnum (1700–2060 × 1260–1740 × 1450–1600 mm). Es el banco inclinado de la imagen del dueño.
- Se generaron otra vez las imágenes (figura y vista anatómica), miniaturas, videos y animaciones de la elevación de talones sentado, las hiperextensiones y los dos press inclinados.
- Ya son **41 equipos con modelo 3D**.

**Pruebas:** máquinas 3D 912/0 (41 equipos), ilustraciones 56/0, estudio 32/0, navegación 464/0, entrenar 21/0 y diagnóstico 30/0.

## 27 de diciembre de 2026: versión 2.231.0, primer lote de máquinas de palanca: jalón, remo, press de hombro e hip thrust

**Por qué:** son máquinas de palanca con discos del catálogo de Kovo y FitCron que FitBase no tenía. Todas tienen diseño propio y genérico, con el kit de detalle.
- **Pieza común para brazos de palanca:** cada brazo es rígido y gira en su eje. Su largo se toma de la primera posición real de la mano (o de la cadera), así acompaña a la figura en todo el recorrido. El eje se coloca en la mediatriz del recorrido de la mano, de modo que el arco coincide con el movimiento.
- **Jalón de palanca con discos:**
  - eje alto al frente, columnas y viga, asiento, rodillos para los muslos y dos brazos con agarradera, porta discos y disco;
  - medidas de Hammer Strength Iso-Lateral Wide Pulldown (1800 × 1120 × 2010 mm).
- **Remo de palanca con apoyo de pecho:**
  - eje arriba de las manos y discos junto a las agarraderas, por fuera del cuerpo;
  - medidas de los remos de discos Iso-Lateral Row, Low Row, High Row y D.Y. Row (1270–1630 × 1220–1550 × 1320–2030 mm).
- **Press de hombro de palanca:**
  - eje detrás del respaldo y brazos que suben en arco;
  - medidas de Precor DPL0550, Cybex, Hammer Iso-Lateral y Life Fitness (1320–1550 × 1370–1680 × 1240–1850 mm).
- **Hip thrust en máquina:**
  - respaldo para la espalda alta, plataforma para los pies, agarraderas y una palanca con cojín sobre la cadera y discos a los dos lados;
  - medidas de Hammer Glute Drive, Precor Hip Thrust Elite y TKO (1646–1960 × 1255–1700 × 932–1300 mm);
  - su GIF sigue siendo el de la barra, porque el ejercicio se llama «Hip thrust con barra»; la máquina se ve en su ficha.
- **Curl predicador:** ahora usa la barra Z detallada (antes, la genérica). Se generó otra vez su animación.
- **Visor:** el banco bajo genérico ya no aparece cuando la máquina trae el suyo.
- Ya son **38 equipos con modelo 3D**.

**Pruebas:** máquinas 3D 846/0 (38 equipos), estudio 32/0, navegación 464/0 y diagnóstico 30/0.

## 27 de diciembre de 2026: versión 2.230.0, cuatro equipos de la imagen del dueño: banco ajustable, banco con desarrollador de piernas, colchoneta y barra Z

**Por qué:** el dueño volvió a mandar su imagen de 21 equipos como guía para las máquinas. Casi todos ya existían; faltaban estos cuatro. Se hicieron con diseño propio y genérico, con el kit de detalle y el acabado de la imagen (tubo gris acero y cojines oscuros).
- **Banco ajustable (plano, inclinado y declinado):**
  - columna central, patas, respaldo con escalera de ajuste de 7 muescas, asiento, ruedas y asa;
  - entrega mancuernas hexagonales detalladas para el press con mancuernas;
  - medidas dentro de Body-Solid GFID100B, Force USA Pro, Titan e IRONAX: 1295–1780 × 597–716 × 432–483 mm.
- **Banco olímpico con desarrollador de piernas:**
  - cojín de 1100 mm, postes con ganchos a tres alturas y desarrollador con eje en la rodilla y rodillos dobles que siguen los talones en el curl femoral acostado;
  - medidas de la ficha de Body-Solid Best Fitness (1727 × 1041–1067 × 1448–1473 mm).
- **Colchoneta plegable** de tres paneles con uniones y asas: 1829 × 610 × 51 mm, la medida común de 6 × 2 pies y 2 pulgadas. Se usa en el crunch en el suelo; la figura queda sobre la espuma.
- **Barra Z con su soporte:**
  - barra de 47 pulgadas (1194 mm) con curvas en el agarre, mangas, discos de 10 kg y collarines (fichas de Force USA y RitFit);
  - soporte con ganchos y una barra de repuesto;
  - el soporte no tiene ficha de referencia y sus medidas se marcan como aproximadas.
- Ya son 34 equipos con modelo 3D. Se generaron otra vez las animaciones del press con mancuernas, el crunch en el suelo y el curl con barra Z.

**Pruebas:** máquinas 3D 758/0 (34 equipos), estudio 32/0, navegación 464/0 y diagnóstico 30/0.

## 27 de diciembre de 2026: versión 2.229.0, animaciones grabadas desde el visor 3D con las máquinas detalladas

**Qué pidió el dueño:** GIF propios con el mismo nivel de detalle que los de Kovo y FitCron.

**Cómo se hizo:** en lugar de rehacer cada máquina dentro del generador, las 151 animaciones se graban ahora desde el **visor 3D real** (`scripts/anatomia/gifs_visor.js`). Así salen con la figura anatómica, el músculo trabajado en rojo con brillo y las máquinas con el kit de detalle de la 2.228.0, en el estilo estudio (tema oscuro, fondo negro).
- Cada ejercicio se dibuja en la ficha de su máquina: primero la máquina cuyo ejercicio principal es ese y después cualquiera del catálogo que lo liste. Si no usa máquina, se toma solo el equipo de mano detallado (barra, mancuernas o pesa rusa), y su banco o apoyo se dibuja con cojines acolchados.
- **Visor:**
  - `?ej=<slug>` muestra otro ejercicio con la misma máquina;
  - `?solo=1` oculta la máquina y deja su equipo de mano;
  - `?captura=1` pone fondo negro, quita el piso y deja que el generador dibuje cada instante sin depender del reloj.
- **Formato:** MP4 de 480 × 480 a 20 cuadros por segundo y miniatura WebP animada de 200 × 200 (5.9 MB en total). La cámara se encuadra con lo que ocupan la figura y el equipo en todo el recorrido.
- Se corrigió un caso: la elevación de talones de pie se dibujaba en la prensa (que espera una plataforma) y ahora usa la máquina de pantorrilla.

**También en esta versión: 20 cenas más** (`scripts/recetas/recetas_ap.py`, lote 2.229.0). Las cenas eran el tipo con menos recetas (200); ahora tienen 220 y la app llega a **1,070 recetas**.
- Van de 235 a 462 kcal: 5 vegetarianas (3 veganas) y 15 con carne o pescado.
- Algunas: tostadas horneadas de tinga, crema de poro sin crema, ensalada de nopal asado con camarón, tortitas de atún con avena, omelette de claras con salmón ahumado, res con brócoli y ajonjolí, tofu a la mexicana, pozole de hongos, espagueti de calabaza con boloñesa de lenteja, salmón con puré de coliflor y pollo en pipián verde.
- Las tostadas se hornean con tortilla de maíz, porque la «tostada horneada» tiene valores distintos en las recetas y en la base. El ajo y las especias van en los pasos.

**Pruebas:** estudio 32/0, recetas 226/0, máquinas 3D 670/0, ilustraciones 56/0, navegación 464/0 y diagnóstico 30/0.

**Pendiente:** en el curl predicador la barra todavía es la genérica del visor; se reemplazará por la barra detallada. Siguen las máquinas nuevas (banco ajustable, banco con desarrollador de piernas, colchoneta, barra Z y las de palanca).

## 27 de diciembre de 2026: versión 2.228.0, máquinas con detalle profesional, press de pecho de palanca con discos y auditoría sin hallazgos

**Qué pidió el dueño:** máquinas, GIF y modelo con el mismo nivel de detalle que las ilustraciones de Kovo y FitCron, «lo más profesional posible». No se copian archivos ni modelos de esos sitios: tienen derechos de autor de quien los hizo. Se estudió su nivel de detalle y su catálogo, y FitBase construye sus propias versiones.

**Qué se estudió:**
- El catálogo de Kovo tiene 4,363 ejercicios en 12 tipos de equipo; en máquinas son 287. Su estilo: estructura gris de tubo rectangular con ángulos y refuerzos, cojines negros acolchados, discos olímpicos con borde y buje, y luz suave con contornos limpios.
- La diferencia con FitBase no era de capacidad: sus máquinas están modeladas pieza por pieza y las nuestras usaban cajas y cilindros simples.

**Qué se hizo (kit de detalle, se aplica a las 29 máquinas a la vez):**
- **Tubos** con esquinas redondeadas (extrusión con radio de ~22 % del lado menor), en vez de cajas de arista viva.
- **Cojines acolchados** con bordes redondeados y bisel, en asientos, respaldos, atriles y rodilleras.
- **Discos olímpicos** con perfil torneado: borde grueso, cara rebajada y buje con labio.
- **Pila de pesas** con placas biseladas, vástago selector y pasador con jaladera.
- **Contorno fino** en las aristas, como en las ilustraciones técnicas.
- **Entorno de estudio propio** (caja clara con tres paneles de luz) para que el acero y el vinil tengan reflejos suaves.
- **Tema claro:** estructura en gris acero y cojines negros, para que se lean los volúmenes.

**Máquina nueva: press de pecho de palanca con discos** (diseño propio y genérico):
- bastidor en A con cartabones;
- eje alto sobre el punto medio del recorrido de las manos, así el brazo es rígido y sigue a la mano;
- dos brazos independientes con agarradera neutral, porta discos y disco de 20 kg;
- asiento ajustable y porta discos de almacenamiento.

Sus medidas están dentro de las fichas de Precor DPL0540, Hammer Strength Iso-Lateral Bench Press y Cybex: 1100–1530 × 1500–1750 × 1320–1830 mm. Ya son 30 máquinas con modelo 3D.

**Auditoría completa (sobre la 2.227.0):** 0 hallazgos en 840 páginas y 341 enlaces.

**Pruebas:** máquinas 3D 670/0 (30 máquinas, computadora y celular), ilustraciones 56/0, estudio 32/0, navegación 464/0 y diagnóstico 30/0.

**Lo que sigue:**
1. GIF propios con las máquinas detalladas: cada ejercicio con su máquina del catálogo, no cajas simples.
2. Máquinas de palanca nuevas por lotes: press inclinado y declinado, jalón, remo, press de hombro, sentadilla péndulo, belt squat, sissy squat, hip thrust, prensa de pantorrilla, extensión de espalda, hiperextensión inversa, crunch y patada de glúteo.
3. Lote de cenas.

## 27 de diciembre de 2026: versión 2.227.0, 10 artículos nuevos de Ganar músculo

**Por qué Ganar músculo:** era la categoría de investigación con menos artículos (67). Ahora tiene 77 y la app suma **712 artículos**.

**Bloque 46 (`data/articulos_inv45.py`):** todos los estudios son de 2017 a 2023, comprobados en PubMed (título, autores, año, DOI y PMC) y con cifras del resumen oficial. Se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app.
- **Descartados por estar ya citados:** Roberts 2020 (diferencias por sexo), Lamon 2021 (sueño y síntesis de proteína), Morton 2018 (proteína) y Hagstrom 2020 (mujeres).
- En el estudio de lagartijas, el resumen repite por error las cifras del pecho de un grupo en el otro; por eso no se usaron.
- La revisión de Slater sobre el superávit no trae cifras en el resumen; se citan solo sus conclusiones.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Cualquier forma de entrenar con pesas da músculo | Currier, BJSM 2023 | 178 y 119 ensayos: todo funciona para crecer; cargas altas para fuerza máxima |
| Entrenamiento alemán 10 × 10 | Amirthalingam, JSCR 2017 | 10 series no superan a 5; sugieren de 4 a 6 por ejercicio |
| Pirámides y drop sets | Angleri, EJAP 2017 | Con el mismo volumen: 7.5 a 7.8 % de crecimiento en los tres métodos |
| Rest-pause | Prestes, JSCR 2019 | Misma fuerza; muslo 11 % frente a 1 % (estudio pequeño) |
| Pérdida de velocidad de 20 % frente a 40 % | Pareja-Blanco, SJMSS 2017 | Misma fuerza con 40 % menos repeticiones; con 40 % crece más parte del cuádriceps |
| Lagartijas o press ligero | Kikuchi, JESF 2017 | Mismo crecimiento y fuerza con carga parecida |
| Pesas después de los 75 años | Grgic, Sports Med 2020 | Más fuerza (también en mayores de 80) y más músculo |
| Mayores: pesas con proteína | Liao, AJCN 2017 | Más masa magra y más fuerza de piernas con proteína |
| El momento de la proteína | Wirth, J Nutr 2020 | La masa magra sube igual sin importar el horario |
| Superávit para ganar músculo | Slater, Front Nutr 2019 | Ayuda, pero el superávit ideal no está comprobado |

**Pruebas:** artículos 61/0 (con la revisión del bloque 46), navegación 464/0 y diagnóstico 30/0.

## 27 de diciembre de 2026: versión 2.226.0, 20 comidas más

**Por qué:** terminado el 3D, se vuelve al contenido. Entre las comidas predominaban los bowls, los tacos y la pechuga con arroz, así que este lote suma platillos distintos. Las comidas pasan de 201 a 221 y la app llega a **1,050 recetas**.

**Lote 2.226.0** (`scripts/recetas/recetas_ao.py` y `construir_ao.py`): de 402 a 605 kcal; 7 vegetarianas (5 veganas) y 13 con carne o pescado.
- **Mexicanas:** sopa de tortilla con pollo, caldo tlalpeño con garbanzo, tlacoyos de frijol con nopales, fajitas de arrachera, muslos de pollo con verdolagas, pechuga con flor de calabaza y elote, tilapia a la talla y tacos de setas al pastor (vegana).
- **Pescados:** salmón sobre lentejas guisadas, atún sellado con ensalada de nopal y sardinas en salsa de tomate con arroz.
- **Vegetales:** curry de garbanzo y coliflor, pasta integral con brócoli y garbanzo, fideos de arroz con tofu y berenjenas rellenas de lenteja.
- **Otras:** pollo al ajillo con champiñones, lomo con piña al horno y camote, wrap de pollo con hummus, calabacitas rellenas de pavo y moros con cristianos con huevo.

**Ajustes:**
- Una receta repetía el nombre de otra que ya existía, así que se renombró a «Salmón a la plancha sobre lentejas guisadas».
- El queso panela tiene valores distintos en las recetas y en la base. Para no modificar datos históricos, se usó queso fresco.
- El ajo, el comino y el epazote se indican en los pasos.

**Pruebas:** recetas 221/0 (con 6 revisiones nuevas del lote), navegación 464/0 y diagnóstico 30/0.

## 27 de diciembre de 2026: versión 2.225.0, sentadilla hack a 45°: las 29 máquinas del catálogo ya tienen modelo 3D

**Qué se hizo:**
- **Pose nueva de la sentadilla hack:** el tronco va recargado en el respaldo a unos 50° y los pies adelante, en la plataforma. Antes era casi una sentadilla vertical que no correspondía a la máquina.
  - La pose se ajustó con mediciones de la figura para que la cadera baje en la misma línea que la espalda (trayectoria a 50°, tronco a 49.6°). Así la espalda se desliza por los rieles, como en la máquina real.
- **Máquina en 3D:**
  - estructura fija: rieles a 50°, bastidor, postes traseros, base de 2.1 m, plataforma inclinada 15°, topes de seguridad y porta discos de almacenamiento;
  - carro que sigue la espalda en cada cuadro: respaldo, hombreras, asas y porta discos.

  Medidas dentro de las fichas: Hammer Strength ≈ 2160 × 1550 × 1530 mm y BodyKore CF2175 ≈ 2057 × 1397 × 1626 mm.
- **Animación del ejercicio y vista 3D de la ficha** con rieles, plataforma y un respaldo que acompaña la espalda (`respaldo` en la pose, también en `scripts/anatomia/pagina.js`). Se generaron otra vez sus imágenes, miniaturas, videos y animación estudio.
- Con esta versión, **las 29 máquinas y equipos del catálogo tienen su modelo 3D**. La prueba ahora revisa que una dirección inexistente no muestre visor.

**Lo que sigue:** volver al contenido (bloques de artículos y lotes de recetas) y la auditoría cada 5 versiones.

## 27 de diciembre de 2026: versión 2.224.0, banco predicador y suspensión TRX en 3D; curl predicador sentado

**Qué se hizo:**
- **Banco predicador (Scott) en 3D** con base, asiento ajustable a 470 mm, perilla, atril a 48°, soporte del atril, apoyos para la barra, regatones y niveladores. Medidas generales dentro de los rangos de las fichas públicas: 920–1070 mm de largo, 737–940 mm de ancho y 864–910 mm de alto (Precor DBR0202, Body-Solid GPCB329B, Gymgear Elite).
- **Curl predicador con pose propia:** la persona va sentada, con el tronco algo inclinado y la parte de atrás del brazo apoyada en el atril; solo se mueve el codo (de 14° a 125°). Antes usaba el curl de pie. Se generaron otra vez sus imágenes (figura hombre y mujer, vista anatómica, miniaturas, videos y animación estudio) y su animación 3D tiene asiento y atril.
- **Suspensión TRX en 3D** (Remo invertido en TRX):
  - viga a 2.5 m, placa de anclaje, cinta y mosquetón;
  - dos correas con hebilla, asas y estribos que siguen las manos en cada cuadro.

  El anclaje va entre 2.13 y 2.74 m, según la guía del fabricante. Se quitó la barra corta entre las manos, que no corresponde a este equipo.
- El visor acepta que una máquina reemplace el cable genérico (`reemplaza: ['cable']`).

**Pruebas:** máquinas 3D con 28 equipos (computadora y celular), ilustraciones, estudio, navegación y diagnóstico.

**Lo que sigue:** sentadilla hack a 45° (pose nueva) y después el contenido.

## 27 de diciembre de 2026: versión 2.223.0, bancos fieles en las animaciones y auditoría completa sin hallazgos

**Qué se corrigió:** en la 2.222.0, las animaciones de banca usaban un banco en forma de T. La figura quedaba arqueada sobre él y el press inclinado se veía plano.
- **Banco plano** con patas, regatones y travesaño. La cadera queda casi extendida (−12°) y los pies apoyados en el piso, delante del banco. Aplica a press de banca, press cerrado, press con mancuernas y aperturas.
- **Soportes** para la barra en el press de banca y el press cerrado.
- **Banco inclinado a 35°** con respaldo, asiento y poste, y el tronco a 35° del piso. Aplica al press inclinado con barra (con soportes altos) y al press inclinado con mancuernas.
- Se generaron otra vez las 6 animaciones (`scripts/anatomia/pagina.js`: variantes `banca_plana`, `banca_plana_rack`, `aperturas_plana`, `banca_inclinada` y `banca_inclinada_mancuernas`).

**Auditoría completa (sobre la 2.222.0):**
- **0 hallazgos.**
- 840 páginas revisadas: cliente, profesional y público, en computadora y celular, con tema claro y oscuro.
- 1,491 apartados con contenido y 341 enlaces sin problemas.
- La auditoría anterior fue la 2.213.0.

**Lo que sigue:** máquinas pendientes (hack a 45°, predicador y TRX) y después el contenido (artículos y recetas).

## 27 de diciembre de 2026: versión 2.222.0, animaciones estilo estudio, ficha del ejercicio renovada y tabla de alimentos con orden y calculadora (pedido del dueño)

**Qué pidió el dueño:** que el modelo quede «idéntico» a sus imágenes de referencia (figura anatómica blanca sobre fondo negro y el músculo trabajado en rojo). También pidió estudiar FitCron y Kovo Fitness e integrar en FitBase lo mejor de sus fichas con GIF y de su tabla de alimentos, «sin robar», tomando la inspiración y creando todas las animaciones, con transiciones más suaves.

**Qué se estudió (sin copiar archivos ni textos):**
- **FitCron:** la ficha muestra una animación en bucle, datos clave (tipo, grupo muscular, músculos involucrados, equipo, dificultad de 1 a 3), las instrucciones y una rejilla de ejercicios relacionados con miniatura animada. Su tabla de alimentos tiene buscador, filtro por categoría, orden por nombre y por cada macro, vista en cuadrícula o en lista, y cálculo por cantidad.
- **Kovo Fitness:** ficha compacta con chips de datos (equipo, dificultad, mecánica), músculos por nivel (primario, de apoyo y menor) y estándares de fuerza.
- Las animaciones de esos sitios son propietarias y las bibliotecas de GIF que se encontraron en internet piden licencia comercial. Por eso **todas las animaciones de FitBase se generan con su propio modelo** (human-muscle-rig, CC BY 4.0, con crédito).

**Qué se hizo:**
- **151 animaciones estilo estudio** (`scripts/anatomia/gifs.js`), una por ejercicio animado:
  - figura blanca mate con el volumen muscular de la 2.221.0;
  - músculo principal en rojo con brillo y halo, secundarios en rojo claro;
  - fondo negro con viñeta y luz de estudio con contraluz que recorta la silueta;
  - equipo blanco.
- **Formatos:** MP4 de 480 × 480 a 20 cuadros por segundo para la ficha (más fluido que un GIF y mucho más ligero) y miniatura WebP animada de 200 × 200 para listas y relacionados. Cada animación es un ciclo completo con las mismas fases, pausas y curva suave del visor 3D.
- **Ficha del ejercicio:**
  - abre con la pestaña «Animación» (con cámara lenta 0.5× y pausa);
  - las pestañas «Ilustración», «3D interactivo» y «Video» se conservan;
  - debajo del título hay datos clave: tipo, grupo muscular, músculos involucrados, equipo, dificultad x/3 con puntos y mecánica;
  - las alternativas llevan miniatura animada y se añadió «Otros ejercicios de…» con hasta 12 relacionados del mismo grupo.
- **Catálogo:** selector «Animación: Estudio | Ilustración». Estudio es la opción por omisión y la elección se recuerda.
- **Visor 3D de máquinas:** con el tema oscuro, el músculo trabajado se ve en rojo con brillo, como en las referencias.
- **Tabla de alimentos:**
  - 11 órdenes: relevancia, A-Z, Z-A, y más o menos calorías, proteína, carbohidratos y grasa;
  - vista en tarjetas o en lista;
  - botón «Restablecer»;
  - calculadora por gramos en cada alimento (kcal y macros al instante).
- Créditos actualizados (`/creditos` y `static/ilustraciones/anat/estudio/CREDITOS.txt`).
- La 2.221.0 se publica junto con esta versión.

**Pruebas:** nueva `qa/prueba_estudio.js`. Se adaptó la de ilustraciones a la nueva primera pestaña. También pasaron navegación, entrenar, máquinas 3D y el diagnóstico.

**Lo que sigue:** auditoría completa; máquinas pendientes (hack a 45°, predicador y TRX); entregar al dueño la forma de abrir FitBase.

## 27 de diciembre de 2026: versión 2.221.0, figura más musculosa y movimiento más suave (pedido del dueño)

**Qué pidió el dueño:** «añádele un poco de musculatura, ejecuciones de ejercicios más suaves o mejor diseñadas».

**Qué se hizo:**
- **Más musculatura:**
  - Al cargar la figura, cada músculo grande se infla entre 4 y 9.5 mm a lo largo de su superficie, en la pose de reposo y antes del esqueleto, así que se mueve igual.
  - Los que más crecen son deltoides laterales y cuádriceps (9.5 mm); siguen pectorales, deltoides anteriores, dorsales, bíceps, tríceps, glúteos y pantorrillas (8.5 mm).
  - Se revisó de cerca que no se crucen las capas en las articulaciones.
- **Movimiento más suave:** la curva de los movimientos de dos posiciones arranca y frena sin tirones (aceleración cero en los extremos). Los movimientos por fases ya usaban una curva suave.
- **Fases bien marcadas:** el visor de máquinas muestra una barra con las fases y su duración (por ejemplo, ida 1.3 s, pausa 0.2 s, regreso 0.9 s, pausa 0.4 s) y resalta en naranja la actual.

**Pruebas:** máquinas 3D en las 26 fichas con 3D, que ahora también revisan la barra de fases; navegación y diagnóstico.

## 27 de diciembre de 2026: versión 2.220.0, peso libre en 3D (26 fichas con 3D)

**Qué se hizo:**
- **Catálogo:** tres fichas nuevas, sin quitar nada.

  | Ficha | Ejercicio en 3D | Qué tiene |
  |---|---|---|
  | Mancuernas y su rack | Curl con mancuernas | Rack de 3 niveles con 15 pares hexagonales |
  | Pesas rusas y su rack | Swing con pesa rusa | Rack de 2 niveles con 8 pesas |
  | Barra olímpica, barra Z y discos | Peso muerto | Árbol de discos con porta barras, barra Z y barra olímpica guardadas |

- **Peso en las manos:** con la figura anatómica, las mancuernas y pesas siguen sus manos, y la barra de la mancuerna queda perpendicular al antebrazo.
- **Encuadre:** abarca la máquina y la figura completa en las 26 fichas con 3D.
- **Medición:** lo guardado en los racks no cuenta para sus medidas, igual que en las fichas técnicas.

**Pruebas:**
- Máquinas 3D: 110/0 en el peso libre, banca y caminadora, con el encuadre nuevo.
- Para los racks se piden al menos 5 piezas, porque tienen menos que una máquina.

## 27 de diciembre de 2026: versión 2.219.0, cardio en 3D (23 máquinas)

**Máquinas nuevas:**

| Máquina | Qué tiene |
|---|---|
| Caminadora | Banda de 152 × 56 cm, rodillos, motor, consola, pasamanos, llave de paro y niveladores |
| Bicicleta fija | Volante, bielas y pedales que giran con los pies, perilla de resistencia y ruedas de transporte |
| Elíptica | Pedales y brazos móviles que siguen pies y manos, volante delantero y agarres con sensor |
| Remo ergómetro | Medidas Concept2 (244 × 61 cm, asiento a 36 cm), asiento que corre con la cadera, volante de aire y monitor |
| Escaladora | Escalones bajo cada pie, escalera inclinada, pasamanos, botón de paro y niveladores |

**Mejoras generales:**
- El encuadre incluye siempre a la figura completa, aunque la máquina sea baja.
- Las medidas sin dato de referencia se marcan así en vez de inventarse (alto del remo).

**Ajustes durante la prueba:**
- Al cardio le faltaban piezas reales en la lista: se agregaron rodillos, niveladores, ruedas, perilla, llave y botón de paro.
- La escaladora medía 900 mm de ancho: se angostó a 830.
- La bicicleta medía 1262 mm de largo: se acortó su base.

**Pruebas:** máquinas 3D 108/0 en el cardio y 70/0 después de los ajustes.

## 27 de diciembre de 2026: versión 2.218.0, cinco máquinas más en 3D (18 en total)

**Máquinas nuevas:**

| Máquina | Qué tiene |
|---|---|
| Pantorrilla de pie | Cojines sobre los hombros que suben con el cuerpo por una guía, y plataforma antiderrapante |
| Remo con apoyo de pecho | Cojín de pecho y brazos de la máquina que siguen cada mano desde un eje al frente |
| Elevaciones laterales | Cojín de pecho, ejes alineados con cada hombro y cojines arriba del codo |
| Dominadas y fondos asistidos | Plataforma de rodillas que sube con el cuerpo, agarres de dominadas y de fondos, y escalones |
| Cruce de poleas | Dos torres con pila, poleas ajustables altas, cables hasta cada mano y barra de dominadas |

**Cambios en el visor:**
- Las máquinas reciben cada mano, cada codo y la espalda en cada momento.
- El cruce define su propio origen de los cables.
- La barra alta simple ya no se dibuja cuando hay máquina.

**Sentadilla hack:** queda pendiente, porque la pose actual no corresponde a una hack real con rieles a 45°. Se hará al rehacer la pose.

**Medidas:** las cinco quedan dentro del rango de las fichas técnicas (`docs/22_MAQUINAS_3D.md`).

**Ajuste durante la prueba:** al cruce le faltaban piezas en la lista; se agregaron la barra de dominadas y las tapas de los tubos.

**Pruebas:** máquinas 3D 108/0 en las cinco nuevas y 30/0 en el cruce después del ajuste.

## 27 de diciembre de 2026: versión 2.217.0, cinco máquinas más en 3D (13 en total)

**Máquinas nuevas** (todas con la figura anatómica haciendo el ejercicio):

| Máquina | Qué tiene |
|---|---|
| Pec deck | Ejes verticales en los hombros y torre alta |
| Press de hombro | Eje bajo detrás del respaldo, por fuera de los hombros |
| Curl femoral sentado | Rodillo detrás del talón y rodillo sobre los muslos |
| Curl femoral acostado | Banco boca abajo con las rodillas fuera del borde y rodillo sobre el tendón de Aquiles |
| Abductores | Brazos de eje vertical hasta los cojines de las rodillas y reposapiés |

**Partes móviles:** en las cinco se mueven la pila de peso y los brazos o rodillos de la máquina.

**Medidas:** las cinco quedan dentro del rango de las fichas técnicas. Rangos y fuentes en `docs/22_MAQUINAS_3D.md`.

**Ajustes durante la prueba:**
- El curl acostado medía 2210 mm: se acortaron el banco y la base.
- El eje del press de hombro se movió por fuera de los hombros.

**Pruebas:**
- Máquinas 3D: 108/0 en las cinco nuevas (computadora y celular) y 50/0 después de los ajustes.
- La prueba ahora acepta `SOLO=` para probar solo algunas máquinas.

## 27 de diciembre de 2026: versión 2.216.0, cinco máquinas más en 3D

**Qué se hizo:** «La máquina en 3D» llega a 8 máquinas. Las nuevas, con la figura anatómica haciendo el ejercicio:

| Máquina | Ejercicio | Detalle |
|---|---|---|
| Rack de sentadilla | Sentadilla con barra | Postes de 75 × 75 mm, ganchos J y soportes de seguridad a la altura que marca la sentadilla, barra para dominadas y porta discos |
| Máquina Smith | Sentadilla | Guías verticales, carros de la barra y topes de seguridad; la barra solo sube y baja |
| Remo en polea baja | Remo en polea baja | Plataforma inclinada para los pies, polea baja, maneral en V, torre con pila que sube al jalar |
| Extensión de cuádriceps | Extensión | Eje alineado con la rodilla, brazo móvil con rodillo arriba del tobillo, rodillo para los muslos y pila a un lado |
| Press de pecho | Press de pecho en máquina | Eje alto por fuera de los hombros, brazos de la máquina que siguen las manos, torre con pila detrás |

**Cambios en el visor:**
- La barra sobre la espalda sigue la vértebra superior de la figura anatómica.
- Las palancas y los cables siguen las manos de la figura.
- Las máquinas reciben la posición de la rodilla y del tobillo en cada momento, para el brazo de la extensión.
- Hay una torre de pila de peso reutilizable para las máquinas con cable.

**Medidas:** las cinco quedan dentro del rango de las fichas técnicas. Rangos y fuentes en `docs/22_MAQUINAS_3D.md`.

**Ajustes durante la prueba:**
- A la extensión le faltaba largo (940 mm): se alargó la base.
- Los brazos del press de pecho pasaban junto a la cabeza: su eje se movió por fuera de los hombros.

**Pruebas:** máquinas 3D 170/0 en computadora y celular.

## 27 de diciembre de 2026: versión 2.215.0, figura anatómica realista en las máquinas 3D (pedido del dueño)

**Qué pidió el dueño:** una figura muy realista, fiel a las imágenes que mandó: figura clara con los músculos separados, el músculo trabajado resaltado en naranja y equipo negro sobre fondo claro (o máquinas blancas sobre fondo oscuro).

**Qué se hizo:**
- **Figura:** en «La máquina en 3D» la figura ahora es el modelo anatómico human-muscle-rig (261 estructuras, 76 articulaciones), que hace el ejercicio en vivo con las mismas poses validadas del visor.
  - Músculos en gris claro, huesos y tendones casi blancos.
  - Músculo principal en naranja y los secundarios en naranja claro.
  - Cabeza lisa, sin rasgos de ninguna persona.
- **Agarre:** la barra y el cable siguen los nudillos de la figura anatómica, y las anclas de la máquina se calculan con sus manos.
- **Equipo según el tema:** con fondo claro, equipo negro; con fondo oscuro, máquinas blancas.
- **Peso del modelo:** `scripts/anatomia/aligerar_glb.py` (código propio) guarda normales, coordenadas de textura y pesos en menos bits con KHR_mesh_quantization, y quita las 8 animaciones que no se usan.
  - Pasa de 5.8 MB a 3.5 MB (1.8 MB comprimido) sin cambiar la forma.
  - Ya estaba construido, así que no se volvió a correr Blender.
- **Fallo de carga:** si la figura no carga, el visor usa el maniquí de antes.
- **Licencia CC BY 4.0:**
  - Crédito en la ficha de la máquina, en `/creditos` (actualizado: el programa ahora incluye el modelo) y en `static/anatomia3d/CREDITOS.txt`, con los cambios hechos por FitBase.
  - three.js: se agregan `GLTFLoader` y `BufferGeometryUtils` (r160, MIT) en `static/vendor/three/`.
- **Banco:** los ganchos se recalcularon con las manos de la figura nueva (4 alturas) para que el alto siga en el rango de las fichas.

**Pruebas:** máquinas 3D 70/0, navegación 464/0, ilustraciones 56/0 y diagnóstico 30/0. Las de las máquinas revisan que la figura sea la anatómica, que el modelo se sirva con menos de 4 MB y que los créditos estén.

**Siguiente:** más máquinas y equipo de peso libre (tarea 88) con la misma figura.

## 27 de diciembre de 2026: versión 2.214.0, piloto de máquinas en 3D con medidas reales (pedido del dueño)

**Qué pidió el dueño:** investigar las medidas de las máquinas y sus variantes para renderizarlas en 3D, con una figura musculosa haciendo bien el ejercicio. Pidió empezar con un piloto.

**Qué se hizo:** la ficha de tres máquinas muestra ahora «La máquina en 3D», con la figura haciendo el ejercicio:
- `/maquinas/banca`: banco olímpico plano con press de banca.
- `/maquinas/prensa`: prensa a 45° con prensa de piernas.
- `/maquinas/polea_alta`: jalón al pecho.

**Cómo se armaron las máquinas:**
- Pieza por pieza, en milímetros, con tubo de 100 × 50 mm, ganchos, rieles, carro, poleas, cable y pila de peso.
- Las piezas se colocan alrededor de la figura: los ganchos del banco quedan sobre la cabeza, los rieles de la prensa siguen la línea de la plataforma y el rodillo del jalón queda sobre los muslos.
- El carro de la prensa se mueve con los pies, y la pila del jalón sube lo mismo que baja la barra.

**Controles y piezas:**
- Botones: Inicio, Lado, Frente, Arriba, Separar piezas, Medir (cotas), Ocultar figura y Pausa.
- Al tocar una pieza se resalta y se ven sus medidas, con la indicación de si salen de una ficha técnica o son aproximadas.

**Medidas:** salen de fichas técnicas públicas de 15 modelos comerciales y de reglas de competencia (detalle y fuentes en `docs/22_MAQUINAS_3D.md`). El modelo es propio de FitBase y no copia ninguna marca. Las medidas generales caen dentro del rango de las fichas:

| Máquina | Modelo FitBase | Rango de las fichas |
|---|---|---|
| Banco | 1474 × 1406 × 1312 mm | 1300–1910 × 1250–1740 × 1300–1315 |
| Prensa | 2182 × 1449 × 1537 mm | 2108–2702 × 1300–2191 × 1349–1600 |
| Jalón | 1706 × 1040 × 2260 mm | 1524–2310 × 1010–1270 × 2160–2440 |

**Estilo:** máquinas en blanco mate, como en los ejemplos que mandó el dueño.

**Investigación del modelo humano realista** (para la siguiente etapa; tabla completa en `docs/22_MAQUINAS_3D.md`):
- **Sirven:** MakeHuman (CC0), Anny (Apache 2.0), Blender Human Base Meshes (CC0, sin esqueleto) y human-muscle-rig (CC BY 4.0, ya usado en las ilustraciones; su GLB ya está construido, así que no hace falta volver a correr Blender).
- **Se descartan:** SMPL-X (solo no comercial), Mixamo (no permite redistribuir) y MetaHuman (muy pesado para la web y con dudas en su licencia).

**Referencias del dueño** (escultura gris con músculos definidos, zona trabajada resaltada, y los catálogos de 21 máquinas): se modelarán máquinas propias con medidas reales. No se usan los paquetes comerciales de los ejemplos, porque son de pago.

**Pruebas:**
- `qa/prueba_maquinas3d.js` (nueva): 60/0 en computadora y celular. Revisa medidas dentro del rango, piezas, vistas, separar, medir, figura y que no haya errores de JavaScript.

## 27 de diciembre de 2026: versión 2.213.0, auditoría completa

**Resultado:** 0 hallazgos. Se revisaron 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.209 a 2.212.

**Totales:** 702 artículos y 1,030 recetas.

## 27 de diciembre de 2026: versión 2.212.0, 10 artículos nuevos de Mujeres y etapas de vida (702 artículos)

**Por qué Mujeres y etapas de vida:** junto con Ganar músculo, era de las categorías con menos artículos de investigación (66). Ahora tiene 76 y la app pasa de **700 artículos (702)**.

**Bloque 45 (`data/articulos_inv44.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial. Se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app y que el tema no repitiera un artículo existente.

| Artículo | Estudio | Conclusión |
|---|---|---|
| SOP y dieta de índice glucémico bajo | Kazemi 2021 (10 ensayos) | Mejora la insulina, el colesterol, la cintura y la testosterona |
| Moverse en el embarazo y cesáreas | Weng 2024 (62 estudios) | Menos cesáreas |
| Fuerza de agarre en mayores | Lee 2020 (194,767 personas) | Más fuerza, 18 % menos mortalidad |
| Actividad física en la escuela | Pozuelo-Carrascosa 2018, BJSM | Mejor condición física, sobre todo en niñas |
| Niños que duermen poco | Li 2017 (12 estudios de seguimiento) | Más riesgo de obesidad |
| Lactancia materna | Horta 2023 (159 estudios, para la OMS) | Menos sobrepeso en la infancia |
| Adolescentes mujeres y programas escolares | Owen 2017 | Efecto muy pequeño |
| Yoga en la menopausia | Wang 2025 (24 ensayos) | Menos síntomas, pero no menos bochornos |
| Proteína y fragilidad | Coelho-Junior 2022 (46,469 personas) | Más proteína, menos riesgo |
| Dieta y actividad física en el embarazo | Teede 2022, JAMA Intern Med (117 ensayos) | Menos peso de más y menos diabetes gestacional |

**Descartado:** un metaanálisis sobre falta de energía en deportistas con sobreentrenamiento, que no era específico de mujeres.

**Cifras:** los porcentajes que no aparecen en el resumen se escribieron con el riesgo relativo o la razón de momios original.

**Pruebas:** artículos 59/0.

## 27 de diciembre de 2026: versión 2.211.0, 20 colaciones más

**Por qué:** las colaciones eran el tipo con menos recetas (192). Con este lote suben a 212 y la app llega a **1,030 recetas**.

**Lote 2.211.0** (`scripts/recetas/recetas_an.py` y `construir_an.py`): de 109 a 225 kcal.
- **Frutas de temporada:** tunas con queso fresco, kiwi con requesón y pistache, higos con queso de cabra, cottage con mandarina, zarzamoras con yogur y cacao, pera con ricotta y licuado de melón con kéfir.
- **Con proteína:** tostada de comal con atún, rollitos de jamón de pavo con panela y nopal, revuelto de clara y huevo en tortilla, avena fría con proteína y champiñones rellenos de queso.
- **Para llevar:** dátiles con crema de almendra, ciruelas pasas con almendras, chabacanos con nuez de la India, jícama con pepitas y manzana con crema de cacahuate.
- **Vegetales:** betabel asado con queso fresco, edamames con limón y tofu marinado con ajonjolí.

**Ajustes:**
- La base no tiene grenetina sin sabor ni hielo: la gelatina de leche se cambió por pera con ricotta, y el hielo del licuado se indica en los pasos.
- La «Tostada horneada» tiene un valor distinto en las recetas y en la base. Para no modificar datos históricos, se usó tortilla de maíz tostada en el comal.

**Pruebas:** recetas 216/0.

## 27 de diciembre de 2026: versión 2.210.0, 10 artículos nuevos de Salud y movimiento

**Por qué Salud y movimiento:** era la categoría con menos artículos de investigación (65). Ahora tiene 75 y la app suma **692 artículos**.

**Bloque 44 (`data/articulos_inv43.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial. Se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app.
- **Descartados por tema repetido:** baile y Parkinson, fatiga en esclerosis múltiple y codo de tenista (este estudio ya estaba citado).
- **Descartado por ser solo comparativo:** fuerza y capacidad aeróbica en personas con VIH.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Artrosis de manos | Østerås 2017 (Cochrane, 7 ensayos) | El ejercicio alivia un poco el dolor y la rigidez |
| Cáncer de próstata con terapia hormonal | Ussing 2022 (18 ensayos, 1,477 pacientes) | El ejercicio supervisado mejora la calidad de vida y la marcha |
| Espondilitis anquilosante | Boudjani 2023 | Flexibilidad y fuerza mejoran la movilidad de la columna |
| Diabetes tipo 1 y glucosa tras el ejercicio | Valli 2021 (12 estudios con monitoreo continuo) | Entrenar en la mañana y bajar la insulina rápida reduce las hipoglucemias |
| Prehabilitación para prótesis de rodilla | Gränicher 2022 (16 ensayos) | Mejor función antes y hasta 3 meses después |
| Recuperación tras fractura de cadera | Zhang 2022 (1,198 personas) | Pesas progresivas y ejercicios funcionales |
| Rehabilitación vestibular tras infarto cerebral | Meng 2023, BMC Med (15 ensayos) | Mejor equilibrio y marcha |
| Dolor de mandíbula | Idáñez-Robles 2023 (16 ensayos) | Menos dolor y más apertura de la boca |
| Fibromialgia y pesas | Rodríguez-Domínguez 2024 (15 ensayos) | Menos dolor y gravedad |
| Gota | Wang 2025 (97,387 personas con acelerómetro) | Moverse con regularidad se asocia con menos riesgo |

**Pruebas:** artículos 58/0.

## 27 de diciembre de 2026: versión 2.209.0, 20 post-entrenos más y más de 1,000 recetas

**Por qué:** los post-entrenos eran el tipo con menos recetas (191). Con este lote suben a 211 y la app llega a **1,010 recetas**.

**Lote 2.209.0** (`scripts/recetas/recetas_am.py` y `construir_am.py`): de 397 a 585 kcal y de 25 a 60 g de proteína. No incluye licuados.
- **Cocina mexicana:** tacos de cerdo al pastor con lomo magro, burrito de bistec, quesadillas de pollo y champiñones, picadillo de pollo, pavo a la mexicana, bowl de fajitas de res y bowl de camote con frijol y huevo.
- **Cocina de otros países:** pizza de pollo en pan pita, lasaña de pollo y espinaca, atún a la vizcaína, pescado al curry, pollo con jitomate y aceitunas, arroz al curry con pollo y piña, pollo al ajillo y fideos de arroz con res.
- **Fríos o de alacena:** ensalada de lentejas con pollo y pasta con atún y garbanzo.
- **Pescado:** salmón con lentejas y espinaca.
- **Veganos:** fideos soba con tempeh y chili de soya con camote.

**Pruebas:** recetas 211/0. Se agregó una prueba que confirma que la app pasa de 1,000 recetas.

## 27 de diciembre de 2026: versión 2.208.0, auditoría completa

**Resultado:** 0 hallazgos. Se revisaron 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.204 a 2.207.

**Totales:** 682 artículos y 990 recetas.

## 27 de diciembre de 2026: versión 2.207.0, 10 artículos nuevos de Pérdida de grasa

**Por qué Pérdida de grasa:** junto con Salud y movimiento, era la categoría con menos artículos de investigación (65). Ahora tiene 75 y la app suma **682 artículos**.

**Bloque 43 (`data/articulos_inv42.py`):** todos los estudios son de 2018 a 2025, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app; el de pesas y grasa visceral ya existía y se descartó.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Proteína de suero con sobrepeso | Wirunsawanya 2018 (9 ensayos) | Un poco menos de peso y grasa |
| Comida vegetal en diabetes tipo 1 | Kahleova 2025 (58 adultos) | Más comida vegetal saludable, más peso perdido |
| Medicamentos para la obesidad | Shi 2024, Lancet (132 ensayos) | Fentermina-topiramato y GLP-1 son los más eficaces |
| Prevenir la obesidad infantil | Brown 2019, Cochrane (153 ensayos) | Dieta y actividad física juntas |
| Un aguacate al día | Lichtenstein 2022, JAHA (1,008 adultos) | No reduce la grasa visceral |
| Bajar de peso despacio | Ashtary-Larky 2020, BJN | Más grasa perdida, metabolismo mejor conservado |
| Huevo entero y peso | Emrani 2023 (32 ensayos) | No hace subir de peso |
| Apnea en adolescentes con obesidad | Roche 2020, IJO (10 estudios) | Bajar de peso la mejora |
| Ejercicio para bajar de peso | Bellicha 2021, Obes Rev (149 estudios) | −1.5 a −3.5 kg; las pesas protegen el músculo |
| Mascar chicle | Jiménez-Ten Hoevel 2025 (9 ensayos) | Reduce un poco el hambre, sin efecto claro en el peso |

**Descartado:** un metaanálisis sobre programas familiares para la obesidad infantil, sin diferencias significativas.

**Pruebas:** artículos 57/0.

## 27 de diciembre de 2026: versión 2.206.0, 20 desayunos más

**Por qué:** los desayunos eran el tipo con menos recetas (186). Con este lote suben a 206 y la app llega a **990 recetas**.

**Lote 2.206.0** (`scripts/recetas/recetas_al.py` y `construir_al.py`): de 319 a 480 kcal.
- **Cocina mexicana:** huevos en caldillo de jitomate, tortitas de plátano macho con queso al horno (inspiradas en Veracruz), huevos cocidos con aguacate y tortilla tostada, licuado de guayaba y bowl de amaranto con yogur y mango.
- **Con proteína:** burrito de huevo y pollo, omelette de jamón de pavo, hash de papa con pavo y huevo, sándwich de pollo con aguacate y muffin inglés con huevo y pavo.
- **Dulces:** crepas de avena con plátano, bowl de quinoa con frutos rojos, pan de centeno con requesón y fresas, yogur con mango y coco, licuado de betabel con fresa y ensalada de frutas con requesón.
- **Veganos:** arroz con leche de soya, pudín de chía con café, tofu revuelto en pan pita y avena con bebida de almendra.

**Ajuste:** se quitó una expresión con «:=» que se había colado en la receta de tortitas de plátano.

**Pruebas:** recetas 206/0.

## 27 de diciembre de 2026: versión 2.205.0, 10 artículos nuevos de Nutrición

**Por qué Nutrición:** volvió a ser la categoría con menos artículos de investigación (62). Ahora tiene 72 y la app suma **672 artículos**.

**Bloque 42 (`data/articulos_inv41.py`):** todos los estudios son de 2019 a 2025, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Colon irritable y FODMAP | Cuffe 2025, Lancet Gastroenterol Hepatol (28 ensayos) | La dieta baja en FODMAP es la de más evidencia |
| Carne blanca o roja | Bergeron 2019, AJCN (113 adultos) | El LDL subió igual con las dos |
| Vitamina B12 en veganos | Niklewicz 2024 (17 estudios) | El suplemento hace la diferencia |
| Arroz blanco o integral | Yu 2022, BMJ Open | El integral se asocia con menos diabetes |
| Dieta paleo | de Menezes 2019 (11 ensayos) | −3.5 kg, faltan estudios largos |
| Dieta cetogénica con diabetes | Zhou 2022 (8 ensayos) | Menos peso y mejor glucosa |
| Crucíferas y cáncer de colon | Lai 2025 | −20 % de riesgo (observacional) |
| Pescado en el embarazo | O'Connor 2025, Adv Nutr (40 artículos) | Mejor desarrollo del bebé |
| Frutas deshidratadas | Mossine 2020 (16 estudios) | Menos cáncer digestivo (evidencia inicial) |
| Dieta sin gluten | Aljada 2021 | Necesaria para celíacos, no para todos |

**Descartado:** una revisión sobre la dieta nórdica y la demencia, con resultados mixtos.

**Pruebas:** artículos 56/0.

## 27 de diciembre de 2026: versión 2.204.0, 20 comidas más

**Por qué:** las comidas eran el tipo con menos recetas (181). Con este lote suben a 201 y la app llega a **970 recetas**.

**Lote 2.204.0** (`scripts/recetas/recetas_ak.py` y `construir_ak.py`): de 401 a 641 kcal. Se evitaron más bowls, tacos con salsa verde y arroces salteados.
- **Cocina mexicana:** mole de olla, cochinita pibil con maciza magra, chiles en nogada ligeros (pavo y nogada de yogur), enmoladas de pollo, bistec ranchero, puerco con calabacitas, pescado zarandeado, pescado en salsa roja, lentejas con plátano macho, pollo asado con guacamole y soya guisada con papas.
- **Cocina de otros países:** estofado de res, pollo rostizado con ensalada de papa con yogur, pulpo a la gallega, hamburguesa de salmón, ropa vieja, salmón glaseado con miel y mostaza, y camarones empanizados con coco al horno.
- **Veganas:** tofu en mole, hamburguesa de frijol negro y quinoa, y soya guisada.

**Ajustes:**
- El pescado zarandeado quedaba en 349 kcal, por debajo del mínimo de una comida, así que se subió el arroz.
- Se quitó un «:=» de la receta de chiles en nogada, siguiendo la regla del proyecto.

**Pruebas:** recetas 201/0.

## 27 de diciembre de 2026: versión 2.203.0, auditoría completa

**Resultado:** 0 hallazgos. Se revisaron 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.199 a 2.202.

**Totales:** 662 artículos y 950 recetas.

## 27 de diciembre de 2026: versión 2.202.0, 20 cenas más

**Por qué:** las cenas eran el tipo con menos recetas (180). Con este lote suben a 200 y la app llega a **950 recetas**.

**Lote 2.202.0** (`scripts/recetas/recetas_aj.py` y `construir_aj.py`): de 262 a 462 kcal.
- **Sopas y cremas:** crema de zanahoria y jengibre con pollo, sopa de hongos con epazote y huevo, crema de chícharo con jamón de pavo y sopa de nopal con huevo.
- **Pescado y mariscos:** pescado al cilantro, pescado a la naranja, pescado con costra de pepita, tacos de lechuga con pescado, ensalada César con camarón y ensalada de arúgula con salmón.
- **Aves:** pechuga al limón con espárragos, pavo con champiñones, ensalada de pollo con mango y calabacitas con elote y pollo.
- **Al horno:** pimientos rellenos de atún, coliflor gratinada con jamón de pavo y huevos al horno con espinaca.
- **Vegetarianas:** 6, incluidas 2 veganas (ensalada tibia de garbanzo con kale y shiitake con tofu).

**Pruebas:** recetas 196/0. Hay una prueba nueva para que nada con caldo o jamón se marque vegetariano.

## 27 de diciembre de 2026: versión 2.201.0, 10 artículos nuevos de Recuperación y sueño

**Por qué Recuperación y sueño:** volvió a ser la categoría con menos artículos de investigación (59). Ahora tiene 69 y la app suma **662 artículos**.

**Bloque 41 (`data/articulos_inv40.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Dormir poco y la insulina | Sondrup 2022, Sleep Med Rev (35 artículos) | Baja la sensibilidad a la insulina |
| Sueño y testosterona | Su 2021, Sleep Med (18 estudios) | Una noche en vela la baja; poco sueño por pocos días, no |
| Proteína alrededor del entrenamiento | Pearson 2023, EJCN (29 estudios) | Conserva la fuerza, no quita las agujetas |
| Cuántas horas dormir | Yin 2017, JAHA | El menor riesgo está cerca de 7 horas |
| Sueño y vacunas | Spiegel 2023, Curr Biol | Menos anticuerpos con poco sueño |
| Tapones y antifaz | Locihová 2018, J Sleep Res (19 estudios) | Mejor calidad de sueño percibida |
| Recargar glucógeno | Craven 2021 (10 y 19 ensayos) | Lo clave son los carbohidratos |
| Relajación en el embarazo | Tan 2021, Midwifery (11 ensayos) | Mejor sueño |
| Pantallas y sueño en niños | Lund 2021 (49 estudios) | Menos horas de sueño |
| Acupresión en la oreja | Zhang 2025 (14 ensayos) | Posible ayuda, con evidencia de baja calidad |

**Descartado:** un metaanálisis sobre sueño e hipertensión cuyos resultados se invertían al quitar cualquiera de los estudios.

**Pruebas:** artículos 55/0.

## 27 de diciembre de 2026: versión 2.200.0, 20 colaciones más

**Por qué:** las colaciones eran el tipo con menos recetas (172). Con este lote suben a 192 y la app llega a **930 recetas**.

**Lote 2.200.0** (`scripts/recetas/recetas_ai.py` y `construir_ai.py`): de 110 a 247 kcal. Las 20 son vegetarianas y 9 de ellas son veganas, con el recordatorio de vitamina B12.
- **Mexicanas:** rollitos de tortilla con frijol, ceviche de nopal, tostada de nopal asado con frijol y queso, y pepino con chamoy casero sin azúcar (hecho con flor de jamaica).
- **Saladas:** ensalada de lentejas en vasito, guacamole de chícharo sobre galletas de arroz, mix mediterráneo con aceitunas y feta, hummus de calabaza, habas tostadas, chips de kale, mini wraps de lechuga con huevo, tofu frío con jengibre, huevo cocido con hummus y calabacita rellena de requesón.
- **Dulces y bebidas:** paletas de yogur con frutos rojos, licuado de kéfir con fresa, pera con chocolate oscuro, sandía con feta, mandarinas con nuez de la India y té chai con leche.

**Ajuste:** el té chai quedaba en 76 kcal, por debajo del mínimo de una colación, así que se aumentó la leche.

**Pruebas:** recetas 190/0.

## 27 de diciembre de 2026: versión 2.199.0, 20 post-entrenos más

**Por qué:** los post-entrenos eran el tipo con menos recetas (171). Con este lote suben a 191 y la app llega a **910 recetas**.

**Lote 2.199.0** (`scripts/recetas/recetas_ah.py` y `construir_ah.py`): de 387 a 581 kcal y de 30 a 56 g de proteína. No incluye licuados.
- **Cocina mexicana:** tacos árabes de pollo, lomo en adobo, puchero ligero de res, carnitas ligeras con maciza, quesadillas de tinga, arroz con pollo a la jardinera, pescado con arroz verde y pollo en salsa verde con papas.
- **Cocina de otros países:** hamburguesa de res magra con camote, pasta al pesto con pollo, res teriyaki, pollo shawarma, sándwich cubano ligero, arroz caldoso de mariscos, albóndigas de pavo con pasta y ensalada de pasta con pollo.
- **Pescado:** salmón al horno con papas y ejotes, y pasta con camarón al ajillo.
- **Veganas:** tofu al curry y burrito de tempeh.

**Ajuste:** 4 recetas pasaban de 600 kcal (el tofu al curry, las quesadillas de tinga, las albóndigas y el burrito). Se redujeron un poco las porciones de arroz, tortilla, pasta, leche de coco y aguacate.

**Pruebas:** recetas 185/0.

## 27 de diciembre de 2026: versión 2.198.0, auditoría completa

**Resultado:** 0 hallazgos. Se revisaron 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.194 a 2.197.

**Totales:** 652 artículos y 890 recetas.

## 27 de diciembre de 2026: versión 2.197.0, 10 artículos nuevos de Ganar músculo

**Por qué Ganar músculo:** volvió a ser la categoría con menos artículos de investigación (57). Ahora tiene 67 y la app suma **652 artículos**.

**Bloque 40 (`data/articulos_inv39.py`):** todos los estudios son de 2018 a 2026, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app; uno sobre diferencias entre sexos ya existía y se descartó.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Qué tan cerca del fallo | Robinson 2024, Sports Med | Importa más para el músculo que para la fuerza |
| Una semana sin entrenar | Coleman 2024, PeerJ (39 entrenados) | Mismo músculo, un poco menos de fuerza |
| Curl nórdico | Cuthbert 2020, Sports Med (13 estudios) | Poco volumen basta |
| Subir repeticiones o subir peso | Plotkin 2022, PeerJ (43 entrenados) | Las dos formas funcionan |
| Press inclinado | Chaves 2020 (47 hombres) | Más crecimiento en la parte alta del pecho |
| Sentadilla o extensión de rodilla | Kassiano 2026, JSCR (63 mujeres) | Cada una hace crecer una parte distinta |
| Creatina con pesas | Burke 2023 (10 estudios) | Un poco más de grosor muscular |
| Pesas en mujeres | Hagstrom 2020, Sports Med (24 estudios) | Grandes mejoras de fuerza y músculo |
| Proteína antes de dormir en mayores | Holwerda 2018, J Nutr (41 hombres) | No sumó más músculo |
| Una sesión por semana durante años | Steele 2023 (14,690 personas) | +50 a 60 % de fuerza a los 6 años |

**Revisión:** se quitó una frase sobre el consumo de proteína de los participantes que no aparecía en el resumen del estudio.

**Pruebas:** artículos 54/0.

## 27 de diciembre de 2026: versión 2.196.0, 10 artículos nuevos de Suplementos

**Por qué Suplementos:** volvió a ser la categoría con menos artículos de investigación (56). Ahora tiene 66 y la app suma **642 artículos**.

**Bloque 39 (`data/articulos_inv38.py`):** todos los estudios son de 2017 a 2024, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Arándano rojo e infecciones urinarias | Williams 2023, Cochrane (50 estudios) | −30 %; no en mayores ni embarazadas |
| Probióticos con antibióticos | Goldenberg 2017, Cochrane (31 ensayos) | −60 % de diarrea por Clostridium difficile |
| Inositol en SOP | Greff 2023 (26 ensayos) | Ciclos más regulares, comparable a la metformina |
| Selenio en Hashimoto | Huwiler 2024, Thyroid (35 estudios) | Bajan los anticuerpos |
| L-teanina | Williams 2020 (9 ensayos) | Posible ayuda con el estrés |
| Rhodiola y ejercicio | Lu 2022 (10 estudios) | Posibles beneficios, evidencia limitada |
| Ácido alfa lipoico | Namazi 2018 (12 ensayos) | −0.69 kg, poco costo-efectivo |
| Psyllium y colesterol | Jovanovski 2018, AJCN (28 ensayos) | LDL −0.33 mmol/L |
| Metformina y vitamina B12 | Yang 2019 (31 estudios) | Riesgo de deficiencia 2 veces mayor; medirla cada año |
| Ginseng y fatiga por cáncer | Sadeghian 2021 (8 estudios) | Prometedor, con pocos estudios |

**Descartados:** un metaanálisis de ginkgo con subgrupos de pacientes de ensayos del fabricante, y la palma enana americana (saw palmetto), que no dio resultados en la búsqueda.

**Pruebas:** artículos 53/0.

## 27 de diciembre de 2026: versión 2.195.0, 20 desayunos más

**Por qué:** los desayunos eran el tipo con menos recetas (166). Con este lote suben a 186 y la app llega a **890 recetas**.

**Lote 2.195.0** (`scripts/recetas/recetas_ag.py` y `construir_ag.py`): de 325 a 490 kcal.
- **Cocina mexicana:** enchiladas verdes de requesón, tacos de huevo con rajas y elote, licuado verde de nopal y piña, y bowl de frijol con huevo y totopos horneados.
- **Con huevo:** quiche sin masa de brócoli, revueltos con espárragos y queso de cabra, shakshuka verde con feta, omelette de jitomate y albahaca, rollitos de omelette con pavo, huevos pochados sobre camote y tostada de aguacate con huevo.
- **Dulces sin azúcar o con muy poca:** hot cakes de cacao con proteína, hot cakes de calabaza, avena horneada de pera y jengibre, bowl de requesón con mango, smoothie bowl verde y pan con requesón e higos.
- **Veganos:** pudín de quinoa con coco y licuado de cacao con crema de almendra.
- **Salado distinto:** waffles de calabacita y queso.

**Ajuste:** el licuado de nopal quedaba en 291 kcal, por debajo del mínimo de un desayuno, así que se subió la avena.

**Pruebas:** recetas 180/0.

## 26 de diciembre de 2026: versión 2.194.0, 10 artículos nuevos de Mujeres y etapas de vida

**Por qué Mujeres y etapas de vida:** junto con Suplementos, era la categoría con menos artículos de investigación (56). Ahora tiene 66 y la app suma **632 artículos**.

**Bloque 38 (`data/articulos_inv37.py`):** todos los estudios son de 2018 a 2025, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Entrar más tarde a la escuela | Yip 2022, Pediatrics (28 estudios) | Más sueño y mejor ánimo en adolescentes |
| Ejercicio en el embarazo y el bebé | Davenport 2018, BJSM (135 estudios) | −39 % de bebés de más de 4 kg |
| Yoga en el embarazo | Corrigan 2022 (29 estudios) | Menos ansiedad y un parto más corto |
| Ejercicio intenso en el embarazo | Liu 2025 (16 ensayos) | Seguro; −55 % de diabetes gestacional |
| Videojuegos de ejercicio en mayores | Chen 2021 (20 estudios) | Mejor equilibrio |
| Terapia hormonal y músculo | Javed 2019, JAMA Netw Open (12 estudios) | No protege el músculo |
| Mochilas escolares | Yamato 2018, BJSM (69 estudios) | No hay pruebas de que causen dolor de espalda |
| Actividad física y fertilidad | Mena 2020, Hum Reprod (6,130 mujeres) | −18 % de problemas con peso normal |
| Intervalos antes y después de la menopausia | Dupuit 2020 (38 estudios) | Más efecto antes de la menopausia |
| Volver a correr después del parto | Woodroffe 2025, Sports Health | Regreso por etapas (recomendación de expertos) |

**Revisión:**
- Se descartó un protocolo de estudio sobre fertilidad que todavía no tenía resultados.
- Se corrigió un título citado en «Revisa también» para que coincida con el artículo que ya existe.

**Pruebas:** artículos 52/0.

## 26 de diciembre de 2026: versión 2.193.0, auditoría completa

**Resultado:** 0 hallazgos. Se revisaron 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.189 a 2.192.

**Totales:** 622 artículos y 870 recetas.

## 26 de diciembre de 2026: versión 2.192.0, 20 cenas más

**Por qué:** las cenas eran el tipo con menos recetas (160). Con este lote suben a 180 y la app llega a **870 recetas**.

**Lote 2.192.0** (`scripts/recetas/recetas_af.py` y `construir_af.py`): de 288 a 516 kcal.
- **Sopas y cremas:** caldo de albóndigas de pescado, crema de espinaca con huevo pochado, sopa de garbanzo con acelgas, caldo verde de pollo, crema de coliflor con pollo y sopa de cebolla ligera.
- **Platos fuertes:** salmón con costra de ajonjolí, rollitos de pechuga con espárragos, pechuga en salsa de champiñones con arroz de coliflor, pollo al curry con yogur, fideos de calabacita con camarón y zarzuela de pescado.
- **Ensaladas:** nizarda con atún, y quinoa con betabel y queso de cabra.
- **Vegetarianas:** 7 (tortitas de brócoli, nopales rellenos de panela, ensalada de quinoa y 4 veganas: tofu con ejotes, calabaza bellota rellena, setas a la mexicana y berenjena rellena de lenteja).

**Ajuste:** el chile de árbol seco no está en la base de alimentos y quedó como especia en los pasos.

**Pruebas:** recetas 175/0. Hay una prueba nueva para que lo que lleva caldo de pollo o de res no se marque vegetariano.

## 26 de diciembre de 2026: versión 2.191.0, 10 artículos nuevos de Salud y movimiento

**Por qué Salud y movimiento:** era la categoría con menos artículos de investigación (55). Ahora tiene 65 y la app suma **622 artículos**.

**Bloque 37 (`data/articulos_inv36.py`):** todos los estudios son de 2017 a 2024, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Fascitis plantar | Siriphorn 2020 (8 ensayos) | Estirar la planta del pie alivia más que estirar la pantorrilla |
| Codo de tenista | Yoon 2021 (6 estudios, 429 personas) | Los excéntricos reducen el dolor |
| Después de un infarto cerebral | Saunders 2020, Cochrane (75 estudios) | Mejor marcha y equilibrio |
| TDAH en niños | Zhu 2023 (59 estudios) | Mejor atención y menos hiperactividad |
| Subir escaleras | Arafa 2023 (7,282 adultos, 16.6 años) | Menos enfermedad cardiovascular (observacional) |
| Caminata nórdica con sobrepeso | Sánchez-Lastra 2020 (12 estudios) | Mejora, pero no más que otros ejercicios |
| Baile y salud mental | Fong Yan 2024, Sports Med (27 estudios) | Igual o mejor que otros ejercicios |
| Deterioro cognitivo y demencia | Huang 2022 (71 ensayos) | Las pesas protegen más la cognición |
| Incontinencia tras cirugía de próstata | Kannan 2018, Phys Ther | Los ejercicios de piso pélvico ayudan |
| Lupus | O'Dwyer 2017 (11 estudios) | Seguro, con menos fatiga y depresión |

**Pruebas:** artículos 51/0.

## 26 de diciembre de 2026: versión 2.190.0, 20 colaciones más

**Por qué:** las colaciones eran el tipo con menos recetas (152). Con este lote suben a 172 y la app llega a **850 recetas**.

**Lote 2.190.0** (`scripts/recetas/recetas_ae.py` y `construir_ae.py`): de 115 a 216 kcal. Se evitaron más variantes de yogur con fruta, cottage, galletas de arroz y huevos cocidos.
- **Fruta de temporada:** tunas con limón y chile, higos con requesón, yogur con granada, durazno asado y calabaza de Castilla asada.
- **Dulces con poco azúcar:** mousse de chocolate con aguacate, brownie de frijol negro sin harina, helado de plátano y galleta de arroz con chocolate oscuro.
- **Saladas al horno:** papas con dip de yogur, coliflor estilo búfalo, bastones de camote y betabel asado con queso de cabra.
- **Frescas:** ensalada de garbanzo en vasito, brochetas griegas con feta, rollitos de lechuga con pavo y hummus, ensalada de pepino con cacahuate, ensalada de wakame y dip de edamame con jícama.
- **Bebida:** leche dorada con cúrcuma.
- **Vegetarianas:** 19, de ellas 8 veganas, con el recordatorio de vitamina B12.

**Pruebas:** recetas 169/0.

## 26 de diciembre de 2026: versión 2.189.0, 10 artículos nuevos de Pérdida de grasa

**Por qué Pérdida de grasa:** junto con Salud y movimiento, era la categoría con menos artículos de investigación (55). Ahora tiene 65 y la app suma **612 artículos**.

**Bloque 36 (`data/articulos_inv35.py`):** todos los estudios son de 2017 a 2024, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI, PMC y PMID que ninguno estuviera ya en la app; el de vinagre de manzana ya existía y se descartó.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Horario de 8 horas o contar calorías | Liu 2022, NEJM (139 personas, 1 año) | Sin diferencia |
| Comer temprano, de 7:00 a 15:00 | Jamshed 2022, JAMA IM (90 adultos) | −2.3 kg más |
| Ayuno en días alternos | Trepanowski 2017, JAMA IM (100 adultos) | Igual peso, más abandono |
| Dieta 5:2 | Sundfør 2018 (112 adultos, 1 año) | Igual peso, más hambre |
| Cuánto cardio para bajar de peso | Jayedi 2024, JAMA Netw Open (116 ensayos) | −0.52 kg por cada 30 min/semana |
| HIIT y grasa abdominal | Maillard 2018, Sports Med (39 estudios) | Menos grasa visceral |
| Refresco sin azúcar en lugar de normal | McGlynn 2022, JAMA Netw Open (17 ensayos) | −1.06 kg |
| Calorías en los menús | Crockett 2018, Cochrane (28 estudios) | −47 kcal por comida |
| Semaglutida y músculo | Bikou 2024 (6 estudios) | Hasta 40 % del peso perdido puede ser masa magra |
| Bajar 5 % ya mejora la salud | Ryan 2017 | Beneficios desde 5 % |

**Descartado:** un ensayo de 2023 que dice que los abdominales reducen un poco la grasa del abdomen. Es un solo estudio y contradice al artículo de mito sobre la grasa localizada; se revisará si salen más estudios.

**Pruebas:** artículos 50/0.

## 26 de diciembre de 2026: versión 2.188.0, auditoría completa

**Resultado:** 0 hallazgos. Se revisaron 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.184 a 2.187.

**Totales:** 602 artículos y 830 recetas.

## 26 de diciembre de 2026: versión 2.187.0, 20 post-entrenos más

**Por qué:** los post-entrenos eran el tipo con menos recetas (151). Con este lote suben a 171 y la app llega a **830 recetas**.

**Lote 2.187.0** (`scripts/recetas/recetas_ad.py` y `construir_ad.py`): de 420 a 568 kcal y de 28 a 57 g de proteína. No incluye licuados.
- **Cocina mexicana:** carne en su jugo ligera, mixiote de pollo (con papel para hornear en lugar de la hoja), pollo pibil, puntas de res a la mexicana y pollo a la parrilla con elote y nopal.
- **Cocina de otros países:** sopa estilo ramen, bibimbap coreano, lasaña de pavo con calabacita, arroz cremoso de champiñones, paella ligera, pollo kung pao, pad thai de tofu y casamiento centroamericano.
- **Pescado y mariscos:** pasta con salmón, quinoa con salmón y espárragos, pescado en salsa de mango y tortitas de papa con atún al horno.
- **Vegetarianas:** 4 (casamiento, pad thai, y dos veganas: tempeh kung pao endulzado con miel de maple y tofu a la diabla).

**Ajustes:**
- Tres recetas pasaban de 600 kcal: el ramen, el casamiento y el tempeh. Se redujo la porción de fideo, de arroz o de plátano.
- Tres ingredientes no estaban en la base: eneldo seco, jarabe de agave y germinado de soya. Se cambiaron por eneldo fresco, miel de maple y germinado de frijol mungo.

**Pruebas:** recetas 164/0.

## 26 de diciembre de 2026: versión 2.186.0, 10 artículos nuevos de Nutrición (602 en total)

**Por qué Nutrición:** era la categoría con menos artículos de investigación (52). Ahora tiene 62 y la app pasa de los 600: **602 artículos**.

**Bloque 35 (`data/articulos_inv34.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial. Antes de escribir se revisó por DOI y PMC que ninguno estuviera ya en la app.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Ultraprocesados y 32 problemas de salud | Lane 2024, BMJ (9.9 millones de personas) | Evidencia convincente para muerte cardiovascular, diabetes y ansiedad |
| Dos kiwis al día para el estreñimiento | Bayer 2022 (56 adultos) | Igual que el psyllium |
| Impuesto a los refrescos en México | Colchero 2017, Health Affairs (6,645 hogares) | −7.6 % de compras en dos años |
| Carne vegetal en lugar de carne | Fernández-Rodríguez 2025, AJCN (7 ensayos) | LDL −12 % |
| Verduras de hoja verde y cerebro | Morris 2018, Neurology (960 adultos) | Equivale a 11 años menos de deterioro |
| Nueces con diabetes tipo 2 | Fernández-Rodríguez 2022 (15 ensayos) | No hacen subir de peso |
| Hongos y cáncer | Ba 2021 (17 estudios) | −34 % de riesgo (observacional) |
| Avena y colesterol | Yu 2022 (13 ensayos) | LDL −0.27 mmol/L |
| Aceite de coco | Neelakantan 2020, Circulation | LDL +10.5 mg/dL frente a otros aceites |
| Tuna y nopal | Gouws 2020 (11 estudios) | La tuna baja el colesterol; la penca, poco |

**Contenido mexicano:** el impuesto a los refrescos, la tuna y el nopal, los quelites dentro de las verduras de hoja verde y el huitlacoche dentro de los hongos.

**Pruebas:** artículos 49/0.

## 26 de diciembre de 2026: versión 2.185.0, 20 desayunos más y corrección del muffin inglés

**Por qué:** los desayunos eran el tipo con menos recetas (146). Con este lote suben a 166 y la app llega a **810 recetas**.

**Lote 2.185.0** (`scripts/recetas/recetas_ac.py` y `construir_ac.py`): de 343 a 477 kcal. Se evitaron más variantes de avena cocida, hot cakes, molletes, omelettes y huevos a la mexicana.
- **Cocina mexicana:** enmoladas de huevo, huevos en cazuelita con frijol, huevos con chorizo y nopales (con 1 cucharada de chorizo escurrido), huevos revueltos con huitlacoche y champurrado ligero de avena y cacao.
- **Cocina de otros países:** congee de arroz con huevo, huevos benedictinos con salsa de yogur, huevos turcos con yogur, desayuno inglés ligero con alubias, omelette griego con feta y hash de camote.
- **Dulces sin azúcar o con muy poca:** avena y panqué de calabaza de Castilla, waffles de plátano, pudín de chía con mango, bowl de zarzamora con kiwi y licuados de café o de manzana.
- **Veganos:** 3 (pudín de chía, bowl de zarzamora y hot cakes con linaza en lugar de huevo).

**Corrección del clasificador:**
- Los huevos benedictinos aparecían como «sin gluten» porque la lista de gluten no reconocía «muffin inglés», que es pan de trigo.
- Se agregó «muffin ingles» en `restricciones.py`. Go lee la misma lista desde `nucleo.json`, así que el cambio aplica en los dos.
- Ahora «Muffin inglés», «Muffin inglés de trigo» y «Muffin inglés integral» cuentan como gluten. Los panqués ya contaban porque su nombre incluye «panqué».
- No se agregó «muffin» a secas para que los muffins de huevo, que no llevan harina, sigan siendo sin gluten.
- Paridad Python y Go: CORRECTA (1451 alimentos).

**Revisión de referencias repetidas:** se revisaron por DOI y PMC todas las referencias de los bloques 32 a 34 y ninguna se repite. Las 28 referencias que comparten artículos distintos son guías y fichas de técnica anteriores que citan a propósito las mismas fuentes base.

**Pruebas:** recetas 158/0.

## 26 de diciembre de 2026: versión 2.184.0, 11 artículos nuevos de Recuperación y sueño

**Por qué Recuperación y sueño:** era la categoría con menos artículos de investigación (48). Ahora tiene 59 y la app suma **592 artículos**.

**Bloque 34 (`data/articulos_inv33.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Dormir mejor mejora la salud mental | Scott 2021, Sleep Med Rev (65 ensayos) | Menos depresión, ansiedad y estrés |
| Dormir poco durante una dieta | Wang 2018, Sleep (36 adultos) | Mismo peso perdido, pero menos grasa |
| Dormir poco y pesas | Knowles 2018, JSAMS (17 estudios) | Bajan los ejercicios compuestos |
| Melatonina | Fatemeh 2022, J Neurol (23 ensayos) | Mejora un poco la calidad del sueño |
| Manzanilla | Kazemi 2024 (10 estudios) | Menos despertares, no más horas |
| Música para dormir | Jespersen 2022, Cochrane (13 estudios) | Mejor calidad de sueño percibida |
| Cinta en la boca | Rhee 2025, PLoS One (10 estudios) | Moda con riesgos |
| Triptófano | Sutanto 2022, Nutr Rev | Menos tiempo despierto en la noche |
| Pausas en adultos mayores | Yang 2022 (15 ensayos) | La pausa debe ser más corta que el tiempo entrenado |
| Calor o frío para las agujetas | Wang 2021 (32 ensayos) | Los dos alivian el dolor |
| Valeriana | Shinjyo 2020 (60 estudios) | Depende del producto |

**Revisión de repetidos:**
- Al comparar por DOI y PMC se encontraron 4 candidatos que ya estaban en la app, en otras categorías: Lamon 2021, Al Khatib 2017, Mah 2021 y Grgic 2019.
- Se cambiaron por otros estudios y se agregó uno más.
- Desde ahora, la búsqueda de repetidos se hace por DOI y PMC en todas las referencias, no solo por autor.

**Pruebas:** artículos 48/0.

## 26 de diciembre de 2026: versión 2.183.0, auditoría completa

**Resultado:** 0 hallazgos. Se revisaron 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.179 a 2.182.

**Totales:** 581 artículos y 790 recetas.

## 26 de diciembre de 2026: versión 2.182.0, 20 cenas más

**Por qué:** las cenas eran el tipo con menos recetas (140). Con este lote suben a 160 y la app llega a **790 recetas**.

**Lote 2.182.0** (`scripts/recetas/recetas_ab.py` y `construir_ab.py`): de 295 a 422 kcal. Se evitaron más fajitas, quesadillas, tostadas horneadas y sándwiches.
- **Cocina mexicana:** tacos de huitlacoche con panela, tacos de flor de jamaica con frijol (vegana, aprovecha la flor del agua), sopa de milpa con panela, chiles poblanos rellenos de atún al horno (sin capear) y bistec encebollado con frijoles.
- **Cocina de otros países:** ensalada griega con garbanzo y feta, berenjena a la parmesana horneada, ensalada de alubias con atún, rollos de col rellenos de pavo, pollo en salsa de cacahuate, ensalada tailandesa de pollo, bowl mediterráneo con tzatziki, pollo tandoori, y tilapia al pesto de albahaca.
- **Vegetarianas y veganas:** 8 vegetarianas, 4 de ellas veganas (sopa de lenteja roja, revuelto de tofu, tacos de jamaica y coliflor rostizada con tahini).

**Etiquetas:**
- La sopa de milpa lleva caldo de pollo y no se marca vegetariana; su consejo indica usar caldo de verduras.
- La crema de jitomate con pan no se marca sin gluten.
- Se agregó una prueba para cada caso.
- **Corrección de la prueba:** el patrón de gluten de la prueba nueva marcaba por error el tahini, porque su nombre dice «pasta de ajonjolí». Ahora solo cuenta la pasta de trigo. El clasificador de la app ya lo hacía bien.

**Pruebas:** recetas 152/0.

## 26 de diciembre de 2026: versión 2.181.0, 10 artículos nuevos de Ganar músculo

**Por qué Ganar músculo:** era la categoría con menos artículos de investigación (47). Ahora tiene 57 y la app suma **581 artículos**.

**Bloque 33 (`data/articulos_inv32.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Curl femoral sentado o acostado | Maeo 2021, MSSE (20 adultos) | Sentado: +14 % frente a +9 % |
| Tríceps por encima de la cabeza | Maeo 2023, EJSS (21 adultos) | Crecimiento sustancialmente mayor, con menos carga |
| Hip thrust o sentadilla | Plotkin 2023, Front Physiol (34 jóvenes) | Mismo crecimiento de glúteos |
| Sentadilla profunda o media | Kubo 2019, EJAP | Glúteo +6.7 % frente a +2.2 % |
| Pantorrilla de pie o sentado | Kinoshita 2023, Front Physiol | Gemelo lateral +12.4 % frente a +1.7 % |
| Pantorrilla en la parte baja | Kassiano 2023, JSCR (mujeres) | +15.2 % frente a +6.7 % con rango completo |
| Volante de inercia | Núñez Sánchez 2017 (13 estudios) | Más músculo y fuerza en poco tiempo |
| Velocidad o porcentaje del 1RM | Liao 2021, PLoS One (6 estudios) | Resultados iguales |
| Electroestimulación tras la cirugía de ligamento cruzado | Li 2025 | Más fuerza de cuádriceps, sobre todo si se empieza pronto |
| Volumen en adultos mayores | Radaelli 2025, Sports Med (151 ensayos) | Poco volumen ya mejora la función y el músculo |

**Revisión:**
- No se repitió ningún estudio: los artículos de Kassiano que ya existían son otros estudios.
- Todos los artículos citados en «Revisa también» existen en la app.

**Pruebas:** artículos 47/0.

## 26 de diciembre de 2026: versión 2.180.0, 20 colaciones más

**Por qué:** las colaciones eran el tipo con menos recetas (132). Con este lote suben a 152 y la app llega a **770 recetas**.

**Lote 2.180.0** (`scripts/recetas/recetas_aa.py` y `construir_aa.py`): de 125 a 299 kcal. Se evitaron más variantes de yogur con fruta, cottage, hummus, edamame y galletas de arroz.
- **Con proteína:** huevos rellenos de aguacate, chicharrones de panela al horno, tostadas de nopal con atún, champiñones rellenos de atún, pinchos de pollo con piña, bolitas de arroz con atún (estilo onigiri), brochetas de melón con jamón de pavo, rollos de jamón con espárragos, muffins de calabacita y queso, y gelatina de yogur con fresas.
- **Dulces sin azúcar o con muy poca:** mango con «chamoy» casero, plátano congelado con chocolate oscuro, bolitas de requesón con coco, y yogur con durazno y pistache.
- **Otras:** mini pizzas de pan pita, nachos de camote horneados, sándwich de requesón y pepino, licuado de pepino y piña, ensalada de frutas con chile y ceviche de champiñón (vegano).

**Nota:** la gelatina lleva grenetina, que es de origen animal, y la app no la marca como vegetariana. Se agregó una prueba para comprobarlo.

**Pruebas:** recetas 146/0.

## 26 de diciembre de 2026: versión 2.179.0, 10 artículos nuevos de Suplementos

**Por qué Suplementos:** era la categoría con menos artículos de investigación (46). Ahora tiene 56 y la app suma **571 artículos**.

**Bloque 32 (`data/articulos_inv31.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Magnesio y presión | Argeros 2025, Hypertension (38 ensayos) | −2.8 mmHg; −7.7 mmHg en hipertensos con medicamento |
| Omega-3 y presión | Zhang 2022, JAHA (71 ensayos) | Dosis óptima de 2 a 3 g al día |
| Cúrcuma y artrosis de rodilla | Wai 2025 (17 estudios) | Menos dolor, con certeza baja |
| Cromo | Tsang 2019 (21 ensayos) | −0.75 kg; relevancia dudosa |
| Bebidas energéticas | Fletcher 2017, JAHA (18 personas) | QT más largo y presión más alta que la cafeína sola |
| Jengibre y cólicos | Moshfeghinia 2024 (24 estudios) | Tan eficaz como un antiinflamatorio |
| Espirulina | Shiri 2025 | Mejora lípidos, presión y peso como complemento |
| Vitamina K con D | Kuang 2020 (8 ensayos) | Más densidad ósea, mejor con K2 |
| Leucina en sarcopenia | Huang 2025 (11 estudios) | Posible mejora, con evidencia baja |
| Creatina y hueso en la posmenopausia | Chilibeck 2023 (237 mujeres, 2 años) | No cambió la densidad ósea |

**Seguridad:**
- Se advierte de interacciones con anticoagulantes (omega-3, cúrcuma y vitamina K).
- Se pide no suspender los medicamentos para la presión.
- Se recomienda elegir espirulina con certificación de pureza.

## 26 de diciembre de 2026: versión 2.178.0, auditoría completa

**Resultado:** 0 hallazgos con 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces revisados sin problemas. Incluye el contenido de las versiones 2.174 a 2.177 y la corrección de la miel de maple.

**Totales:** 561 artículos y 750 recetas.

## 26 de diciembre de 2026: versión 2.177.0, 20 post-entrenos (16 vegetarianos) y corrección de la miel de maple

**Por qué:** el post-entreno seguía siendo el tipo con menos recetas (131) y el lote anterior no tenía opciones vegetarianas. Este lote trae 16 vegetarianas, 9 de ellas veganas. El post-entreno sube a 151 y la app llega a **750 recetas**.

**Lote 2.177.0** (`scripts/recetas/recetas_z.py` y `construir_z.py`): de 438 a 587 kcal y 21 g o más de proteína.
- **Veganos:** bowl de tofu teriyaki, tempeh salteado con arroz, tofu en salsa verde, burrito de frijol, arroz y tofu, curry de garbanzo, tacos de lenteja a la mexicana, ensalada de quinoa con edamame y mango, y bowl de soya texturizada.
- **Vegetarianos:** pasta con lentejas y espinaca, pasta con requesón, hamburguesa de garbanzo, pan pita con falafel horneado, cuscús con garbanzo y huevo, garbanzos con espinaca y huevo, ensalada de pasta con huevo y garbanzo, y huevos con frijoles y plátano macho.
- **Con carne o pescado:** pollo tikka con yogur, tacos de pescado empanizado al horno, bistec en salsa roja y pollo en salsa de cacahuate con fideos de arroz.

**Error corregido en el clasificador** (`restricciones.py` y `servidor_go/nutricion_base.go`): la «Miel de maple» y la «Miel de caña» se marcaban como miel de abeja, así que quitaban la etiqueta vegana. Ahora no cuentan como miel. La paridad entre Go y Python se mantiene en los 1451 alimentos.

**Ajustes:** cuatro recetas pasaban de 600 kcal y el curry no llegaba a 20 g de proteína. Se ajustaron arroz, aguacate y garbanzo.

**Pruebas:** recetas 141/0, con comprobaciones nuevas de al menos 12 opciones vegetarianas y de que el tofu con maple es vegano.

## 26 de diciembre de 2026: versión 2.176.0, 10 artículos nuevos de Mujeres y etapas de vida

**Por qué esta categoría:** estaba empatada con Suplementos como la que tenía menos artículos (46). Ahora tiene 56 y la app suma **561 artículos**.

**Bloque 31 (`data/articulos_inv30.py`):** embarazo, posparto, infancia, adolescencia y vejez. Todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Embarazo y parto prematuro | Wen 2017 (37 estudios) | −17 % en cohortes; los ensayos no lo confirman |
| Mayores hospitalizados | Sáez de Asteasu 2024 (130 pacientes de 88 años) | Unos días de ejercicio mejoran la movilidad |
| Pesas tras cáncer de mama | Hasenoehrl 2020 | No empeoran el linfedema y aumentan la fuerza |
| Niños con TDAH | Sun 2022 (15 ensayos) | Mejor atención y funciones ejecutivas |
| Niños con autismo | Ji 2023 (13 estudios) | Mejores habilidades motrices |
| Pesas y mente después de los 60 | Coelho-Junior 2022 (18 estudios) | Mejor función cognitiva |
| Especialización deportiva temprana | Bell 2018, Pediatrics | +81 % de lesiones por sobreuso |
| Deporte en adolescentes | Panza 2020 (122,056 adolescentes) | Menos ansiedad y depresión |
| Pantallas en la adolescencia | Haghjoo 2022 (44 estudios) | +27 % de sobrepeso |
| Suelo pélvico después del parto | Beamish 2025, BJSM | −37 % de escapes y −56 % de prolapso |

## 26 de diciembre de 2026: versión 2.175.0, 20 desayunos más

**Por qué:** el desayuno era el tipo con menos recetas (126). Con este lote sube a 146 y la app llega a **730 recetas**.

**Lote 2.175.0** (`scripts/recetas/recetas_y.py` y `construir_y.py`): de 323 a 514 kcal. Se revisaron los nombres contra las 710 recetas para evitar más variantes de omelette, avena, hot cakes y bowls de yogur.
- **Mexicanos:** gorditas horneadas de huevo con frijol, quesadillas de huevo y espinaca, huevos a la diabla, tacos de huevo con champiñones, molletes con champiñones y panela, burrito de claras con pavo, y tofu revuelto a la mexicana (vegano).
- **Horneados sin azúcar añadida:** pan de elote, avena horneada de zanahoria (sabor a pastel de zanahoria) y hot cakes de camote.
- **Salados:** crepas de espinaca y panela, huevos estrellados con papas al horno, bowl de huevo con arroz integral, omelette de papa y pan pita con hummus y huevo.
- **Rápidos:** sándwich de cottage con fresas, sándwich de huevo y pavo, huevos cocidos con pan de centeno, licuado de papaya con avena y kéfir con avena y fresas.

**Pruebas:** recetas 135/0.

## 26 de diciembre de 2026: versión 2.174.0, 10 artículos nuevos de Salud y movimiento

**Por qué Salud y movimiento:** era la categoría con menos artículos de investigación (45). Ahora tiene 55 y la app suma **551 artículos**.

**Bloque 30 (`data/articulos_inv29.py`):** el ejercicio en más enfermedades y lesiones comunes. Todos los estudios son de 2017 a 2024, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Asma | Hansen 2020 (11 estudios) | Mejor control y algo de función pulmonar |
| Enfermedad renal crónica | Villanego 2020 | No daña el riñón y mejora capacidad y calidad de vida |
| Tendón de Aquiles | van der Vlist 2021 (29 ensayos) | Ejercicios de pantorrilla como primer tratamiento |
| Esguince de tobillo | de Vasconcelos 2018 (12 estudios) | El equilibrio lo previene 38 % |
| Fibrilación auricular | Elliott 2023 (120 pacientes) | Sin arritmia al año: 40 % frente a 20 % |
| Claudicación (mala circulación) | Lane 2017, Cochrane (32 ensayos) | Caminas más distancia sin dolor |
| Colon irritable | Nunan 2022, Cochrane (11 ensayos) | Menos síntomas, con evidencia muy incierta |
| Esquizofrenia | Yang 2024 (47 estudios) | Mejoran síntomas, ánimo y cognición |
| COVID persistente | Zheng 2024 (23 estudios) | Menos fatiga y falta de aire |
| Dolor en la parte de enfrente de la rodilla | Manojlović 2021 | Fortalecer la cadera además de la rodilla |

**Descartados:**
- Un estudio de Aquiles que medía frecuencia y no tratamiento.
- La versión 2014 de la revisión de claudicación, porque se usó la de 2017.

**Honestidad en las cifras:** se quitó una equivalencia en minutos de caminata que no venía en el resumen del estudio de esquizofrenia.

## 26 de diciembre de 2026: versión 2.173.0, auditoría completa

**Resultado:** 0 hallazgos con 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces revisados sin problemas. Incluye el contenido de las versiones 2.169 a 2.172 y la corrección de las cremas vegetales.

**Totales:** 541 artículos y 710 recetas.

## 26 de diciembre de 2026: versión 2.172.0, 20 post-entrenos más

**Por qué:** el post-entreno seguía siendo el tipo con menos recetas (111). Con este lote sube a 131 y la app llega a **710 recetas**.

**Lote 2.172.0** (`scripts/recetas/recetas_x.py` y `construir_x.py`): de 390 a 555 kcal y de 30 a 50 g de proteína. Ninguno es licuado. Se revisaron los nombres contra las 690 recetas; los huevos divorciados, los motuleños, el pozole, el mole y los chilaquiles verdes ya existían.
- **Antojitos mexicanos ligeros:** sopes horneados de pollo, tlayuda ligera, huaraches de nopal con bistec, enchiladas suizas con yogur, tacos de pollo adobado con piña y fideo seco con pollo.
- **Pollo:** al limón con orzo, empanizado al horno con avena y puré, al horno con papas, arroz frito, pan árabe con salsa de yogur y pepino, y milanesa al horno en sándwich.
- **Pescados y mariscos:** salmón teriyaki, atún en salsa de jitomate con pasta, pasta con camarones al chipotle, arroz con atún y elote, y quinoa con camarones.
- **Res:** bowl tex-mex de carne molida, papa rellena de carne molida y los huaraches.
- **Bowl de quinoa:** con pollo, elote y frijol.

**Nota:** este lote no incluye opciones vegetarianas; los lotes anteriores de post-entreno sí las tienen (tofu, soya, huevo y lenteja).

**Pruebas:** recetas 130/0.

## 26 de diciembre de 2026: versión 2.171.0, 10 artículos nuevos de Pérdida de grasa

**Por qué Pérdida de grasa:** estaba empatada con Salud y movimiento como la categoría con menos artículos de investigación (45). Ahora tiene 55 y la app suma **541 artículos**.

**Bloque 29 (`data/articulos_inv28.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Cirugía bariátrica y diabetes | Schauer 2017, NEJM (150 pacientes, 5 años) | Glucosa controlada: 29 % con bypass y 23 % con manga frente a 5 % |
| Keto o mediterránea con diabetes | Gardner 2022 (40 personas, cruzado) | La glucosa mejoró igual; la keto sube el LDL y cuesta más sostenerla |
| Orforglipron en pastilla | Wharton 2025, NEJM (3,127 personas) | Hasta −11.2 % de peso; con receta |
| Semaglutida en adolescentes | Weghuber 2022, NEJM (201 adolescentes) | IMC −16.1 %; con receta |
| Programas conductuales | LeBlanc 2018, JAMA (122 ensayos) | −2.4 kg y −33 % de diabetes en prediabetes |
| Sustitutos de comida | Astbury 2019 (23 ensayos) | −1.4 kg; −6.1 kg con apoyo intensivo |
| Platos chicos | Vargas-Alvarez 2021 | Los platos chicos solos no ayudan; tazones y cucharas chicas, un poco |
| Artrosis de rodilla y peso | Messier 2022, JAMA (823 personas) | −8 % de peso; mejora del dolor pequeña |
| Bajar de peso en pareja o grupo | Jensen 2024 (24 ensayos) | Efecto al final del programa |
| Relojes de actividad | Yen y Chiu 2019 (19 ensayos) | Ayudan, sobre todo con 12 semanas o más |

**Descartados:**
- La alimentación con horario restringido (Lowe 2020) ya estaba citada.
- Un estudio de apetito era demasiado técnico (variante genética).
- Otros resultados no respondían la pregunta: análisis de costos y estudios de evento cerebral.

**Seguridad:**
- Los artículos de medicamentos aclaran que requieren receta y seguimiento.
- El de adolescentes, que la decisión es de un especialista.
- El de cirugía menciona que el estudio tuvo financiamiento de la industria.

## 26 de diciembre de 2026: versión 2.170.0, 20 colaciones más y corrección de las cremas vegetales

**Por qué:** las colaciones eran el tipo con menos recetas (112) después de la ronda de post-entrenos y cenas. Con este lote suben a 132 y la app llega a **690 recetas**.

**Lote 2.170.0** (`scripts/recetas/recetas_w.py` y `construir_w.py`): de 129 a 264 kcal. Se revisaron los nombres contra todas las recetas; el licuado verde, los muffins de plátano y avena y la avena remojada ya existían y se cambiaron por otras.
- **Con proteína:** queso panela asado con salsa verde, coctel de camarón ligero, ceviche de pescado con pepino, tostadas de jícama con atún, brochetas tipo caprese con panela, champiñones al ajillo con panela, sopa fría de pepino y yogur, requesón con frambuesas y mini burrito de pavo.
- **Dulces sin azúcar o con muy poca:** paletas de yogur y mango, manzana al horno con nuez, frappé casero de café, smoothie bowl de fresa y plátano, y uvas congeladas.
- **Otras:** chips de nopal horneados con guacamole, bastones de calabacita con parmesano, plátano con crema de almendra, kiwis con almendras, manzana con panela y galletas de arroz con aguacate y huevo.

**Error corregido en el clasificador de restricciones** (`restricciones.py` y `servidor_go/nutricion_base.go`):
- **El problema:** al construir el lote, la «Crema de almendra» salió como lácteo. La regla tomaba cualquier «crema» como lácteo, salvo la de cacahuate. Así, las cremas de almendra, nuez de la India, semilla de girasol y coco se ocultaban o se marcaban mal para quien sigue una dieta vegana o sin lácteos.
- **La corrección:** ahora hay una lista de cremas vegetales, igual en Python y en Go. La crema de avellana con cacao y las cremas de sopa enlatadas sí llevan leche y siguen marcadas como lácteo.
- **Comprobación:** la paridad de restricciones da igual en Go y Python para los 1451 alimentos.

**Pruebas:** recetas 125/0, con una comprobación nueva de que la crema de almendra es vegana; paridad de restricciones correcta.

## 26 de diciembre de 2026: versión 2.169.0, 10 artículos nuevos de Nutrición

**Por qué Nutrición:** era la categoría con menos artículos de investigación (42). Ahora tiene 52 y la app suma **531 artículos**.

**Bloque 28 (`data/articulos_inv27.py`):** todos los estudios son de 2018 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Sustituto de sal con potasio | Neal 2021, NEJM (20,995 personas) | −14 % de infartos cerebrales y −12 % de muertes |
| Grasa saturada | Hooper 2020, Cochrane (15 ensayos) | Reducirla baja 21 % los eventos cardiovasculares |
| Carne roja y procesada | Zeraatkar 2019 (55 cohortes) | Asociaciones muy pequeñas; certeza baja |
| Lácteos | Dehghan 2018, PURE (136,384 personas) | Más de 2 porciones al día, menos mortalidad |
| Arroz blanco | Bhavadharini 2020, PURE | Riesgo de diabetes solo con 3 tazas o más al día |
| Huevo | Drouin-Chartier 2020, BMJ | Hasta un huevo al día no sube el riesgo |
| Fermentados | Wastyk 2021, Cell | Más diversidad de microbiota y menos inflamación |
| Saltarse el desayuno | Wang 2024 (9 cohortes) | Más mortalidad, con evidencia débil |
| Dieta planetaria | Wang 2025 (37 cohortes) | Menos mortalidad y enfermedades crónicas |
| Dieta MIND | Barnes 2023, NEJM (604 personas, 3 años) | No superó a la dieta control en la memoria |

**Descartados por repetidos:** café (Poole 2017), cenar tarde (Vujović 2022) y DIETFITS (baja en grasa o en carbohidratos).

**Honestidad en las cifras:**
- Se corrigió el número de participantes del artículo de huevo para usar solo lo que dice el resumen.
- Los artículos observacionales (carne, lácteos, desayuno, dieta planetaria) aclaran que muestran asociaciones.
- El ensayo MIND reporta que no hubo diferencia.

## 26 de diciembre de 2026: versión 2.168.0, auditoría completa

**Resultado:** 0 hallazgos con 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces revisados sin problemas. Incluye el contenido de las versiones 2.164 a 2.167 (20 artículos y 40 recetas) con el estilo de vidrio.

**Totales:** 521 artículos y 670 recetas.

## 26 de diciembre de 2026: versión 2.167.0, 20 cenas más

**Por qué:** con las cenas (120) se completa la ronda de tipos de receta. Con este lote suben a 140 y la app llega a **670 recetas**.

**Lote 2.167.0** (`scripts/recetas/recetas_v.py` y `construir_v.py`): de 243 a 409 kcal, cenas ligeras con buena proteína. Se evitaron las fajitas, quesadillas, tostadas y sándwiches, que ya eran muchos, y se revisaron los nombres contra todas las recetas. El caldo de pollo, la ensalada César y la pechuga rellena ya existían y se cambiaron por otras.
- **Sopas y cremas:** caldo de res ligero, sopa de fideo con pollo, crema de champiñones sin crema, minestrone con frijol, sopa de tofu y espinaca estilo oriental, y gazpacho con huevo.
- **Ensaladas y frescas:** pollo con vinagreta de mostaza, espinaca con pollo, fresa y nuez, rollitos de lechuga con camarón y mango, salpicón de pollo y aguacate relleno de atún.
- **Al horno o a la plancha:** pizza de tortilla con pollo, huevos al horno en salsa de jitomate (estilo shakshuka), brochetas de camarón, pollo a las finas hierbas, portobello relleno y pescado al ajillo.
- **Bajas en carbohidrato:** tacos de lechuga con carne molida, arroz de coliflor con pollo y espagueti de calabacita.

**Pruebas:** recetas 120/0. Ahora revisa este lote: entre 200 y 600 kcal, y nada con soya, pasta, pan, fideo o tortilla de harina marcado sin gluten.

## 26 de diciembre de 2026: versión 2.166.0, 10 artículos nuevos de Recuperación y sueño

**Por qué Recuperación y sueño:** era la categoría con menos artículos de investigación (38). Ahora tiene 48 y la app suma **521 artículos**.

**Bloque 27 (`data/articulos_inv26.py`):** todos los estudios son de 2017 a 2026, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Terapia para el insomnio en app | Hwang 2025 (29 ensayos, 9,475 personas) | Funciona; mejor con apoyo de un terapeuta |
| Relojes de sueño | Chinoy 2021 (7 dispositivos) | Detectan bien el sueño, no tanto las fases |
| Respiración lenta | Laborde 2022 (223 estudios) | Activa el sistema de descanso |
| Yoga en mujeres | Wang 2020 (19 estudios) | Mejor calidad del sueño; sin efecto claro en el insomnio |
| Tai chi | Li 2020 (20 ensayos) | Mejor calidad del sueño |
| Aceite de lavanda | Shen 2026 (11 ensayos) | Ayuda un poco; evidencia limitada |
| Manta con peso | Wong 2024 (9 estudios) | Menos ansiedad; efecto incierto en el sueño |
| Agua fría o alternada | Higgins 2017 (23 estudios) | Agua fría para rendir al día siguiente; la alternada solo baja la fatiga percibida |
| Dormir poco y dolor | Chang 2022 (31 estudios) | Más sensibilidad al dolor |
| Jet lag en deportistas | Janse van Rensburg 2020 | Todavía no hay una estrategia probada |

**Descartados:** el estudio de pistola de masaje (era de cuello, no de recuperación), uno de cronotipo (era de presión arterial) y uno de yoga solo en cáncer de mama.

**Ajuste:** el consejo de luz para el jet lag dice «en los horarios de día del destino», porque la mejor hora depende de la dirección del viaje.

## 26 de diciembre de 2026: versión 2.165.0, 20 post-entrenos más

**Por qué:** el post-entreno seguía siendo el tipo con menos recetas (91). Con este lote sube a 111 y la app llega a **650 recetas**.

**Lote 2.165.0** (`scripts/recetas/recetas_u.py` y `construir_u.py`): de 384 a 568 kcal y de 25 a 54 g de proteína. Ninguno es licuado. Se revisó contra las 630 recetas que ya había para no repetir platillos (tinga, chilaquiles, poke, enchiladas, salpicón y picadillo ya existían).
- **Pollo:** teriyaki casero, a la naranja, al chipotle en tacos, gringas con piña, hamburguesa casera con papas al horno, arroz con champiñones al ajo, pasta en salsa de yogur y espinaca, y bowl de frijol negro con plátano macho.
- **Res y cerdo:** bistec a la mexicana, res salteada al wok, camote con carne molida magra y lomo de cerdo a la plancha con camote y piña.
- **Pescados y mariscos:** arroz con camarones a la mexicana, cuscús con camarones, tilapia a la mexicana con papas, pasta integral con atún y brócoli, y ensalada tibia de papa, huevo y atún.
- **Vegetarianos:** waffles de avena y claras, revuelto de huevo y champiñones y, vegana, pasta boloñesa de lenteja y soya.

**Ajuste:** el perejil fresco no existe en la base; se usó cilantro.

**Pruebas:** recetas 115/0. Ahora revisa este lote: sin licuados, entre 300 y 600 kcal, 20 g o más de proteína, y nada con soya, pasta, pan, avena, cuscús o tortilla de harina marcado sin gluten.

## 26 de diciembre de 2026: versión 2.164.0, 10 artículos nuevos de Ganar músculo

**Por qué Ganar músculo:** era la categoría con menos artículos de investigación (37). Ahora tiene 47 y la app suma **511 artículos**.

**Bloque 26 (`data/articulos_inv25.py`):** dudas prácticas de entrenamiento que no estaban cubiertas. Todos los estudios son de 2018 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Ganar músculo con déficit | Murphy y Koehler 2022 | Con unas 500 kcal/día de déficit no se gana masa magra; la fuerza sí sube |
| Unilateral o bilateral | Kassiano 2025 (9 estudios) | Mismo músculo; la fuerza es específica |
| Mañana o tarde | Grgic 2019 (11 estudios) | Mismos resultados a cualquier hora |
| Series en racimo | Davies 2021 (29 estudios) | Mismos resultados, posiblemente con menos fatiga |
| Saltos (pliometría) | Arntz 2022 (15 estudios) | Crecimiento pequeño a moderado en cuádriceps |
| 100 g de proteína de una vez | Trommelen 2023 | Respuesta mayor y de más de 12 h que con 25 g |
| Parciales en estiramiento | Wolf 2025 (30 personas) | Igual que el rango completo |
| Estiramiento crónico | Warneke 2024 (42 estudios) | Crecimiento pequeño, solo con mucho tiempo |
| Estirar con peso entre series | Wadhi 2022 (26 personas) | No suma músculo |
| Pesas antes que cardio | Eddens 2018 | +6.9 % de fuerza de piernas; mismo músculo |

**Descartados por repetidos:** descarga, superávit, calentamiento y proteína antes de dormir, que ya tienen artículo en Recuperación o Nutrición.

## 26 de diciembre de 2026: versión 2.163.0, auditoría completa con el estilo de vidrio

**Resultado:** 0 hallazgos con 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces revisados sin problemas. Confirma en toda la página que el estilo de vidrio de la 2.162.0 no deja textos con poco contraste, bloques blancos en tema oscuro ni desbordes, después del ajuste de los textos chicos de color.

## 26 de diciembre de 2026: versión 2.162.0, estilo de vidrio (bordes de luz y transparencias)

**Pedido del dueño:** tomar como inspiración el estilo de una página de referencia que le gustó, sin cambiar el diseño ni los apartados de FitBase: solo los bordes y las transparencias, en tema claro y oscuro, y también en la portada. Revisó la vista previa de antes y después y la aprobó («me parece excelente diseño»).

**De la referencia solo se tomó la técnica**, no su contenido ni su estructura:
- Superficies translúcidas.
- Borde fino de luz (blanco al 10–16 %) con un reflejo interior arriba.
- Sombras suaves y desenfoque en lo que flota.

**Nueva hoja `static/css/vidrio.css`:** se carga al final de `servidor_go/plantillas/base.html`, después de las hojas propias de cada página, como la portada. No borra estilos anteriores.
- **Fondo ambiental:** fijo y en su propia capa, teñido con el color de cada sección (azul en Hoy, verde en Comer, naranja en Entrenar…), para que las transparencias se noten.
- **Translúcidos sin desenfoque:**
  - tarjetas, indicadores, barra lateral y recetas;
  - botones secundarios, pestañas y campos.

  Con fondo translúcido, borde de luz y reflejo interior. No llevan desenfoque porque en la 2.101 se vio que vuelve lenta la página.
- **Con desenfoque:** solo lo que flota sobre el contenido. Las barras superior e inferior del celular son translúcidas. El buscador, las notificaciones, el menú y la invitación de la guía son más opacos para que su texto se lea bien.
- **Portada:**
  - barra superior de vidrio con borde de luz;
  - botones secundarios translúcidos y tarjetas flotantes de vidrio sobre el teléfono;
  - tarjetas de ejercicios y de planes, y etiquetas de perfiles, con el mismo vidrio.
- **Accesibilidad:** si el sistema pide reducir transparencias, las superficies vuelven a ser sólidas. Al imprimir o guardar en PDF, el fondo es blanco y sin efectos.

**Contraste:** la auditoría completa con el vidrio encontró 17 hallazgos, todos en tema claro. El naranja de «Entrenamiento de hoy», la píldora del grupo muscular en Ejercicios y el «Porciones y detalle» de Alimentos bajaron de 3:1 al quedar sobre superficies translúcidas. Se oscurecieron un poco solo esos textos chicos y solo en tema claro. Se volvió a medir con la misma función de la auditoría en 8 páginas, en claro y oscuro y en computadora y celular: 0 problemas de contraste. Solo queda la pantalla blanca del teléfono de muestra en la portada, que ya estaba aceptada por diseño.

**Pruebas:**
- Navegación 464/0.
- Diagnóstico.
- Prueba de actualización desde la 2.161.0.

## 26 de diciembre de 2026: versión 2.161.0, 10 artículos nuevos de Suplementos

**Por qué Suplementos:** era la categoría con menos artículos de investigación (36). Ahora tiene 46 y la app pasa los **500 artículos (501)**.

**Bloque 25 (`data/articulos_inv24.py`):** todos los estudios son de 2018 a 2026, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Coenzima Q10 con estatinas | Qu 2018 (12 ensayos) | Menos dolor y calambres; no cambia la creatina cinasa |
| Omega-3 y depresión | Liao 2019 (26 estudios) | Ayuda el EPA (60 % o más), no el DHA |
| Berberina | Elahi Vahed 2026 (23 estudios) | −0.9 kg en promedio |
| Vinagre de manzana | Hadi 2021 (9 ensayos) | −8 mg/dL de glucosa y −6 mg/dL de colesterol |
| Colágeno y piel | De Miranda 2021 (19 ensayos) | Más hidratación y elasticidad en 90 días |
| Taurina | Waldron 2018 (10 estudios) | Mejora moderada de la resistencia con una dosis |
| Calcio en suplemento | Myung 2021 (13 ensayos) | +15 % de riesgo cardiovascular en posmenopáusicas (tema debatido) |
| Probióticos y depresión | Asad 2025 (23 ensayos) | Menos síntomas como complemento |
| Vitamina D y depresión | Wang 2024 (18 ensayos) | Efecto pequeño |
| Ashwagandha y sueño | Cheah 2021 (5 ensayos) | Efecto pequeño, más claro con insomnio |

**Descartados por repetidos:** extracto de ajo, psyllium y la proteína en polvo de Morton, que ya se citan en otros artículos.

**Advertencias de seguridad:**
- Los artículos de depresión aclaran que el suplemento no sustituye el tratamiento.
- El de estatinas pide no suspenderlas sin hablar con el médico.
- El de vinagre advierte del daño al esmalte si se toma sin diluir.
- El de ashwagandha menciona los casos reportados de daño al hígado.

## 26 de diciembre de 2026: versión 2.160.0, auditoría completa

**Resultado:** 0 hallazgos con 140 páginas por rol (cliente, profesional y público), en computadora y celular, en tema claro y oscuro, y 341 enlaces revisados sin problemas. Incluye el contenido de las versiones 2.156 a 2.159: 20 artículos y 40 recetas.

**Totales:** 491 artículos y 630 recetas.

## 26 de diciembre de 2026: versión 2.159.0, 20 colaciones más

**Por qué:** las colaciones eran el segundo tipo con menos recetas (92). Con este lote suben a 112 y la app llega a **630 recetas**.

**Lote 2.159.0** (`scripts/recetas/recetas_t.py` y `construir_t.py`): de 133 a 232 kcal. Se evitaron las variantes de yogur con fruta, cottage, hummus y edamame, que ya eran muchas.
- **Con proteína:** ensalada de atún con jícama, taco de atún con pico de gallo, galletas de arroz con salmón ahumado, toronja con cottage, pan de centeno con requesón, dip de requesón con hierbas, calabacitas asadas con panela y mini sándwich de pavo.
- **Dulces sin azúcar añadida:** mug cake de avena y cacao, galletas de avena y plátano, chips de manzana horneados, brochetas de fruta con yogur, leche con cacao y plátano, y chocolate oscuro con almendras y mandarina.
- **Semillas y fruta:** apio con crema de cacahuate, ciruelas con almendras, pera con girasol, palomitas con cacao, mezcla casera de semillas y kéfir con mango y linaza.

**Advertencia añadida:** la receta con toronja avisa que puede interactuar con algunos medicamentos.

**Pruebas:** recetas 110/0. Ahora revisa este lote: entre 100 y 300 kcal, y nada con pan o avena marcado sin gluten.

## 26 de diciembre de 2026: versión 2.158.0, 10 artículos nuevos de Mujeres y etapas de vida

**Por qué esta categoría:** estaba empatada con Suplementos como la que tenía menos artículos (36). Ahora tiene 46 y la app suma **491 artículos**.

**Bloque 24 (`data/articulos_inv23.py`):** temas que no estaban cubiertos. Todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Síndrome premenstrual | Pearce 2020 (15 ensayos) | Menos síntomas, con estudios de baja calidad |
| Endometriosis | Tennfjord 2021 (3 estudios) | Todavía no se sabe si alivia el dolor |
| Depresión en el embarazo | Sánchez-Polán 2021 (15 estudios) | Las embarazadas inactivas tienen 16 % más depresión prenatal |
| Diabetes gestacional | Brown 2017, Cochrane (11 ensayos) | Baja la glucosa de la madre; no hay datos del bebé |
| Sueño en el embarazo | Yang 2020 (7 ensayos) | Mejor calidad del sueño; sin cambio en el insomnio |
| Suelo pélvico en el embarazo | Woodley 2020, Cochrane | −62 % de escapes al final del embarazo |
| Prolapso | ShahAli 2025 (8 estudios) | Mejor soporte del suelo pélvico |
| Sueño en la menopausia | Qian 2023 (17 ensayos) | Menos insomnio |
| Peso y fertilidad | Espinós 2020 (8 ensayos) | Más embarazos, sin más nacimientos y con más abortos |
| Baile y deterioro cognitivo | Tao 2023 (29 estudios) | Mejor memoria, equilibrio y ánimo |

**Descartados:** memoria después de los 50 (Northey) y hueso en la menopausia (LIFTMOR), porque ya se citan en otros artículos. Tampoco entraron la fatiga por cáncer, porque no es un tema específico de mujeres, ni el tai chi, porque el resultado era solo un protocolo.

**Honestidad en las cifras:**
- Endometriosis y fertilidad dicen claramente lo que no se ha demostrado.
- El artículo de fertilidad advierte que los programas se asociaron con más abortos espontáneos.

## 26 de diciembre de 2026: versión 2.157.0, 20 desayunos más

**Por qué:** el desayuno era el tipo principal con menos recetas (106). Con este lote sube a 126 y la app llega a **610 recetas**.

**Lote 2.157.0** (`scripts/recetas/recetas_s.py` y `construir_s.py`): de 344 a 591 kcal. Se buscó salir de las variantes de omelette, avena y hot cakes que ya había.
- **Mexicanos:** huevos tirados con frijol, machacado con huevo (con claras), tortitas de huevo con espinaca en caldillo, entomatadas rellenas de huevo, tacos de requesón con nopal, quesadillas de requesón y espinaca, huevos con flor de calabaza y elote, huevos con soya a la mexicana y huevos con pavo y nopales.
- **Dulces sin azúcar añadida:** hot cakes de requesón y plátano, pan de plátano y avena, quinoa con manzana y canela, muesli suizo remojado, cottage con mango, papaya con yogur y linaza, y bowl de amaranto con cacao.
- **Veganos:** burrito de tofu, frijol y papa; pan integral con garbanzo y aguacate; y sándwich de tofu revuelto.
- **Otro:** sándwich caliente de panela.

**Pruebas:** recetas 105/0. Ahora revisa este lote: entre 300 y 600 kcal, y nada con pan, avena o tortilla de harina marcado sin gluten.

## 26 de diciembre de 2026: versión 2.156.0, 10 artículos nuevos de Salud y movimiento

**Por qué Salud y movimiento:** volvió a ser la categoría con menos artículos de investigación (35). Ahora tiene 45 y la app suma **481 artículos**.

**Bloque 23 (`data/articulos_inv22.py`):** el ejercicio en distintas enfermedades. Todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| EPOC grave | He 2023 (6 ensayos) | +53 m de caminata y menos falta de aire |
| Insuficiencia cardiaca | Molloy 2024, Cochrane (60 ensayos) | Hospitalizaciones: 15.9 % frente a 23.8 % |
| Parkinson | Ernst 2024, Cochrane (154 ensayos) | El baile y la marcha con equilibrio ayudan más |
| Esclerosis múltiple | Razazian 2020 (31 estudios) | Menos fatiga |
| Disfunción eréctil | Silva 2017 (7 ensayos) | +3.9 puntos en el índice de función |
| Artritis reumatoide | Hu 2021 (10 revisiones) | Cualquier ejercicio es mejor que ninguno |
| Dolor de hombro (manguito rotador) | Zhang 2025 (red de 7 ejercicios) | El fortalecimiento es lo más eficaz |
| Defensas | Chastin 2021 | −31 % de infecciones y mejor respuesta a vacunas |
| Escritorios de pie | Shrestha 2018, Cochrane (34 estudios) | −100 min sentado al día |
| Dejar de fumar | Ussher 2019, Cochrane (24 ensayos) | El ejercicio no mostró ayudar a dejarlo |

**Honestidad en las cifras:**
- En esclerosis múltiple no se citan los números del resumen, porque están presentados de forma confusa.
- En dejar de fumar, el artículo dice claramente que el ejercicio no mostró ayudar.
- Se quitó un consejo que el estudio no respaldaba (que el ejercicio ayuda con el antojo).

## 26 de diciembre de 2026: versión 2.155.0, auditoría completa

**Resultado:** 0 hallazgos en toda la página: 140 páginas por rol (cliente, profesional y público), en computadora y en celular, en tema claro y oscuro, y 341 enlaces sin problemas. Incluye el contenido de las versiones 2.151 a 2.154: 20 artículos y 40 recetas.

**Totales actuales:** 471 artículos y 590 recetas.

**Pendiente:** el enlace oficial de la NOM-043 sigue sin poder comprobarse (curl código 60 con el sitio del DOF).

## 26 de diciembre de 2026: versión 2.154.0, 20 post-entrenos más

**Por qué:** los post-entrenos seguían siendo el tipo con menos recetas (71). Con este lote suben a 91 y la app llega a **590 recetas**.

**Lote 2.154.0** (`scripts/recetas/recetas_r.py` y `construir_r.py`): de 366 a 585 kcal y de 21 a 47 g de proteína por receta. Ninguno es licuado.
- **Con huevo:** arroz a la cubana ligero (con plátano macho horneado), bowl de quinoa con huevo, tortilla española de papa (con papa cocida, no frita), bowl de garbanzo y arroz con huevo, tacos de huevo con nopales y camote salteado con huevo.
- **Con pollo, atún o pescado:** ensalada de pasta con atún, pescado con papa al horno, fideos de arroz con pollo, tacos de pollo con papa, papa al horno rellena, molletes de pollo, torta de pollo con aguacate, arroz verde con pollo y atún a la mexicana.
- **Con salmón ahumado:** bowl estilo sushi y pan de centeno con salmón y huevo.
- **Veganos:** fideos soba con tofu y edamame, y tofu en salsa de cacahuate.
- **Sin cocinar:** requesón con piña, avena y miel.

**Ajustes:** a tres recetas les faltaba proteína para la etiqueta «alta proteína» y al arroz a la cubana le sobraban calorías. Se agregaron claras y se ajustaron porciones.

**Pruebas:** recetas 100/0. Ahora revisa este lote: sin licuados, entre 300 y 600 kcal, 20 g o más de proteína, y nada con soya, soba, pasta, pan o avena marcado sin gluten.

## 26 de diciembre de 2026: versión 2.153.0, 10 artículos nuevos de Pérdida de grasa

**Por qué Pérdida de grasa:** estaba empatada como la categoría con menos artículos (35). Ahora tiene 45 y la app suma **471 artículos**.

**Bloque 22 (`data/articulos_inv21.py`):** todos los estudios son de 2018 a 2022, comprobados en PubMed, con cifras del resumen oficial y sin repetir temas.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Tirzepatida | Jastreboff 2022, NEJM (2,539 personas) | −15 a −21 % de peso frente a −3 % con placebo |
| Dejar la semaglutida | Wilding 2022 (327 personas) | Se recuperan dos tercios del peso en un año |
| Comer 12 % menos durante 2 años (CALERIE) | Kraus 2019 (218 personas) | −7.5 kg y mejor presión, colesterol e insulina |
| Remisión de la diabetes (DiRECT) | Lean 2018, Lancet (306 personas) | 46 % en remisión; 86 % de quienes bajaron 15 kg |
| Dietas bajas en carbohidratos y diabetes | Goldenberg 2021, BMJ (23 ensayos) | 57 % frente a 31 % de remisión a 6 meses; menos al año |
| Nueces y peso | Li 2018 (68 estudios) | No engordan; ligera reducción de peso |
| Dormir más | Tasali 2022 (80 personas) | 1.2 h más de sueño: −270 kcal al día |
| Cafeína y peso | Tabrizi 2019 (13 ensayos) | Ayuda un poco; resultados muy variables |
| Lácteos y peso | Geng 2018 (37 ensayos) | Ayudan solo dentro de un déficit |
| Índice glucémico bajo | Perin 2022 (10 ensayos) | Ventaja solo en personas con obesidad |

**Cuidados:** los artículos de medicamentos (tirzepatida y suspensión de semaglutida) y de diabetes (DiRECT y carbohidratos) aclaran que requieren receta o supervisión médica y que no se deben suspender medicamentos por cuenta propia.

## 26 de diciembre de 2026: versión 2.152.0, 20 comidas nuevas

**Por qué:** las 161 comidas que había eran sobre todo variantes de bowl, tacos, caldos, pasta y arroz salteado. Este lote trae platillos distintos y la app llega a **570 recetas**.

**Lote 2.152.0** (`scripts/recetas/recetas_q.py` y `construir_q.py`): de 417 a 618 kcal por comida, con macros de la base de alimentos y etiquetas calculadas con `restricciones.py`.
- **Mexicanas:** tinga de pollo con arroz integral, pollo adobado al horno, carne asada con nopales y frijoles de la olla, rajas con pollo y elote (con yogur en lugar de crema), sopa seca de fideo con pollo, pescado al pastor con piña, lomo en salsa de naranja, salmón al chipotle y enchiladas rojas de panela al horno.
- **Otras cocinas:** pollo al limón, pechuga rellena de espinaca y panela, ensalada César ligera (aderezo de yogur), bowl mediterráneo, pollo al jengibre, ensalada de coditos con yogur (sin mayonesa) y pavo con puré de camote.
- **Veganas:** quinoa con frijol negro y mango, tacos de coliflor al pastor, guiso de calabaza de Castilla con garbanzo y tofu en pipián verde.

**Revisión:** lo que lleva fideo, pasta, pan o salsa de soya no se marca sin gluten. La prueba de recetas (95/0) lo comprueba para este lote, junto con el rango de 350 a 700 kcal.

## 25 de diciembre de 2026: versión 2.151.0, 10 artículos nuevos de Nutrición

**Por qué Nutrición:** era la categoría con menos artículos de investigación (32). Ahora tiene 42 y la app suma **461 artículos**.

**Bloque 21 (`data/articulos_inv20.py`):** todos los estudios son de 2017 a 2025, comprobados en PubMed y con cifras del resumen oficial. Se revisaron los títulos de todas las categorías para no repetir temas.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Azúcar añadida | Huang 2023, BMJ (73 metaanálisis) | Menos de 25 g al día (6 cucharaditas) |
| Dieta DASH | Filippou 2020 (30 ensayos) | −3.2/−2.5 mmHg, con o sin hipertensión |
| Vegetariana o vegana | Dinu 2017 (96 estudios) | −25 % de enfermedad coronaria y −8 % de cáncer |
| Potasio | Filippini 2020 (32 ensayos) | Suficiente ayuda; en exceso como suplemento, no |
| Extracto de ajo añejo | Saadh 2024 (9 ensayos) | −4 mmHg, solo con más de 1,200 mg al día |
| Jugo 100 % de fruta | Nguyen 2024 (42 estudios) | Suma peso por las calorías, sobre todo en niños |
| Pescado | Jayedi 2018 (14 cohortes) | −4 % de mortalidad cardiovascular por cada 20 g al día |
| Té | Kim y Je 2024 (38 cohortes) | 1.5–2 tazas: −10 % de mortalidad |
| Papas fritas y diabetes | Mousavi 2025, BMJ | Fritas: +20 %; cocidas o al horno: sin relación |
| Proteína vegetal y mortalidad | Naghshi 2020, BMJ (31 cohortes) | −8 % de mortalidad general |

**Regla de antigüedad más estricta:** varios artículos de los bloques 14 a 20 usan estudios publicados en 2016, que en diciembre de 2026 ya tienen poco más de 10 años. Desde este bloque solo se usan estudios de 2017 en adelante. En este bloque se cambiaron tres estudios de 2016 por versiones más recientes (ajo y pescado) o por otro tema (proteína vegetal en lugar de avena).

## 25 de diciembre de 2026: versión 2.150.0, auditoría completa

**Resultado:** 0 hallazgos en toda la página, con 140 páginas por rol (cliente, profesional y público), en computadora y en celular, en tema claro y oscuro. Incluye el contenido nuevo de las versiones 2.146 a 2.149: 30 artículos, 40 recetas y los dos artículos de suplementos que se reemplazaron.

**Balance desde la 2.135 (15 versiones):**
- **Artículos:** de 381 a 451. Se agregaron siete bloques de 10, uno por categoría, y la que tiene menos ahora es Nutrición, con 32.
- **Recetas:** de 450 a 550. Se agregaron cinco lotes de 20: post-entrenos, colaciones, desayunos, cenas y post-entrenos sin licuados.
- **Calidad:** se revisaron los 72 artículos antiguos (15 corregidos) y se corrigieron 2 artículos nuevos que repetían el estudio de otros. Las pruebas de artículos y de recetas tienen reglas nuevas que evitan repetir estos errores.

**Pendiente:** el enlace de la NOM-043 sigue sin poder comprobarse (curl código 60 con el sitio del DOF).

## 25 de diciembre de 2026: versión 2.149.0, 20 colaciones nuevas

**Por qué:** las colaciones eran el tipo con menos recetas después de los post-entrenos (72), y muchas eran variantes de yogur, cottage, hummus y edamame. Este lote trae opciones distintas y la app llega a **550 recetas**.

**Lote 2.149.0** (`scripts/recetas/recetas_p.py` y `construir_p.py`): de 129 a 287 kcal por colación, con macros de la base de alimentos y etiquetas calculadas con `restricciones.py`.
- **Con proteína:** ceviche de camarón en vasito, nopales asados con panela, pera asada con yogur, dip de yogur con pepino, tofu marinado al horno y coctel de frutas con yogur y chía.
- **Mexicanas y económicas:** totopos horneados con frijol y pico, mango con chile y pepitas, taco de frijol con nopal, mini quesadilla de panela, taco de huevo con aguacate y elote con limón y chile.
- **Para antes de entrenar o algo dulce:** fresas con chocolate oscuro, dátiles con crema de cacahuate, bolitas energéticas de avena y cacao, y barritas caseras de avena y cacahuate.
- **Otras:** mandarinas con pistaches, hummus de betabel, uvas con queso Oaxaca y guacamole con bastones de jícama.
- 19 son vegetarianas y 11 veganas.
- Los tips avisan de los alérgenos importantes: mariscos, cacahuate, frutos secos y ajonjolí.

**Pruebas:** recetas 90/0 (ahora revisa este lote: entre 100 y 300 kcal y nada con soya, avena o pan marcado sin gluten), menú y dietas y navegación.

## 25 de diciembre de 2026: versión 2.148.0, 10 artículos de Recuperación y sueño, y dos repeticiones corregidas

**Bloque 20 (`data/articulos_inv19.py`):** Recuperación y sueño era la categoría con menos artículos de investigación (28). Ahora tiene 38 y la app suma **451 artículos**.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Agua fría para el dolor muscular | Machado 2016 (9 ensayos) | Algo menos de dolor; mejor a 10–15 °C por 10–15 min |
| Recuperación activa | Ortiz 2019 (26 estudios) | 6–10 minutos suaves pueden ayudar; evidencia débil |
| Entrenar según la VFC | Manresa-Rocamora 2021 | Ventaja pequeña en la condición física |
| Baño tibio antes de dormir | Haghayegh 2019 (17 estudios) | 40–42.5 °C, 1–2 h antes: te duermes más rápido |
| Ruido blanco | Riedy 2021 (38 estudios) | Evidencia muy débil; puede empeorar el sueño |
| Luz brillante en la mañana | van Maanen 2016 (53 estudios) | Ayuda con el insomnio y el ritmo circadiano |
| Lentes para la luz azul | Luna-Rangel 2025 (3 ensayos) | Sin efecto significativo |
| Apnea del sueño | Lin 2024 (12 estudios) | −7 pausas respiratorias por hora |
| Higiene del sueño | Ruan 2025 (42 ensayos) | Ayuda poco; la terapia funciona mejor |
| Dormir más horas | Niu 2021 (17 estudios) | Darse más tiempo en cama sí aumenta el sueño |

**Repeticiones encontradas y corregidas:**
- Al revisar los temas de Recuperación se encontró que dos artículos que agregué hace poco repetían el mismo estudio que otros ya existentes:
  - «Cafeína y sueño» (2.146.0) repetía a «Café y pre-entreno en la tarde» (Gardiner 2023).
  - «Jugo de cereza ácida» (2.136.0) repetía a «Jugo de cereza ácida: ayuda un poco a recuperarte» (Hill 2021).
- Se reemplazaron por temas nuevos de suplementos: **«Fenogreco y testosterona»** (Mansoori 2020; 4 ensayos, evidencia muy limitada) y **«Vitamina D y fuerza muscular»** (Abshirini 2020; efecto no significativo).
- Así Suplementos sigue con 36 artículos, sin temas repetidos.
- **Nueva regla en la prueba de artículos:** ningún artículo de los bloques 14 en adelante puede usar como estudio principal el estudio principal de otro artículo.

**Pruebas:** artículos 34/0 (con la regla nueva) y navegación 464/0.

## 25 de diciembre de 2026: versión 2.147.0, 20 post-entrenos de comida real

**Por qué:** los post-entrenos eran el tipo de receta con menos opciones (51), y casi la mitad eran licuados. Este lote es solo de comida y la app llega a **530 recetas**.

**Lote 2.147.0** (`scripts/recetas/recetas_o.py` y `construir_o.py`): de 367 a 597 kcal y de 25 a 49 g de proteína por receta, con carbohidrato para reponer.
- **Con pollo, pavo o pescado:** pasta integral con pollo, arroz rojo con pollo y frijoles, burrito integral, enfrijoladas rellenas de pollo, cuscús con atún, quinoa con pollo y mango, wrap de pavo, pan pita con pollo y hummus, pasta con pavo molido, tilapia con arroz y frijoles, sándwich de pollo en pan de centeno, bagel con huevo y pavo, esquites con pollo y yogur, y pollo en pipián verde con arroz.
- **Vegetarianos:** plátano macho horneado con frijoles y huevo, arroz integral salteado con huevo y yogur con plátano y avena tostada.
- **Veganos:** bowl de lentejas, arroz y tofu; tacos de soya texturizada; y tofu revuelto con papa.

**Correcciones durante la construcción:**
- Dos nombres ya existían; se cambió uno («Enfrijoladas rellenas de pollo») y el pozole se reemplazó por pollo en pipián, que no estaba.
- El arroz rojo con pollo pasaba de 600 kcal; se ajustó la porción.
- Se quitó «sin cocinar» del wrap, porque la tortilla se calienta.

**La prueba de recetas** (85/0) ahora revisa este lote:
- Que ninguna receta sea licuado.
- Que todas tengan entre 300 y 600 kcal y al menos 20 g de proteína.
- Que nada con soya, cuscús, pasta, pan o avena se marque sin gluten.

## 25 de diciembre de 2026: versión 2.146.0, 10 artículos nuevos de Suplementos

**Por qué Suplementos:** volvió a ser la categoría con menos artículos de investigación (26). Ahora tiene 36 y la app suma **441 artículos**.

**Bloque 19 (`data/articulos_inv18.py`):** metaanálisis de 2016 a 2025 comprobados en PubMed, con cifras del resumen oficial y sin repetir temas que ya existían.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Creatina y riñones | Naeini 2025 (21 estudios) | Sube la creatinina, pero la filtración renal no cambia |
| Enjuague de carbohidratos | Brietzke 2019 (13 estudios) | Algo más de potencia; el tiempo no mejora |
| L-carnitina | Pooyandjoo 2016 (9 ensayos) | −1.3 kg, y cada vez menos con el tiempo |
| Cetonas en bebida | Valenzuela 2020 (13 ensayos) | No mejoran el rendimiento |
| Glucosamina y condroitina | Zhu 2018 (30 ensayos) | La condroitina ayuda; la glucosamina, solo en la rigidez |
| Vitamina D e infecciones | Jolliffe 2021 (46 ensayos) | Protección pequeña, mejor con dosis diarias |
| Omega-3 y agujetas | Lv 2020 (12 ensayos) | Menos dolor, pero no al grado de notarse |
| Creatina y depresión | Eckert 2025 (11 ensayos) | Efecto pequeño e incierto |
| Cafeína y sueño | Gardiner 2023 (24 estudios) | −45 min de sueño; café 8.8 h antes de dormir |
| Extracto de té verde | Asbaghi 2024 (59 ensayos) | Poco efecto en el peso; precaución con el hígado |

**Cuidados:**
- El artículo de creatina y riñones no cita la cifra de creatinina del resumen, porque su unidad parece un error tipográfico; solo dice que el aumento es pequeño.
- Cuando un efecto no llega a ser clínicamente importante (omega-3 y agujetas, creatina y depresión), el artículo lo dice.

## 24 de diciembre de 2026: versión 2.145.0, auditoría completa

**Resultado:** 0 hallazgos en toda la página: 140 páginas por rol (cliente, profesional y público), en computadora y en celular, en tema claro y oscuro. Se revisaron 106 apartados del cliente, 123 del profesional y 390–393 del público. La auditoría incluye ya los artículos y las recetas nuevos de las versiones 2.141 a 2.144.

**Enlace de la NOM-043 (pendiente, con causa identificada):**
- El problema no es que el sitio del DOF esté caído: curl termina con el código 60, que significa que no puede validar el certificado de seguridad del sitio.
- Los demás sitios funcionan con el mismo proxy, así que el rechazo viene del certificado de dof.gob.mx tal como llega a este entorno.
- No se desactiva la verificación de seguridad para saltarlo; esa regla del entorno no se rompe.
- El enlace se agregará cuando se pueda comprobar, desde este entorno o desde el equipo del dueño.

## 24 de diciembre de 2026: versión 2.144.0, 10 artículos nuevos de Mujeres y etapas de vida

**Por qué:** era la categoría con menos artículos de investigación (26, empatada con Suplementos). Ahora tiene 36 y la app suma **431 artículos**.

**Bloque 18 (`data/articulos_inv17.py`):** como ya había muchos artículos de embarazo, ciclo menstrual y menopausia, el bloque cubre también la infancia, la adolescencia y la vejez. Son estudios de 2017 a 2026 comprobados en PubMed, con cifras del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Niños activos y escuela | Álvarez-Bueno 2017 (10,205 niños) | Más atención en clase y algo mejores en matemáticas y lectura |
| Niños con sobrepeso | Liu 2024 (29 estudios) | Cardio y pesas: mejor composición corporal y metabolismo |
| Depresión y ansiedad en jóvenes | Singh 2026 (375 ensayos) | Efecto moderado en ambas |
| Peso en el embarazo | Ruchat 2018 (84 estudios) | −32 % de ganancia excesiva |
| Ejercicio en el embarazo y el parto | Davenport 2019 (113 estudios) | −24 % de parto instrumentado, sin más riesgos |
| Síntomas de menopausia | Nguyen 2020 (9 ensayos) | Mejor calidad de vida física y emocional |
| Fragilidad | Yang 2024 (28 ensayos) | El ejercicio multicomponente la mejora mucho |
| Potencia en adultos mayores | Jiménez-Lupión 2023 (12 estudios) | Mejora la función relacionada con caídas (efecto pequeño) |
| Sarcopenia | Li 2024 (10 ensayos) | Proteína de suero: más músculo; con pesas, más fuerza |
| Sueño después de los 60 | Hasan 2022 (35 ensayos) | Lo mejor: resistencia muscular más caminata |

**Honestidad en las cifras:** cuando un resultado fue pequeño o quedó en el límite de la significancia (potencia en mayores) o no apareció (bochornos), el artículo lo dice.

## 24 de diciembre de 2026: versión 2.143.0, 20 cenas nuevas

**Por qué:** muchas de las 100 cenas que había eran variantes de fajitas, tostadas, quesadillas y sándwiches. Este lote trae platillos distintos y la app llega a **510 recetas**.

**Lote 2.143.0** (`scripts/recetas/recetas_n.py` y `construir_n.py`): de 314 a 481 kcal por cena, con macros de la base de alimentos y etiquetas calculadas con `restricciones.py`.
- **Pescados y mariscos:** bacalao al horno con papa, huachinango a la talla (con yogur en lugar de mayonesa), camarones al ajillo con calabacita, pescado en salsa verde con nopales y pasta integral con atún.
- **Aves y carnes:** albóndigas de pollo en caldillo, tacos de bistec con nopales asados, cuscús con pollo, sopa de chayote con pollo y brochetas de pollo con piña.
- **Vegetarianas:** chiles poblanos rellenos al horno (sin capear), ejotes con huevo, huevos rellenos de atún, ensalada de betabel con requesón y ensalada tibia de garbanzo con huevo.
- **Veganas:** sopa de habas con nopales, crema de calabaza de Castilla, alverjón guisado, ensalada de quinoa con garbanzo y tofu a la mexicana.

**Revisión de etiquetas:**
- Se quitó «omega-3» del huachinango, porque es un pescado blanco con poco omega-3.
- Se quitó «sin cocinar» de los huevos rellenos, porque los huevos se cuecen.
- El cuscús, la pasta y las albóndigas con avena no se marcan sin gluten.
- La prueba ahora comprueba estas dos reglas: nada con cuscús, pasta o avena va «sin gluten», y nada con huevo, pollo o pescado crudo va «sin cocinar».

**Pruebas:** recetas 80/0, menú y dietas 12/0 y navegación 464/0.

## 24 de diciembre de 2026: versión 2.142.0, 10 artículos nuevos de Salud y movimiento

**Por qué Salud y movimiento:** era la categoría con menos artículos de investigación (25). Ahora tiene 35 y la app suma **421 artículos**.

**Bloque 17 (`data/articulos_inv16.py`):** estudios de 2016 a 2023 comprobados en PubMed, con cifras del resumen oficial y sin repetir temas que ya existían.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Actividad física y cáncer | Moore 2016 (1.44 millones de personas) | Menos riesgo en 13 de 26 tipos de cáncer |
| Ejercicio durante y después del cáncer | Campbell 2019 (consenso ACSM) | Es seguro; mejora la fatiga, el ánimo y la función |
| Guerreros de fin de semana | O'Donovan 2017 (63,591 personas) | 1 o 2 sesiones: −30 % de mortalidad |
| Bicicleta al trabajo | Celis-Morales 2017 (263,450 personas) | −41 % de mortalidad y −45 % de cáncer |
| Correr | Pedisic 2020 (232,149 personas) | −27 % de mortalidad, aunque sea poco |
| Ráfagas de 1 a 2 minutos | Stamatakis 2022 (25,241 personas) | 3 al día: −38 a −40 % de mortalidad |
| Fibromialgia | Bidonde 2017, Cochrane (13 ensayos) | Mejora el dolor 11 % y la función 10 % |
| Rehabilitación cardiaca | Dibben 2023 (85 ensayos) | −26 % de mortalidad cardiovascular |
| Migraña | Lemmens 2019 (6 estudios) | −0.6 días de migraña al mes |
| Dolor de cuello crónico | Rasmussen-Barr 2023 (25 revisiones) | Casi cualquier ejercicio ayuda |

**Cambio de tema durante la revisión:** el estudio de ejercicio y colesterol (Wang 2017) resultó ser una revisión narrativa sin cifras, así que se reemplazó por el de ráfagas de actividad (Stamatakis 2022).

## 24 de diciembre de 2026: versión 2.141.0, 10 artículos nuevos de Pérdida de grasa

**Por qué Pérdida de grasa:** estaba empatada como la categoría con menos artículos (25). Ahora tiene 35 y la app suma **411 artículos**.

**Bloque 16 (`data/articulos_inv15.py`):** metaanálisis y ensayos clínicos de 2016 a 2022 comprobados en PubMed, con cifras del resumen oficial y sin repetir temas que ya existían.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Pesas sin dieta | Wewege 2022 (54 estudios) | −1.46 % de grasa corporal y menos grasa visceral |
| Semaglutida | Wilding 2021, STEP 1 (1,961 personas) | −14.9 % de peso frente a −2.4 % con placebo |
| Mantener lo bajado | Lundgren 2021 (195 personas) | Ejercicio más liraglutida: el doble de grasa perdida |
| Adultos mayores con obesidad | Villareal 2017 (160 personas) | Cardio y pesas juntos: más función y menos músculo perdido |
| Dieta mediterránea | Mancini 2016 (5 ensayos) | Igual que otras dietas y mejor que la baja en grasa |
| Probióticos | Koutnikova 2019 (6,826 personas) | −0.94 kg solo en personas con sobrepeso |
| Apps | Islam 2020 (12 estudios) | −1.07 kg |
| Cenar tarde | Vujović 2022 | Más hambre y menos gasto de energía |
| Psyllium | Darooghegi Mofrad 2020 (22 ensayos) | Sin efecto en el peso |
| Mindfulness | Carrière 2018 (19 estudios) | −3.1 kg y menos conductas impulsivas al comer |

**Cuidado:** los dos artículos de medicamentos (semaglutida y liraglutida) aclaran que requieren receta y seguimiento médico, y que el entrenamiento de fuerza y la proteína siguen siendo necesarios. No se simula ninguna indicación médica.

## 24 de diciembre de 2026: versión 2.140.0, auditoría completa con más cobertura

**Resultado:** 0 hallazgos en 306 enlaces y en todas las páginas de los tres roles (cliente, profesional y público), en computadora y en celular, en tema claro y oscuro.

**Se encontró y se corrigió un hueco en la auditoría:**
- La primera corrida del día tampoco tuvo hallazgos, pero no revisó `/entrenar` ni `/zen`, que sí se habían revisado en la 2.135.
- Las dos páginas funcionan bien; lo que pasa es que la auditoría descubre páginas siguiendo enlaces, y el enlace a «Entrenar» depende de si hay rutina ese día.
- Ahora `qa/auditoria_completa.js` siempre incluye esas páginas (`FIJAS_SESION`). Con eso la cobertura subió a **140 páginas por rol** y a 106 apartados del cliente y 123 del profesional (antes 72 y 78).

**Pendiente:** el sitio del DOF sigue sin responder, así que el enlace oficial de la NOM-043 continúa pendiente.

## 24 de diciembre de 2026: versión 2.139.0, 20 desayunos nuevos

**Por qué:** muchos de los 86 desayunos que había eran variantes de omelette y de avena. Este lote trae platillos distintos y la app llega a **490 recetas**.

**Lote 2.139.0** (`scripts/recetas/recetas_m.py` y `construir_m.py`): 356 a 583 kcal por desayuno, con macros de la base de alimentos y etiquetas calculadas con `restricciones.py`.
- **Con huevo:** revueltos con champiñones y epazote, tacos con calabacita y queso fresco, pochados sobre pan de centeno, pan pita con huevo cocido, huevos al albañil, enchiladas de huevo en salsa roja, motuleños ligeros (con plátano macho horneado en lugar de frito), frittata al horno, quesadillas con epazote, pan francés integral y muffins de avena con moras.
- **Sin huevo:** bagel con salmón ahumado, plátano macho al horno con yogur, yogur con durazno y avena tostada, pan de centeno con requesón y pera, tostada con cottage y durazno, y avena horneada con manzana.
- **Veganos:** avena con bebida de soya y durazno, licuado de zarzamora con tofu y tacos de tofu con calabacita.

**Revisión:** el constructor rechazó la etiqueta «alta proteína» de la avena horneada (23 g en 460 kcal, justo en el límite), así que se quitó. La prueba ahora comprueba que ningún desayuno con avena, pan o bagel se marque sin gluten.

**Pruebas:** recetas 74/0 (ahora revisa el lote 2.139.0), menú y dietas 12/0 y navegación 464/0.

## 23 de diciembre de 2026: versión 2.138.0, 10 artículos nuevos de Nutrición

**Por qué Nutrición:** era la categoría con menos artículos de investigación (22). Ahora tiene 32 y la app suma **401 artículos**.

**Bloque 15 (`data/articulos_inv14.py`):** cada artículo se basa en un metaanálisis o revisión de 2016 a 2023, comprobado en PubMed, con cifras del resumen oficial. Ninguno repite un tema que ya estaba cubierto.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Frijoles, lentejas y garbanzos | Viguiliouk 2017 | Evidencia moderada de menos enfermedad coronaria |
| Refrescos y bebidas azucaradas | Zhang 2021 (17 cohortes) | +8 % de mortalidad por cada lata diaria |
| Granos enteros | Aune 2016 (45 estudios) | 90 g al día: −19 % de enfermedad coronaria, −17 % de mortalidad |
| Yogur y diabetes tipo 2 | Gijsbers 2016 (22 cohortes) | 80 g al día: −14 % de riesgo |
| Alcohol | Zhao 2023 (107 estudios) | Beber poco no alarga la vida; beber más la acorta |
| Cacao y presión | Ried 2017, Cochrane (35 ensayos) | −1.8 mmHg; −4 mmHg en personas con hipertensión |
| Aceite de oliva | Martínez-González 2022 | 25 g al día: −16 % de enfermedad cardiovascular, −22 % de diabetes |
| Chile | Yamani 2021 (4 estudios) | −25 % de mortalidad (observacional; mucha variación) |
| Aguacate | Mahmassani 2018 (18 estudios) | Sube el HDL; no cambia el LDL ni el peso |
| Comer rápido | Yuan 2021 (29 estudios) | +54 % de síndrome metabólico |

**Cuidado con la interpretación:** los artículos basados en estudios observacionales lo dicen en el texto («asociación, no causa»).

**Pendiente:** el sitio del DOF sigue sin responder, así que el enlace de la NOM-043 continúa pendiente.

## 23 de diciembre de 2026: versión 2.137.0, 20 recetas de post-entreno y colación

**Por qué estos tipos:** eran los que tenían menos recetas (41 de post-entreno y 62 colaciones, frente a 161 comidas). Ahora la app tiene **470 recetas**.

**Lote 2.137.0** (`scripts/recetas/recetas_l.py` y `construir_l.py`):
- Los macros salen de la base de alimentos de FitBase (USDA), y las etiquetas de dieta y alergias de `restricciones.py`, las mismas reglas de la app.
- **10 de post-entreno** (310 a 526 kcal, 21 a 48 g de proteína): molletes integrales con huevo, avena proteica, tacos de pollo con frijol, bowl de salmón con edamame, hot cakes de avena y clara, camote relleno, sándwich de atún, tofu con arroz integral (vegano), lentejas con arroz y huevo, y quesadillas integrales de pollo.
- **10 colaciones** (120 a 239 kcal): champiñones rellenos de requesón, pera con cottage, kiwi con yogur y linaza, huevos de codorniz, rollitos de salmón ahumado, melón con cottage, sandía con panela, galletas integrales con hummus (vegana), pudín de chía con cacao y bastones con dip de yogur.
- 14 son vegetarianas y 2 veganas.

**Lo que detuvo el constructor (y se corrigió):**
- La «Tostada horneada» tiene valores distintos en las recetas y en la base. Se cambió por tortilla de maíz, porque el constructor no mezcla dos valores para el mismo alimento.
- Una colación se parecía mucho a otra que ya existía («Tostadas de requesón con nopales»). Se reemplazó por champiñones rellenos.

**Revisión de etiquetas:**
- El tofu lleva salsa de soya, que contiene trigo, así que **no** se marca sin gluten; el tip sugiere tamari.
- La sandía con panela no se marca «baja en calorías», para ser consistente con la pera con cottage, que tiene casi las mismas calorías.

**Pruebas:** recetas 69/0 (ahora revisa el lote 2.137.0), menú y dietas 12/0, alimentos 17/0, navegación 464/0 y paridad de restricciones correcta (1,451 alimentos).

## 23 de diciembre de 2026: versión 2.136.0, 10 artículos nuevos de suplementos

**Por qué Suplementos:** era la categoría con menos artículos de investigación (16, frente a 37 de Ganar músculo). Ahora tiene 26 y la app suma **391 artículos**.

**Bloque 14 (`data/articulos_inv13.py`):** cada artículo se basa en un metaanálisis o revisión de 2018 a 2024 comprobado en PubMed, con cifras tomadas del resumen oficial.

| Artículo | Estudio | Conclusión |
|---|---|---|
| Omega-3 en adultos mayores | Huang 2020 (10 ensayos) | +0.33 kg de músculo; +0.67 kg con más de 2 g al día |
| Hierro bajo sin anemia | Houston 2018 (18 ensayos) | Menos cansancio; la capacidad física no cambia |
| Magnesio para dormir | Mah y Pitre 2021 (3 ensayos) | 17 min menos para dormirse; evidencia débil |
| Citrulina | Trexler 2019 (12 estudios) | Efecto pequeño en fuerza y potencia |
| Probióticos y resfriados | Zhao 2022, Cochrane (23 ensayos) | 24 % menos personas con infección; certeza baja |
| Glutamina | Ramezani Ahmadi 2019 (25 ensayos) | Sin efecto en rendimiento, composición ni defensas |
| Zinc y resfriado | Hunter 2021 (28 ensayos) | Algo de prevención; más náusea e irritación |
| Cereza ácida | Hill 2021 (14 estudios) | Recuperación de fuerza moderada; poco en dolor |
| Curcumina | Oxley y Peart 2024 (16 estudios) | Ningún efecto significativo |
| BCAA | Salem 2024 (18 estudios) | Menos dolor muscular; no mide ganancia de músculo |

**La prueba de artículos** ahora también revisa el bloque 14 y exige 390 artículos o más.

**Pendiente:** el sitio del DOF sigue sin responder, así que el enlace de la NOM-043 continúa pendiente.

## 23 de diciembre de 2026: versión 2.135.0, revisión de artículos antiguos terminada (tanda 4) y auditoría completa

**Revisión terminada:** ya están revisados los **72** artículos de investigación de los bloques 1 a 3. En la tanda 4, 18 de 20 coincidían con sus estudios y se corrigieron 2, más un enlace de la tanda 3.

| Artículo | Qué había | Qué se hizo |
|---|---|---|
| Metas, semáforo de suplementos, fibra, ultraprocesados, huevo y colesterol, proteína vegetal o animal, café, desayuno, NEAT, pausas activas, sueño y rendimiento, alcohol, proteína antes de dormir, rodillo de espuma, ciclo menstrual, anticonceptivos, ejercicio posparto y pesas en la menopausia | Cifras iguales a las de sus estudios | Sin cambios |
| **Bicarbonato y beta-alanina** | El enlace de la postura de la ISSN llevaba a un artículo sobre creatina; faltaban el rango real (30 s a 12 min) y la fuente de la beta-alanina | Enlace correcto (PMC8427947); dosis mínima 0.2 g/kg y óptima 0.3 g/kg, de 60 a 180 min antes; se agregó la postura de la ISSN sobre beta-alanina (Trexler 2015: 4–6 g diarios por 2–4 semanas, más efecto de 1 a 4 min) |
| **Pausas de dieta** | «La caída del gasto en reposo fue menor» | Se aclara que fue **ajustada por composición corporal**, como dice el estudio |
| **Pesas en el embarazo** (tanda 3) | El enlace del ACOG llevaba a un comentario de 2021 | Enlace a la opinión original del comité (2020) |

**Balance de la revisión completa (tandas 1 a 4, versiones 2.132 a 2.135):** 72 artículos revisados y 15 corregidos. Los errores más comunes fueron enlaces a otro estudio, títulos que no eran los reales, cifras sin fuente y matices perdidos (calidad de la evidencia, ajustes estadísticos).

**Auditoría completa:** 0 hallazgos. Se revisaron 304 enlaces y 1,087 apartados (cliente, profesional y público; en computadora y en celular; en tema claro y oscuro).

**Pruebas:** artículos 26/0 y navegación 464/0.

**Lo que sigue:** el enlace oficial de la NOM-043 cuando responda el sitio del DOF y continuar con el contenido (artículos, recetas y alimentos nuevos).

## 23 de diciembre de 2026: versión 2.134.0, revisión de artículos antiguos (tanda 3)

**Resultado de la tanda 3:** 7 de 12 coincidían sin cambios y 5 se corrigieron. Van 52 artículos revisados de 72.

| Artículo | Qué había | Qué se hizo |
|---|---|---|
| Hidratación, carga de carbohidratos, peso diario, sobreentrenamiento, sueño en adolescentes, osteoporosis y pesas en el embarazo | Coinciden con sus fuentes (Sawka 2007, Kerksick 2017, Thomas 2016, Hall 2017, Meeusen 2013, Milewski 2014, Watson 2018, Giangregorio 2014, ACOG 804, Mottola 2018) | Sin cambios |
| **Registrar lo que comes** | Decía que la evidencia era «moderada»; Burke 2011 la califica de **débil** | Corregido, con los datos de la revisión (22 estudios) |
| **Pesas con presión alta** | Referencia genérica («Declaración científica de la AHA…») | Cita completa: Paluch 2024, Circulation |
| **¿Necesito permiso médico?** | El texto nombraba a Riebe 2015, pero la referencia era un blog | Referencia al artículo de Riebe 2015 (Med Sci Sports Exerc) |
| **Baños de hielo** | Mencionaba un metaanálisis de fuerza sin citarlo; el título de Piñero estaba inventado | Se agregó Grgic 2023 (menos fuerza con agua fría en los miembros entrenados) y el título real de Piñero 2024 |
| **Semanas de descarga** | Títulos de Bell y Ogasawara que no eran los reales | Títulos y revistas correctos |

**La prueba se reforzó:** la referencia genérica de la AHA no se detectó porque empezaba con «Declaración». La regla de `qa/prueba_articulos.js` ahora también marca «Declaración», «Consenso» y «Postura».

**Pruebas:** artículos 26/0 y navegación 464/0.

**Lo que sigue:** la tanda 4 (20 artículos) y la auditoría completa.

## 23 de diciembre de 2026: versión 2.133.0, revisión de artículos antiguos (tanda 2)

**Resultado de la tanda 2:** 9 de 12 coincidían y 3 se corrigieron. Ya van 40 artículos revisados de 72 (`qa/articulos_revisados.json`).

| Artículo | Qué había | Qué se hizo |
|---|---|---|
| Descanso entre series, pesas en adolescentes, diabetes tipo 2, fórmula de calorías, superávit, proteína en déficit, proteína vegetal, carbohidratos y ventana anabólica | Coinciden con sus fuentes (Singer 2024, OMS 2020, Lloyd 2014, Colberg 2016, O'Neill 2023, Iraki 2019, Helms 2014, Morton 2018, Jäger 2017, Thomas 2016 y Kerksick 2017) | Sin cambios |
| **Lesiones en el gimnasio** | La cita era Keogh y Winwood, pero el enlace llevaba a Aasa 2017; las tasas de halterofilia y powerlifting eran de Aasa | Se citan los dos con su enlace correcto y cada dato con su fuente |
| **Calentamiento** | Dos claves (cardio suave y series de aproximación) no las respaldaba Behm 2016, que trata de estiramientos | Se agregó Fradkin 2010 (32 estudios: el calentamiento mejoró el rendimiento en 79 % de los criterios) y las cifras de Behm (−1.1 % con menos de 60 s de estiramiento estático; −4.6 % con 60 s o más) |
| **Gasto adaptativo** | «Las fórmulas tienen ±10 % de error», sin fuente | Ahora «pueden fallar por más de 10 % en una persona», con O'Neill 2023 |

**Pruebas:** artículos 26/0 y navegación 464/0.

**Lo que sigue:** tandas 3 y 4 (32 artículos) y la auditoría completa en la 2.135.

## 22 de diciembre de 2026: versión 2.132.0, revisión sistemática de artículos antiguos (tanda 1)

**Qué se hizo:** empezó la revisión de los 56 artículos de investigación de los bloques 1 a 3 que faltaban, en tandas de 12 y en el orden del código.
- Nueva herramienta `scripts/articulos/revisar_articulos.py`: descarga de PubMed el registro de cada referencia (por PMID, PMC o DOI), lo pone junto al texto del artículo y avisa si el autor o el año no coinciden.
- Nuevo registro `qa/articulos_revisados.json`: 28 artículos revisados, los 16 de la 2.128 y la 2.131 más esta tanda.

**Resultado de la tanda 1:** 8 de 12 coincidían y 4 se corrigieron.

| Artículo | Qué había | Qué se hizo |
|---|---|---|
| Series fraccionadas, frecuencia, divisiones, sobrecarga progresiva, velocidad, fuerza máxima, cargas, zonas de FC | Coinciden con sus estudios | Sin cambios de contenido; título exacto de Pelland 2025 en sus citas |
| **Cardio y pesas juntos** | El DOI de Schumann 2022 llevaba a otro artículo | Enlace correcto (PMC8891239). El contenido sí coincidía: sin efecto en la fuerza máxima ni en el músculo, menos fuerza explosiva |
| **¿Hasta dónde sube el volumen?** | Atribuía a Ralston que la fuerza se estanca antes que el músculo | Ese hallazgo es de Pelland 2025 (67 estudios); se agregó su cita |
| **RIR y RPE** | «La precisión mejora en entrenados y cerca del fallo» no está en el estudio citado | Se reemplazó por lo que sí midió Zourdos: relación con la velocidad de la barra (r = −0.77 en novatos y −0.88 en experimentados) |
| **Test de Cooper** | Daba la fórmula de Cooper sin citar su estudio | Se agregó Cooper, JAMA 1968 |

**Pruebas:** artículos 26/0 y navegación 464/0.

**Lo que sigue:** tandas 2 a 4 (44 artículos) y la auditoría completa hacia la 2.135.

## 22 de diciembre de 2026: versión 2.131.0, revisión al azar de 10 artículos antiguos

**Qué se hizo:** se eligieron al azar (semilla fija 2131) 10 artículos de investigación de los bloques 1 a 3, sin contar los ya revisados en la 2.128. Se descargó de PubMed el registro de cada referencia y se comparó con lo que dice el artículo.

**Resultado:** 5 coincidían y 5 se corrigieron.

| Artículo | Qué había | Qué se hizo |
|---|---|---|
| Proteína alta para bajar de peso | Coincide (Leidy 2015) | Sin cambios |
| Bajar lento: 0.7 % por semana | Coincide (Garthe 2011) | Sin cambios |
| Soya y testosterona | Coincide (Reed 2021) | Sin cambios |
| Vitamina D | Coincide (Demay 2024) | Sin cambios |
| Plato del Bien Comer | Correcto, pero cita una postura de nutrición deportiva | Sin cambios; pendiente agregar el enlace oficial de la NOM-043 (el sitio del DOF no respondió desde aquí) |
| **HIIT o cardio continuo** | La cita era Weston KS (pacientes cardiometabólicos), pero el enlace llevaba a otro estudio (Weston M, HIIT de bajo volumen) | Enlace correcto y datos: 10 estudios, 273 pacientes, el VO2pico mejoró casi el doble con HIIT (+9.1 %) |
| **Recomposición** | Afirmaba recomposición «incluso en entrenados», pero sus referencias (Helms, Iraki) no lo decían | Se agregó el estudio que sí lo muestra (Antonio 2015: con 3.4 g/kg de proteína, −1.7 kg de grasa y +1.5 kg de masa libre de grasa en personas entrenadas) |
| **Grasas: el mínimo** | Afirmaba que las dietas bajas en grasa bajan la testosterona y un mínimo de 0.5 g/kg, sin referencia | Se agregaron Whittaker 2021 (6 estudios, 206 hombres) e Iraki 2019 (0.5–1.5 g/kg). La frase sobre la app ahora dice lo que hace el código: 25 % de grasa por omisión y nunca menos de 0.5 g/kg |
| **¿Cuánto tarda un hábito?** | El dato «59–66 días» no estaba en la cita (Gardner 2012, sin resumen) | Se agregó Singh 2024 (20 estudios: medianas de 59–66 días, de 4 a 335 días). Se quitó un tamaño de efecto que no se pudo verificar |
| **Suplementos contaminados** | Decía «14–50 %»; el estudio citado reporta cerca de 15 % | Ahora: 634 suplementos de 13 países, cerca de 15 % con esteroides no declarados |

**Lección:** dos revisiones al azar (2.128 y 2.131) encontraron errores en la mitad de los artículos antiguos revisados. Conviene revisar el resto de los bloques 1 a 3 (unos 56 artículos) por tandas.

**Pruebas:** artículos 26/0 y navegación 464/0. La revisión de referencias genéricas sigue en verde.

## 22 de diciembre de 2026: versión 2.130.0, auditoría completa sin hallazgos

**Por qué:** desde la auditoría de la 2.125.0 hubo 4 versiones. Entre los cambios:
- 30 artículos nuevos;
- 3 artículos corregidos;
- la página «Mitos vs evidencia» ampliada.

**Qué se revisó:** con `qa/auditoria_completa.js`, 117 páginas de cliente, 100 de profesional y 140 públicas, cada una en computadora y celular, en claro y oscuro.

**Resultado:**
- La autoprueba de los detectores salió correcta.
- 302 enlaces internos revisados, 0 con problema.
- 1,065 apartados revisados, todos con contenido.
- 0 hallazgos de diseño, modo oscuro o contraste.
- La única marca es la ya aceptada de la portada.
- **No hubo nada que corregir.** Esta versión solo registra el informe y pasa el diagnóstico y la prueba de actualización como cualquier otra.

**Lo que sigue:**
- contenido de Equipo y lugar (17) o recetas;
- revisar al azar artículos antiguos contra sus estudios;
- la próxima auditoría hacia la 2.135.

## 22 de diciembre de 2026: versión 2.129.0, 10 artículos de recuperación y sueño

**Qué se hizo:** nuevo bloque `data/articulos_inv12.py` con 10 artículos de **Recuperación y sueño** (de 18 a 28); la app tiene 381.

| Artículo | Estudio |
|---|---|
| Insomnio crónico: la terapia cognitivo-conductual es el primer tratamiento (19 min menos para dormirse) | Trauer, Ann Intern Med 2015 |
| Dormir más mejora el rendimiento (basquetbolistas: +9 % de aciertos) | Mah, Sleep 2011 (libre) |
| Leer en pantalla antes de dormir retrasa tu reloj interno | Chang, PNAS 2015 (libre) |
| Jugo de cereza ácida: ayuda un poco a recuperarte | Hill, IJSNEM 2021 |
| Ibuprofeno a diario: la mitad de crecimiento muscular (3.7 % frente a 7.5 %) | Lilja, Acta Physiol 2018 |
| Dormir de más el fin de semana no compensa la semana | Depner, Curr Biol 2019 (libre) |
| Alcohol para dormir: te duermes antes, pero duermes peor | Ebrahim, Alcohol Clin Exp Res 2013 |
| Meditación de atención plena: ayuda, aunque no supera a la terapia | Rusch, Ann N Y Acad Sci 2019 (libre) |
| Dormir a la misma hora importa tanto como dormir suficiente | Windred, Sleep 2024 (libre) |
| Entrenar por la noche no arruina tu sueño (salvo ejercicio vigoroso a 1 hora de dormir) | Stutz, Sports Med 2019 |

**Cómo se verificó:**
- Ninguno repite temas ni estudios existentes.
- Las cifras salen de los resúmenes oficiales.
- Se suavizaron tres consejos que daban detalles que los estudios no midieron: la siesta, el margen de 1 hora de horario y la ducha tibia.
- Un cruce automático de autor, año, título y DOI o PMC dio 0 diferencias.
- La prueba de todas las referencias sigue en verde.

**Pruebas:**
- `qa/prueba_articulos.js` revisa el bloque 13 y abre los 120 artículos de los bloques 4 a 13: 26/0.
- Navegación: 464/0.

**Lo que sigue:** la auditoría completa en la 2.130.

## 22 de diciembre de 2026: versión 2.128.0, referencias verificadas y tres artículos corregidos

**Qué se encontró:** al revisar el artículo del hierro apareció una referencia escrita como descripción genérica («Estudio sobre…»), sin autor ni título. Se buscaron todas las de la app: había **7 referencias así** en 6 artículos. Se descargaron de PubMed con su identificador y se comparó cada artículo con el resumen oficial del estudio.

**Resultado de la revisión:**

| Artículo | Qué había | Qué se hizo |
|---|---|---|
| Rango de movimiento | Dos citas genéricas; el contenido sí coincidía | Citas completas (Kassiano 2023, Pallarés 2021) y datos de cada estudio |
| Contar calorías sin obsesionarte | Cita genérica; decía «estudios» y era uno | Cita completa (Simpson 2017) y «un estudio transversal con 493 universitarios» |
| **Hierro en mujeres que entrenan** | Recomendaba tomar el hierro «lejos del ejercicio» | **Corregido:** el estudio (McCormick 2019) encontró mejor absorción en un desayuno tomado 30 minutos después de correr por la mañana; la hepcidina sube a las 3 horas |
| **Antioxidantes en dosis altas** | El enlace llevaba a un metaanálisis de **vitamina D**; decía que las vitaminas C y E atenúan las adaptaciones | **Corregido:** el metaanálisis correcto (Clifford 2020) no encontró menos mejoras de VO2máx, fuerza ni masa magra; un ensayo (Paulsen 2014) sí vio frenadas las señales de formación de mitocondrias. Título ajustado a «no ayudan y pueden frenar señales de adaptación», con la misma dirección web |
| **Creatina en adultos mayores** | El enlace llevaba a una revisión de **obesidad sarcopénica** | Cita correcta: el dato de 1.37 kg de masa magra es del metaanálisis de Chilibeck 2017 (22 estudios, 721 personas) |
| **HMB, ashwagandha y otros** | El enlace era un metaanálisis de hormonas; «3 ensayos con 161 participantes» no se pudo verificar | Citas correctas: HMB (Jakubowski 2020: sin más masa magra ni fuerza), ácido D-aspártico (Roshanzamir 2017: inconsistente en humanos) y ashwagandha (Bonilla 2021: 12 estudios favorables, preliminares) |

**Cómo se verificó:**
- Las 10 citas nuevas coinciden con PubMed en autor, año, título y DOI o PMC.
- Cuando PubMed solo confirmó al primer autor, la cita se dejó como «et al.».

**Para que no vuelva a pasar:** `qa/prueba_articulos.js` revisa ahora **todas** las referencias de la app (371 artículos): ninguna puede ser una descripción genérica ni carecer de DOI o enlace. Resultado: 25/0. Navegación: 464/0.

**Lo que sigue:** Equipo y lugar (17) o recetas, y la auditoría completa hacia la 2.130.

## 22 de diciembre de 2026: versión 2.127.0, 10 artículos de mujeres y etapas de vida

**Qué se hizo:** nuevo bloque `data/articulos_inv11.py` con 10 artículos de **Mujeres y etapas de vida**, que era la categoría con menos contenido después de Mitos. Pasa de 16 a 26 artículos, y la app tiene 371.

| Artículo | Estudio |
|---|---|
| Diástasis de rectos: el ejercicio en el embarazo puede ayudar (35 % menos casos; evidencia baja) | Benjamin, Physiotherapy 2014 |
| Ejercicio y lactancia: no afecta la leche ni el crecimiento del bebé | Dewey, N Engl J Med 1994 |
| Después del cáncer de mama: moverse se asocia con 48 % menos mortalidad | Lahart, Acta Oncol 2015 |
| Entrenar según la fase del ciclo: prometedor, aún sin confirmar | Kissow, Sports Med 2022 |
| Ligamento cruzado anterior: 67 % menos lesiones sin contacto en mujeres | Webster, J Orthop Res 2018 |
| Dolor lumbopélvico en el embarazo: el ejercicio lo hace más leve | Davenport, Br J Sports Med 2019 |
| Suelo pélvico: 56 % de curación frente a 6 % en la incontinencia de esfuerzo | Dumoulin, Cochrane 2018 (libre) |
| Sostén deportivo: elevar y comprimir quita molestias al correr | McGhee, Med Sci Sports Exerc 2010 |
| Posmenopausia: 300 minutos de ejercicio bajan más la grasa que 150 | Friedenreich, JAMA Oncol 2015 |
| Creatina en mujeres en todas las etapas | Smith-Ryan, Nutrients 2021 (libre) |

**Cómo se verificó:**
- Se descartaron los temas que ya tenían artículo: osteoporosis (LIFTMOR) y REDs.
- Las referencias se buscaron con `scripts/articulos/buscar_pubmed.py`. En tres casos se leyó el resumen completo para no citar cifras a medias: Dumoulin, Lahart y Friedenreich.
- Se quitó una frase sin respaldo en el resumen (la preferencia por el sostén).
- Dos citas se dejaron como «et al.», porque PubMed solo confirmó al primer autor.
- Un cruce automático de autor, año, título y DOI o PMC dio 0 diferencias.

**Pruebas:**
- `qa/prueba_articulos.js` revisa el bloque 12 y abre los 110 artículos de los bloques 4 a 12: 24/0.
- Navegación: 464/0.

**Pendiente encontrado:** el artículo anterior «Hierro en mujeres que entrenan» tiene una segunda referencia escrita como descripción genérica, sin autor ni DOI. Hay que verificarla y completarla.

**Lo que sigue:** completar esa referencia, Equipo y lugar (17) o recetas, y la auditoría completa hacia la 2.130.

## 22 de diciembre de 2026: versión 2.126.0, 10 mitos nuevos explicados (18 en total)

**Qué se hizo:** Mitos era la categoría con menos contenido, con 8 artículos. Se agregaron 10 en `data/articulos_inv10.py`, con el mismo formato de título «Mito: «…»». Se muestran como guías, igual que los anteriores.

| Mito | Qué dice la evidencia | Estudio |
|---|---|---|
| Comer de noche engorda | Pesa el total del día; una colación pequeña (unas 150 kcal) no parece dañina | Kinsey, Nutrients 2015 (libre) |
| Hacer 6 comidas pequeñas acelera el metabolismo | El beneficio aparente dependía de un solo estudio | Schoenfeld, Nutr Rev 2015 |
| Las dietas detox limpian el cuerpo | No hay ensayos aleatorizados en humanos de las dietas comerciales | Klein, J Hum Nutr Diet 2015 |
| Mucha proteína daña los riñones | En sanos, el cambio en la función renal fue igual (28 ensayos) | Devries, J Nutr 2018 (libre) |
| Correr destroza las rodillas | Artrosis: 3.5 % en corredores recreativos, 10.2 % en sedentarios | Alentorn-Geli, JOSPT 2017 |
| La sentadilla profunda daña las rodillas | La mayor presión en la rótula está cerca de 90°, no al bajar más | Hartmann, Sports Med 2013 |
| Los quemadores de grasa derriten la grasa | Solo la cafeína y el té verde tienen datos a favor | Jeukendrup, Obes Rev 2011 |
| Hay que tomar 8 vasos de agua al día, sí o sí | No hay estudios que respalden la regla en adultos sanos sedentarios | Valtin, Am J Physiol 2002 |
| Las pesas te quitan flexibilidad | Las pesas en rango completo dieron la misma flexibilidad que estirar | Morton, J Strength Cond Res 2011 |
| El metabolismo se desploma después de los 30 | El gasto ajustado por masa magra es estable de los 20 a los 60 años | Pontzer, Science 2021 (libre) |

**Cómo se verificó:**
- Se descartaron los temas que ya tenían artículo: huevo y colesterol, y sudor e hidratación.
- Las referencias se buscaron con `scripts/articulos/buscar_pubmed.py` y lo que se afirma sale de los resúmenes oficiales.
- Un cruce automático de autor, año, título y DOI o PMC dio 0 diferencias.
- Se suavizó un consejo que daba por seguras 1.6–2.2 g/kg de proteína: los ensayos probaron dietas desde 1.5 g/kg en personas sanas.

**Página «Mitos vs evidencia» (`/mitos`):** solo mostraba su lista fija de 8, así que los nuevos no aparecían.
- Ahora cada mito fijo tiene «Leer más» hacia su artículo.
- Una sección «Más mitos explicados» muestra los demás mitos de la categoría con su resumen.
- No se quitó nada.

**Pruebas:**
- `qa/prueba_articulos.js` revisa el bloque 11 (título, tipo guía y referencias), abre los 100 artículos de los bloques 4 a 11 y revisa la página de mitos: 23/0.
- Navegación: 464/0.

**Lo que sigue:** Equipo y lugar (17), recetas o la siguiente auditoría hacia la 2.130.

## 22 de diciembre de 2026: versión 2.125.0, auditoría completa rehecha y sin hallazgos

**Por qué:** los scripts de la auditoría visual y de apartados vivían fuera del proyecto y se perdieron con el cambio de contenedor. Se rehicieron como parte de FitBase, para que no vuelva a pasar: `qa/auditoria_completa.js` y `qa/auditoria_aceptadas.json`.

**Qué revisa:** las páginas del menú de cada rol y las que se enlazan desde ellas, en computadora (1440×900) y celular (390×844), en claro y oscuro.
- **Páginas:** 117 de cliente, 100 de profesional y 140 públicas.
- **Diseño:** estado HTTP, errores de JavaScript, desborde horizontal, texto cortado, botones o enlaces sin nombre accesible.
- **Modo oscuro:** bloques blancos grandes.
- **Contraste:** texto con contraste menor a 3:1 contra su fondo real, en los dos temas.
- **Enlaces:** cada enlace interno encontrado, pedido con la sesión del rol que lo muestra.
- **Apartados:** pestañas, desplegables y botones que prometen mostrar algo sí lo muestran, también cuando solo cambia la imagen.
- **Autoprueba:** antes de cada corrida, los detectores revisan una página con fallas sembradas. Si no las encuentran, la auditoría se detiene, así un «0 hallazgos» no puede venir de un detector roto.

**Cómo se afinó (primera corrida, 288 marcas, ninguna real):**
- **Contraste (481 marcas):** los botones usan colores mezclados (`color-mix`) que el navegador entrega como `color(srgb …)`, y el script no sabía leer ese formato. Calculaba blanco sobre blanco donde en realidad hay un botón azul con texto blanco.
- **«Ilustración» en las fichas de ejercicio (236 marcas):** al cambiar de vista solo cambian las imágenes, no el texto. Ahora también se comparan las imágenes visibles. La prueba de ilustraciones ya confirmaba que el botón funciona.
- **Puntos del carrusel de artículos y pestaña «Información» de Cuerpo:** son opciones que ya estaban activas. Tocarlas no tiene por qué cambiar nada, y ahora se omiten.
- **Marca aceptada por diseño:** las pantallas de los teléfonos de muestra en la portada se ven claras también en oscuro, como en la auditoría anterior.

**Resultado de la segunda corrida:**
- 302 enlaces revisados, 0 con problema.
- 1,065 apartados revisados, todos con contenido.
- 0 hallazgos de diseño, modo oscuro o contraste.
- 1 marca aceptada (portada). **No hubo nada que corregir en la app.**

**Lo que sigue:** contenido (recetas del lote 2.126.0 o artículos de las categorías con menos contenido: Mitos y Equipo y lugar). La próxima auditoría completa será hacia la 2.130 (`node qa/auditoria_completa.js <base.db>`).

## 22 de diciembre de 2026: versión 2.124.0, 10 artículos de ganar músculo (350 de investigación)

**Qué se hizo:** nuevo bloque `data/articulos_inv9.py` con 10 artículos de **Ganar músculo** (de 27 a 37). Con la guía de técnica del crunch, la app tiene 351 artículos.

| Artículo | Estudio |
|---|---|
| Superseries y otras técnicas avanzadas: ahorran tiempo, no hacen magia | Krzysztofik, IJERPH 2019 (libre) |
| Lagartijas con banda: la misma fuerza que el press de banca | Calatayud, J Strength Cond Res 2015 |
| Isometría: también construye músculo, sobre todo en posiciones largas | Oranchuk, Scand J Med Sci Sports 2019 |
| Máquinas o peso libre: para crecer, empate | Haugen, BMC Sports Sci Med Rehabil 2023 (libre) |
| ¿Importa el orden de los ejercicios? | Nunes, Eur J Sport Sci 2021 |
| Poco tiempo para entrenar: el mínimo que sí funciona | Iversen, Sports Med 2021 (libre) |
| Las agujetas no miden cuánto creces | Damas, J Physiol 2016 (libre) |
| ¿Hacen falta los curls si ya haces press y remos? | de França, Appl Physiol Nutr Metab 2015 |
| Entrenar con supervisión: subes más peso y más fuerza | Mazzetti, Med Sci Sports Exerc 2000 |
| El «pico hormonal» después de entrenar no decide cuánto creces | West, J Appl Physiol 2010 (libre) |

Varios temas tocan criterios del dueño: superseries solo cuando se recomiendan, isometría y tensión muscular.

**Cómo se verificó:**
- Antes de elegir se descartaron los temas que ya tenían artículo: mujeres, proteína antes de dormir, alcohol, superávit, adultos mayores, sueño, calentamiento y semanas de descarga.
- Las referencias se buscaron con `scripts/articulos/buscar_pubmed.py`. En dos casos la primera búsqueda trajo otro estudio:
  - para las agujetas se buscó el estudio original de Damas (2016) en lugar de su revisión de 2018;
  - para el aislamiento, el estudio correcto resultó ser de de França (con Gentil como coautor).
- Las cifras salen de los resúmenes oficiales.
- Un cruce automático de autor, año, título y DOI o PMC dio 0 diferencias.

**Pruebas:**
- `qa/prueba_articulos.js` revisa el bloque 10 y abre los 90 artículos de los bloques 4 a 10: 20/0.
- Navegación: 464/0.

**Lo que sigue:** rehacer los scripts de auditoría visual y de apartados, y la auditoría completa en la 2.125.

## 22 de diciembre de 2026: versión 2.123.0, valores nutricionales unificados con USDA

**Qué faltaba:** algunos ingredientes valían distinto en las recetas y en la base de alimentos. El pendiente venía de la revisión del 12 de diciembre y volvió a salir al construir el lote 2.121.0. Se verificó cada caso contra USDA FoodData Central (descarga completa de SR Legacy y el registro Foundation del poblano).

| Alimento | Recetas | Base | Valor correcto (USDA, por 100 g) | Qué cambia |
|---|---|---|---|---|
| Chile poblano | 40 kcal (era el chile verde picante) | 25 kcal (estimado) | **28 kcal**, 1.4 g de proteína, 5.1 g de carbohidratos, 0.2 g de grasa, 2.1 g de fibra. Foundation, FDC 2747662, registro propio del poblano | Recetas y base; las 2 recetas con poblano bajan unas pocas kcal |
| Arroz integral cocido | 123 kcal | 112 kcal (mezcla de grano mediano) | **123 kcal**, grano largo cocido, FDC 169704 | Solo la base; equivalente SMAE de 65 a 59 g |
| Chayote cocido | 24 kcal | 22 kcal (cocido *con sal*) | **24 kcal**, cocido sin sal, FDC 170403 | Solo la base; equivalente de 90 a 78 g |
| Elote desgranado | 86 kcal | 96 kcal | **86 kcal**, crudo, FDC 169998 | Solo la base. Las recetas lo pesan crudo y lo cuecen; para elote ya cocido existe «Elote amarillo cocido» |

**Lo que se mantiene a propósito:** jamón de pavo, queso panela y tostada horneada cambian según la marca. Se dejan como están, como se decidió el 12 de diciembre, y los tips piden revisar la etiqueta. USDA solo tiene tostadas fritas (474 kcal) y Open Food Facts ya no permite buscar sin cuenta, así que no hay un valor verificable único para la horneada.

**Pruebas:**
- `qa/prueba_recetas.js` revisa que solo esos 3 productos de marca difieran de la base y que el poblano use el valor de USDA: 64/0.
- Alimentos: 17/0.
- Comer: 14/0. Menú y dietas: 12/0. Hoy: 48/0. Diario: 8/0. Rechazos: 12/0. Navegación: 464/0.
- Primero falló una revisión de alimentos: reconoce los alimentos nuevos porque su fuente dice «dominio público», y esa frase se había agregado a 4 alimentos viejos. Se quitó de esas fuentes.

**Lo que sigue:** artículos de Ganar músculo y rehacer los scripts de auditoría antes de la 2.125.

## 21 de diciembre de 2026: versión 2.122.0, crunch abdominal en el suelo (151 ejercicios)

**Decisión del dueño:** se aprueba agregar el crunch abdominal en el suelo al catálogo (pregunta pendiente desde hace varias versiones).

**Qué se agregó:**
- **Catálogo:** «Crunch abdominal en el suelo», de core, peso corporal, aislamiento (151 ejercicios). Indicación: «Boca arriba con rodillas flexionadas: enrolla la columna hasta despegar los omóplatos, sin jalar la cabeza con las manos; baja lento».
  - Aparece como sustituto sin equipo del crunch en polea.
  - Tiene guía de técnica propia, que se genera sola.
- **Selección por salud:** se marca como flexión de columna, boca arriba y en el suelo, igual que el dead bug y el cien. Las reglas lo evitan cuando corresponde, por ejemplo en el embarazo, con molestias de espalda o cuando cuesta bajar al suelo.
- **Animación 3D propia** (`crunch_suelo` en `static/js/visor3d.js`):
  - la pelvis y los pies no se mueven: solo se enrolla la columna, unos 35°, hasta despegar los omóplatos;
  - manos junto a la cabeza con los codos abiertos;
  - sube en 1 s, pausa arriba y baja en 1.5 s.
  - En la primera versión los brazos atravesaban el suelo; se corrigió y se revisó visualmente en hombre y mujer.
- **Ilustraciones:**
  - de figura (hombre y mujer, inicio y final);
  - anatómica (inicio, final y miniatura);
  - videos en bucle (claro y oscuro, 3.5 s).

**Modelo anatómico reconstruido:**
- La imagen anatómica y el video necesitan el modelo human-muscle-rig, que se perdió con el cambio de contenedor. El dueño autorizó reconstruirlo.
- Se usó la versión del 9 de diciembre del repositorio. El servidor oficial de BodyParts3D cambió su archivo el 27 de noviembre, así que se actualizó la huella SHA-256 en la copia local, como indican las notas de FitBase.
- **Comprobación:** al regenerar el crunch en polea, sale idéntico píxel por píxel al original. El modelo es el mismo y la imagen nueva combina con las otras 150.
- Los pasos quedaron documentados en `scripts/anatomia/LEEME.md`. El modelo no se incluye en FitBase: solo las imágenes, con su crédito CC BY.

**Pruebas:**
- `qa/prueba_ilustraciones.js` abre la ficha del crunch y comprueba la técnica, la vista anatómica y el video: 56/0.
- Sin cambios en las demás: navegación 464/0, entrenar 21/0, reglas 23/0, IA 19/0, hoy 48/0, gestión 31/0, progreso 21/0.

**Lo que sigue:**
- unificar los valores del chile poblano y la tostada horneada, con fuente verificada;
- artículos de Ganar músculo;
- rehacer los scripts de auditoría antes de la 2.125.

## 21 de diciembre de 2026: versión 2.121.0, 20 comidas y cenas nuevas (450 recetas) y el mole avisa gluten

### Entorno reconstruido (contenedor nuevo)
**Qué pasó:** la sesión pasó a un contenedor nuevo y se perdieron los archivos que no estaban en GitHub:
- la carpeta de trabajo;
- la base de pruebas;
- la herramienta de PubMed;
- dos scripts de la auditoría completa.

Con la aprobación del dueño, se reconstruyó todo desde el zip publicado de la 2.120.0.

**Cómo se verificó:**
- El `nucleo.json` regenerado es idéntico byte por byte al publicado.
- Las 16 pruebas dieron exactamente los mismos resultados que antes, sin fallas.
- Navegación necesitó que la cuenta coach volviera a ser administradora, como en la base anterior.

**Para que no vuelva a pasar**, dos herramientas quedan dentro del proyecto:
- `qa/crear_base_pruebas.py`: crea la base de pruebas con los usuarios demo y la cuenta coach como administradora.
- `scripts/articulos/buscar_pubmed.py`: busca referencias en PubMed (antes era un script suelto).

Los dos scripts de la auditoría visual y de apartados se reharán antes de la próxima auditoría completa (hacia la 2.125). El revisor de diseño sí está en el proyecto (`qa/revisor_web.js`).

### 20 recetas nuevas (lote 2.121.0, total 450)
Son comidas y cenas mexicanas de casa, que es lo que más usa el menú. Hay 4 vegetarianas (una vegana) y todas evitan repetir platillos existentes.
- **11 comidas:**
  - pimientos rellenos de pollo y elote;
  - pechuga con mole y arroz;
  - bistec en salsa verde con nopales y frijoles;
  - albóndigas de res en chipotle;
  - salpicón de res;
  - enchiladas verdes al horno;
  - arroz con pollo en una olla;
  - camarones a la diabla;
  - lomo al chipotle con papa y ejotes;
  - pescado empanizado con avena al horno;
  - tortitas de coliflor en caldillo.
- **9 cenas:**
  - chayotes rellenos de pollo;
  - crema de brócoli con pollo;
  - tortitas de atún con ensalada de nopal;
  - molletes con pico de gallo;
  - huevos ahogados en salsa verde;
  - coliflor con camarón;
  - berenjena rellena;
  - tacos de hongos y nopales (vegana);
  - salmón con pico de mango.

**Cómo se construyeron:** con `scripts/recetas/construir_k.py` y los valores de la base de alimentos.
- Comidas: de 408 a 583 kcal. Cenas: de 254 a 380 kcal.
- El constructor se detuvo dos veces por valores en conflicto, y se cambió el ingrediente en lugar de mezclar valores:
  - «Chile poblano» vale 40 kcal por 100 g en recetas anteriores y 25 en la base;
  - «Tostada horneada» tiene 13 g de grasa en recetas y 4 g en la base.
- **Pendiente:** decidir cuál valor es el correcto en esos dos alimentos y unificarlos.

### El mole avisa gluten
**Qué se encontró:** al construir la receta con mole, el mole poblano salía «sin gluten». El mole poblano y el negro llevan pan o galletas de trigo, y los comerciales suelen llevar harina de trigo. Además, «enmoladas» no se reconocía.

**Qué se hizo:** «mole poblano», «mole negro» y «enmolada» se agregan a gluten, y «enmolada» también a cacahuate, frutos secos y ajonjolí.
- La receta con mole ya no se marca sin gluten.
- El Diario avisa al registrar mole a quien evita el gluten.
- La paridad Go–Python sigue correcta (1451 alimentos).

### Pruebas
| Prueba | Resultado |
|---|---|
| Recetas, con la sección nueva del lote y del mole | 62/0 |
| Navegación | 464/0 |
| Gimnasio | 72/0 |
| Ilustraciones | 55/0 |
| Hoy | 48/0 |
| Gestión | 31/0 |
| Reglas | 23/0 |
| Entrenar | 21/0 |
| Progreso | 21/0 |
| IA | 19/0 |
| Artículos | 19/0 |
| Alimentos | 17/0 |
| Comer | 14/0 |
| Menú y dietas | 12/0 |
| Rechazos | 12/0 |
| Diario | 8/0 |

**Lo que sigue:**
- artículos de Ganar músculo;
- unificar los valores del chile poblano y la tostada horneada;
- rehacer los scripts de auditoría antes de la 2.125.

## 21 de diciembre de 2026: versión 2.120.0, auditoría completa sin hallazgos

**Por qué:** desde la auditoría del 20 de diciembre (2.115.0) hubo 4 versiones con cambios en el Diario, Favoritos, el menú, las restricciones y los artículos.

**Qué se revisó (etiqueta r2120):**
| Revisión | Alcance | Resultado |
|---|---|---|
| Revisor de diseño | Cliente en computadora y celular, claro y oscuro (60 páginas cada una); profesional en computadora oscuro y celular claro (88 páginas cada una) | 0 hallazgos, 0 errores de JavaScript |
| Auditoría visual | Cliente, profesional y páginas públicas | Enlaces: 1016, 1386 y 778 revisados, 0 con problema; 0 errores de JavaScript |
| Apartados | Cliente en computadora (162 controles) y celular (222); profesional en computadora (299) | 0 hallazgos; los menús de 14 y 17 enlaces abren bien |

**Marcas aceptadas:** se compararon página por página con la auditoría del 20 de diciembre y son idénticas.
- `/alimentos`: los 20 iconos se ven igual en claro y oscuro, a propósito.
- `/dieta`: 4 tablas blancas en oscuro, que imitan papel para imprimir.
- `/coach/invitar` y `/marca`: vistas previas con los colores del entrenador.
- `/admin`: 1 marca.
- La portada (`/`).

**Resultado:** no hubo nada que corregir. Esta versión solo registra el informe y pasa el diagnóstico y la prueba de actualización como cualquier otra.

**Lo que sigue:** más recetas de comida (lote 2.121.0) o artículos de Ganar músculo. La próxima auditoría completa será hacia la 2.125.

## 21 de diciembre de 2026: versión 2.119.0, 10 artículos de pérdida de grasa (340 en total)

**Qué se hizo:** nuevo bloque `data/articulos_inv8.py` con 10 artículos de **Pérdida de grasa**, la categoría con menos contenido. Pasa de 15 a 25 artículos.

| Artículo | Estudio |
|---|---|
| Pesas mientras bajas de peso: conservas casi todo tu músculo | Sardeli, Nutrients 2018 (libre) |
| Dormir poco te hace comer 385 kcal más al día | Al Khatib, Eur J Clin Nutr 2017 |
| La fibra fue lo que mejor predijo quién bajaba de peso | Miketinas, J Nutr 2019 (libre) |
| Pesarte seguido ayuda y no empeora tu ánimo | Zheng, Obesity 2015 |
| Mantener lo que bajaste sí es posible | Thomas, Am J Prev Med 2014 |
| Medio litro de agua antes de comer: 2 kg más en 12 semanas | Dennis, Obesity 2010 (libre) |
| Cardio en ayunas: no quema más grasa al final | Schoenfeld, JISSN 2014 (libre) |
| Comer más volumen con menos calorías | Ello-Martin, Am J Clin Nutr 2007 (libre) |
| Grasa visceral: el cardio es el que más la reduce | Ismail, Obes Rev 2012 |
| Hígado graso: el ejercicio ayuda aunque la báscula no se mueva | Keating, J Hepatol 2012 |

**Cómo se verificó:**
- Antes de escribir se buscó que ningún artículo citara ya esos estudios o tratara el mismo tema. Se descartaron ultraprocesados y grasa localizada porque ya existen.
- Cada referencia se buscó en PubMed por autor y título. Las cifras salen del resumen oficial.
- Un cruce automático comprobó autor, año, título y DOI o PMC de las 10 citas: 0 diferencias.
- Se suavizó una frase que extendía a adultos jóvenes un resultado medido en adultos mayores.

**Pruebas:**
- `qa/prueba_articulos.js` revisa el bloque 9 y abre los 80 artículos de los bloques 4 a 9: 19 correctas, 0 fallas.
- Navegación: 464 correctas, 0 fallas.

**Lo que sigue:** auditoría completa en la 2.120 y después más recetas (lote 2.121.0).

## 21 de diciembre de 2026: versión 2.118.0, lo que no comes ya no aparece en tu lista del súper

**Qué se revisó:** si Favoritos y la lista del súper muestran los avisos de alergia y dieta.
- Favoritos ya avisaba bien (recetas y alimentos).
- La lista del súper sale de recetas que ya respetan el perfil, más los complementos revisados en la 2.116.0.

**Qué se encontró (dos huecos):**
1. Los alimentos que la persona anota en el sondeo de hábitos que **no come** («rechazados») se quitaban de las recetas, pero no de los complementos de proteína ni de los acompañamientos. Por eso podían aparecer en el plan del día, en el menú semanal y en su lista de compras. Tampoco había aviso en el Diario ni en Favoritos. Ejemplo real de la prueba: con «claras» como rechazado, el menú seguía proponiendo «Claras de huevo» para completar la proteína.
2. Lo que la persona escribe se buscaba tal cual: «claras» no encontraba «Clara de huevo», «camarones» no encontraba «Camarón» y «nueces» no encontraba «Nuez». Esto importa más en «otros alimentos que no puedes comer», que se tratan como alergia.

**Qué se hizo:**
- La revisión de alimentos (Python `revisar_alimento` y Go `revisarAlimento`) agrega un tercer tipo de aviso, «gusto»: «Lleva claras: indicaste que no lo comes.».
  - Con eso, el menú y el plan del día descartan esos complementos y acompañamientos, y la lista del súper ya no los incluye.
  - El Diario y Favoritos avisan, con color de precaución, no de alergia.
- Nueva función `variantes()` en Python y Go: lo escrito también se busca en singular («claras» → «clara», «nueces» → «nuez», «camarones» → «camaron»). Se usa en alergias por nombre («otros alimentos») y rechazados, tanto en recetas como en alimentos. Los alérgenos y grupos de la base no cambian.

**Pruebas:**
- Nueva `qa/prueba_rechazos.js` (12 revisiones). Arma el plan del día y el menú semanal sin rechazos, elige alimentos que de verdad aparecen (claras, pimiento, frijol), los marca como rechazados y comprueba que salen de la lista de compras y de los complementos. También revisa los avisos del Diario y de Favoritos, los plurales y la vuelta a la normalidad.
- Nueva prueba de Go `TestVariantes`, con la misma tabla que Python. La paridad de restricciones sigue correcta (1451 alimentos).
- Sin cambios en las demás: Diario 8/0, menú y dietas 12/0, recetas 55/0, comer 14/0, alimentos 17/0, hoy 48/0, reglas 23/0, IA 19/0, navegación 464/0.

**Lo que sigue:** contenido (recetas del lote 2.118.0 o artículos de Pérdida de grasa y Ganar músculo) y la auditoría completa hacia la 2.120.

## 21 de diciembre de 2026: versión 2.117.0, el Diario avisa alergias y dieta

**Qué se encontró:** en el registro de comidas (Diario), la búsqueda y el botón «Agregar» no avisaban nada. Una persona con alergia al cacahuate podía registrar «Crema de cacahuate» sin ninguna señal, aunque el menú y las recetas ya respetaban su perfil.

**Qué se hizo:**
- Al elegir un alimento en el buscador aparece un recuadro «⚠ Contiene cacahuate: indicaste alergia o intolerancia» (o el aviso de dieta, por ejemplo pollo con dieta vegetariana).
- Al guardar, el alimento se registra igual (la persona decide), pero el mensaje dice «Registrado, pero ojo con …» y explica por qué.
- En la tabla del día, cada fila que choca con el perfil muestra el aviso debajo del nombre; también las recetas registradas.
- Se usan las mismas reglas que el menú (`revisarAlimento`): alergias, «otros alimentos que evitas» y tipo de dieta. Si el perfil no tiene restricciones, no aparece ningún aviso.

**Pruebas:**
- Nueva `qa/prueba_diario_avisos.js`: perfil vegetariano con alergia al cacahuate y «pepino» como otro alimento; revisa buscador, guardado, fila del día y que con perfil omnívoro sin alergias no aparezca nada. Resultado: 8 correctas, 0 fallas.
- Sin cambios en las demás: navegación 464/0, hoy 48/0, comer 14/0, alimentos 17/0, progreso 21/0; `go vet` sin observaciones.

**Lo que sigue:** contenido (recetas del lote 2.117.0 o artículos de Pérdida de grasa y Ganar músculo) y la siguiente auditoría completa hacia la 2.120. El crunch abdominal en el suelo sigue esperando la aprobación del dueño.

## 20 de diciembre de 2026: versión 2.116.0, el menú y el plan del día respetan todo el perfil
**Por qué:** con tres lotes nuevos de recetas (2.107, 2.110 y 2.114) y las reglas de alergias y dietas revisadas, había que comprobar que el menú semanal y el plan del día no propusieran nada que choque con el perfil.

**Lo que se encontró y se corrigió:**
- Las recetas, los acompañamientos («+ tortilla», «+ plátano») y el complemento de proteína ya respetaban la dieta y las alergias.
- Pero el **complemento de proteína** («Para completar, agrega…») usaba una lista fija con un solo alérgeno por alimento y no revisaba los «otros alimentos que no puedes comer».
  - Ejemplo: alguien con alergia al huevo que anotó que no come pollo recibía la sugerencia de «Pechuga de pollo».
  - Ahora el complemento pasa también por la misma revisión completa que el resto (`revisarAlimento` en Go y `revisar_alimento` en Python).
  - En ese mismo perfil ya sugiere yogur griego.

**Prueba nueva** `qa/prueba_menu_dietas.js`:
- Con 5 perfiles, abre el plan del día (3 variantes) y el menú semanal (2 variantes).
  - vegano;
  - sin gluten;
  - con alergia a pescado y mariscos;
  - vegetariano sin lácteos ni huevo;
  - sin huevo y sin pollo ni atún.
- Revisa cada receta y cada extra contra la dieta, las alergias y los alimentos a evitar.
- Resultado: entre 30 y 63 recetas por perfil, ningún choque.
- Los menús usan 11 recetas de los lotes nuevos.

**Pruebas:**
- Menú y dietas: 12 correctas, 0 fallas.
- Comer: 14. Hoy: 48. Recetas: 55. Navegación: 464. Todas sin fallas.

## 20 de diciembre de 2026: versión 2.115.0, auditoría completa y 10 artículos de salud y suplementos
**Auditoría completa** (domingo, día de descanso; desde la 2.110 iban 4 versiones):
- Revisor de diseño: 0 hallazgos en las 6 combinaciones y 0 errores de JavaScript.
- Apartados: 162, 222 y 299 controles, sin hallazgos.
- Enlaces: 999, 1349 y 758 revisados, sin problemas.
- Solo aparecen las marcas ya aceptadas. **No hubo nada que corregir.**

**10 artículos nuevos** (330 en total):
- **Salud y movimiento (33 → 39):**
  - presión alta: el ejercicio isométrico la bajó más que los demás tipos (−8.2/−4.0 mmHg; 270 ensayos);
  - ejercicio para la ansiedad y el estrés (97 revisiones), con la Línea de la Vida;
  - memoria después de los 50 (sesiones de 45–60 minutos);
  - prevenir caídas después de los 60: 23 % menos caídas, con evidencia de alta certeza (Cochrane);
  - condición física: cada MET extra se asoció con 13 % menos mortalidad;
  - artrosis de rodilla: 12 puntos menos de dolor de 100.
- **Suplementos (25 → 29):**
  - melatonina: efecto pequeño, de unos 7–8 minutos;
  - vitamina C: no previene resfriados en la población general, pero en ejercicio extremo los redujo a la mitad;
  - creatina y memoria: posible ayuda, sobre todo en vegetarianos;
  - vitamina D sola no previene fracturas; con calcio, un poco.

**Cómo se verificó:**
- Las 10 referencias se buscaron en PubMed y coinciden en autor, año y DOI o PMC. También se comprobó el coautor citado por nombre (Hemilä y Chalker).
- Un consejo mencionaba una «guía de adultos mayores» que la app no tiene; se cambió por uno que no depende de ella.
- El artículo «Condición física…» habría quedado como guía por empezar con «condicion-». Se le dio un identificador propio para que cuente como investigación.

**Pruebas:**
- `prueba_articulos.js` revisa ahora 5 bloques: 18 correctas, 0 fallas. Los 70 artículos abren.
- Navegación: 464, sin fallas.

## 20 de diciembre de 2026: versión 2.114.0, 22 recetas vegetarianas y veganas con más proteína
**Por qué:** había pocas cenas vegetarianas (34) y apenas 4 desayunos veganos. El total sube de 408 a 430 recetas.

**Las 22 recetas** (todas vegetarianas; 13 veganas):
- **6 desayunos veganos:**
  - tofu revuelto a la mexicana;
  - avena de soya con proteína y moras;
  - molletes de frijol con aguacate y cáñamo;
  - licuado de soya, plátano y cacahuate;
  - tacos de soya texturizada;
  - pan pita con hummus y tofu.
- **6 colaciones:**
  - edamame con pepitas;
  - hummus con jícama;
  - garbanzos crujientes;
  - cottage con pepino;
  - yogur con cáñamo;
  - panela light con jitomate.
- **10 cenas:**
  - tacos de soya al chipotle;
  - picadillo de lenteja;
  - tofu con brócoli y arroz integral;
  - tempeh con nopales;
  - hamburguesas de frijol y avena;
  - omelette de claras con nopales;
  - quesadillas de champiñón y panela;
  - calabacitas a la mexicana con huevo;
  - ensalada de lentejas con panela;
  - sopa de alubias con tofu.

**Cómo se hizo:**
- Con `scripts/recetas/construir_j.py` (lote 2.114.0): valores de la base y etiquetas calculadas con las reglas revisadas en la 2.111 y la 2.112.
- La mayoría pasa de 20 g de proteína por porción.
- Consejos con evidencia:
  - vitamina B12 para quien sigue una dieta vegana;
  - tofu con sulfato de calcio;
  - vitamina C para absorber hierro;
  - leguminosa más cereal para completar aminoácidos;
  - avisos de soya, ajonjolí y gluten.
- La prueba nueva detectó que solo 4 recetas veganas recordaban la B12. Se agregó el recordatorio a 2 más.

**Pruebas:**
- Recetas: 55 correctas, 0 fallas.
- Alimentos: 17. Comer: 14. Hoy: 48. Navegación: 464.
- Paridad Go–Python: 1,451 alimentos iguales.

## 20 de diciembre de 2026: versión 2.113.0, 10 artículos de nutrición, mujeres y recuperación
**Por qué:** contenido continuo (#52) en las categorías con menos investigación. El total sube de 310 a 320 artículos.

| Categoría | Antes | Ahora |
|---|---|---|
| Nutrición | 18 | 22 |
| Mujeres y etapas de vida | 13 | 16 |
| Recuperación y sueño | 15 | 18 |

**Temas:**
- **Nutrición:**
  - un puñado de nueces al día (20 estudios);
  - frutas y verduras: el beneficio sigue hasta 800 g al día (95 estudios);
  - carne procesada y cáncer de colon (50 g diarios, 18 % más riesgo);
  - dieta mediterránea y el ensayo PREDIMED. Se aclara que es la versión corregida de 2018, después de retirar el artículo de 2013.
- **Mujeres:**
  - bajar de peso después del parto: dieta con ejercicio, sin afectar la lactancia;
  - ejercicio y depresión posparto, con la Línea de la Vida 800 911 2000;
  - cólicos menstruales: el ejercicio los reduce unos 25 puntos de 100.
- **Recuperación:**
  - estirar no quita el dolor muscular del día siguiente (Cochrane);
  - qué técnicas de recuperación funcionan (99 estudios: el masaje es la más eficaz);
  - el ejercicio ayuda a dormir mejor (66 estudios).

**Cómo se verificó:**
- Cada referencia se buscó en PubMed por autor y título, y se cotejaron autor, año y DOI o PMC: coinciden las 10.
- Los coautores citados por nombre (Amorim Adegboye y Linne; Herbert, de Noronha y Kamper) se comprobaron en PubMed.
- Las cifras salen del resumen oficial, y se aclara cuando la evidencia es observacional o de calidad baja.
- Los consejos que mencionan la app apuntan a funciones que existen: el sondeo para elegir la dieta, Progreso, Hoy → Sueño y el aviso de alergias del Diario.

**Pruebas:**
- `prueba_articulos.js` revisa ahora 4 bloques: 17 correctas, 0 fallas. Los 60 artículos abren.
- Navegación: 464, sin fallas.

## 20 de diciembre de 2026: versión 2.112.0, grupos de dieta revisados en toda la base y paridad Go–Python
**Por qué:** después de los alérgenos (2.111), se revisaron igual los grupos que usan los tipos de dieta.
- **Carne:** vegetariana y pescetariana.
- **Cerdo:** sin cerdo.
- **Cereales:** keto y paleo.
- **Legumbres:** paleo.
- **Miel:** vegana.

**Lo que se corrigió** (167 alimentos):
- **Carne que no se detectaba**, así que una persona vegetariana la podía recibir en su menú:
  - borrego, cabrito, conejo, venado, jabalí, bisonte, ternera, codorniz, pato, gallina, picaña, rib eye y roast beef;
  - cochinita, longaniza, kielbasa, pepperoni, queso de puerco, chicharrón, pozole, menudo y panza;
  - tacos al pastor, de suadero, de carnitas y de barbacoa, tinga, hamburguesas, hot dog y milanesa de ternera;
  - grenetina y gelatina, que son de origen animal.
  - El chicharrón y las carnitas estaban en «cerdo», pero no en «carne».
- **Cerdo:** jamón de cerdo (el de pavo no), pastor, cochinita, longaniza, kielbasa, pepperoni, queso de puerco y pozole.
- **Cereales** (para keto y paleo): tamales, tacos, quesadillas, gorditas, sopes, chilaquiles, enchiladas, pozole, esquite, totopos, nachos, cuscús, bulgur, cebada, mijo, sorgo, trigo, cerveza, granola, pizza y pan dulce.
- **Legumbres:** hummus y miso.
- **Pescado:** halibut, lisa y rocote (también como alérgeno).
- **Excepciones nuevas** (en Python y en Go):
  - el queso de puerco no es lácteo;
  - el «Pan para hamburguesa o hot dog» no lleva carne.

**Lo que no se cambió a propósito:**
- Los ejotes: la mayoría de las guías paleo los permiten.
- El jarabe de maple: no es miel.
- El maíz pozolero: «pozole» se busca como palabra completa.
- Los huevos de pato y de codorniz no cuentan como carne.

**Prueba nueva de paridad Go–Python:**
- Go tiene su propia copia de las excepciones, así que se agregó `servidor_go/restricciones_paridad_test.go` con `qa/paridad_restricciones.py`.
- Comparan alimento por alimento los alérgenos y grupos de Go y Python en toda la base (1,451 alimentos e ingredientes): todos iguales.
- Se comprobó que la prueba falla si hay una diferencia.

**Pruebas:**
- Recetas: 49 correctas, 0 fallas (nueva comprobación de grupos de dieta). Las 408 recetas siguen con etiquetas coherentes.
- Alimentos: 17. Comer: 14. Reglas: 23. Hoy: 48. Navegación: 464. Todas sin fallas.

## 19 de diciembre de 2026: versión 2.111.0, revisión sistemática de alérgenos en toda la base
**Por qué:** en la 2.107 y la 2.110 aparecieron alimentos que no avisaban su alérgeno (whey y kéfir; 15 pescados). En lugar de corregirlos uno a uno, se revisó toda la base (1,406 alimentos) para los 7 alérgenos restantes.

**Cómo se hizo:**
1. Para cada alérgeno se buscaron, con una lista amplia de palabras, los alimentos que por su nombre deberían avisar y no avisaban.
2. Cada candidato se revisó a mano.
   - Los tamales, gorditas, sopes, chilaquiles y enchiladas son de maíz: **no** se marcan con gluten.
   - Los fideos de arroz, la galleta de arroz y la harina de maíz tampoco.
   - La leche de coco no es lácteo.
   - La barra de proteína y la proteína vegetal en polvo varían según la marca, así que no se marcaron.
3. Se agregaron las palabras que faltaban y se revisaron, una por una, todas las coincidencias nuevas.

**Lo que ahora avisa** (127 avisos nuevos en 110 alimentos):
- **Gluten:** cerveza (también la sin alcohol, que es de malta), granola y barras de granola, corn flakes (llevan malta de cebada), croissant, tortas, hamburguesas, pizza, hot dog, burritos, nuggets, donas, bagels, panqués, pasteles, pays, waffles, bísquets, pretzels, sopa de fideo, fideos de huevo y soba, y milanesas.
- **Huevo:** pasteles, panqués, hot cakes, waffles, conchas, rompope, donas de pastel y galletas con chispas, de avena y de azúcar.
- **Lácteos:** leche semidescremada y deslactosada (sin lactosa, pero sigue siendo proteína de leche), condensada, evaporada, de cabra y de oveja; leche con chocolate; cajeta; caseína; helado; arroz con leche y galletas de leche.
- **Cacahuate, frutos secos y ajonjolí:** mole poblano. **Ajonjolí:** hummus (lleva tahini). **Frutos secos:** castañas y piñón.
- **Mariscos:** caracol.

**Falsos positivos corregidos:**
- «Caracol (concha) asado» salía con gluten (y con la lista nueva habría salido con huevo) por la palabra «concha». Ahora se busca «concha (pan» y el caracol cuenta como marisco.

**Recetas con etiquetas equivocadas:**
- «Yogur griego con mango y granola» (2.107) decía «sin gluten»: la granola no se detectaba. Se reconstruyó el lote.
- «Pasta con tofu en salsa de pesto de espinaca» decía «vegana», pero todas las pastas llevan queso panela (error que ya existía). Ahora es vegetariana. No se cambiaron sus ingredientes.
- Revisadas las 408 recetas: ninguna tiene ya etiquetas que contradigan sus alérgenos.

**Pruebas:**
- `prueba_recetas.js` agrega 4 comprobaciones: 48 correctas, 0 fallas.
  - todas las recetas tienen etiquetas coherentes;
  - 16 alimentos que deben avisar, avisan;
  - 9 que no deben avisar, no avisan;
  - Go recibe las listas nuevas.
- Alimentos: 17. Comer: 14. Reglas: 23. Hoy: 48. Navegación: 464. Todas sin fallas.

## 19 de diciembre de 2026: versión 2.110.0, 25 recetas con pescado y desayunos, alergia al pescado corregida y auditoría en día de descanso
**Nota:** la sesión estuvo detenida del 15 al 19 de diciembre, y el recordatorio se acumuló 22 veces sin que nadie trabajara. Se retomó donde había quedado.

**Auditoría completa en día de descanso** (sábado; la del 15 fue en día de entrenamiento):
- Revisor de diseño: 0 hallazgos en las 6 combinaciones y 0 errores de JavaScript.
- Apartados: 162, 222 y 299 controles, sin hallazgos.
- Enlaces: 941, 1281 y 701 revisados, sin problemas.
- Solo aparecen las marcas ya aceptadas. **No hubo nada que corregir.**

**25 recetas nuevas** (408 en total):
- **12 desayunos:**
  - huevos con salmón ahumado;
  - avena con plátano, chía y nuez;
  - molletes integrales;
  - parfait de yogur;
  - hot cakes de avena y claras;
  - sándwich de atún en pan pita;
  - burrito de huevo y frijol;
  - licuado verde;
  - pan de centeno con requesón y huevo;
  - huevos a la mexicana con atún;
  - cottage con frutos rojos;
  - quesadillas de flor de calabaza.
- **13 comidas con pescado y mariscos:**
  - huachinango a la veracruzana y huachinango empapelado;
  - robalo al mojo de ajo;
  - trucha con quinoa;
  - pasta integral con atún;
  - ensalada de pulpo;
  - bacalao con garbanzos;
  - salmón con arroz integral;
  - tacos gobernador ligeros;
  - ceviche de camarón cocido;
  - sopa de mariscos;
  - hamburguesas de atún;
  - ensalada de sardina con alubias.
- Hecho con `scripts/recetas/construir_i.py`: valores de la base y etiquetas calculadas, igual que en la 2.107. Una receta repetida («Tilapia empapelada con verduras») se cambió por huachinango empapelado.
- Consejos de seguridad incluidos:
  - salmón ahumado y listeria en el embarazo;
  - ceviche solo con camarón ya cocido;
  - desalar el bacalao seco;
  - alergia a mariscos.

**Error corregido en las alergias** (`restricciones.py`, que también usa Go):
- Al armar las recetas, el huachinango y el robalo salieron como «veganos».
- Al revisar toda la base, 15 pescados y 4 mariscos no se detectaban, así que alguien con alergia al pescado o a los mariscos no recibía aviso:
  - pescados: huachinango, robalo, abadejo, bagre, carpa, dorado (mahi-mahi), eglefino, esturión, lenguado, macarela, mero, pez espada, sierra, anchoa y arenque;
  - mariscos: acocil, langostino, almeja y callo de hacha.
- Se agregaron y ahora cambian exactamente esos 22 alimentos de la base.
- Para el dorado se usa «mahi», para que el «taco dorado» no se marque como pescado. El romero tampoco se marca, porque la búsqueda es por palabra completa.
- Ninguna receta anterior estaba afectada.

**Pruebas:**
- `prueba_recetas.js` revisa ahora también este lote y los pescados nuevos: 44 correctas, 0 fallas.
- Alimentos: 17. Comer: 14. Reglas: 23. Hoy (en día de descanso): 48. Navegación: 464. Todas sin fallas.

## 15 de diciembre de 2026: versión 2.109.0, auditoría completa y 10 artículos de Ganar músculo
**Auditoría completa** (pendiente desde la 2.104; corrida en martes, día de entrenamiento):
- Revisor de diseño: 0 hallazgos en las 6 combinaciones (cliente y profesional, computadora y celular, claro y oscuro) y 0 errores de JavaScript.
- Apartados: 162 controles (cliente en computadora), 222 (cliente en celular) y 299 (profesional), sin hallazgos. Los menús abren todos.
- Enlaces: 933, 1263 y 691 revisados, sin problemas.
- Las marcas de `/dieta`, `/marca`, `/coach/invitar` y la portada son las mismas que ya se revisaron y aceptaron: el celular blanco de la portada y sus tarjetas son parte del diseño.
- **No hubo nada que corregir.**

**10 artículos nuevos de Ganar músculo** (310 en total; esta categoría pasa de 17 a 27 artículos de investigación):
- dejar de entrenar: qué se pierde y qué tan rápido (103 estudios);
- memoria muscular: ciclos de 6 semanas con 3 de descanso igualaron al entrenamiento continuo;
- drop sets: el mismo crecimiento en menos tiempo;
- bandas elásticas: la misma fuerza que con máquinas y mancuernas;
- restricción del flujo sanguíneo: músculo similar con cargas ligeras, con precauciones;
- periodización: más fuerza, pero el mismo músculo;
- conexión mente-músculo: 12.4 % frente a 6.9 % en el bíceps;
- variar ejercicios con un plan, no al azar;
- fase excéntrica: 10.0 % frente a 6.8 % de crecimiento;
- respuesta individual: de -11 % a +30 % de músculo con el mismo programa.

**Cómo se verificó:**
- Cada referencia se buscó en PubMed por autor y título.
- Se cotejaron automáticamente el autor, el año y el DOI o PMC de las 10: coinciden todas.
- Las cifras salen del resumen oficial y se aclara cuando el estudio es pequeño o no es concluyente.
- Las funciones de la app que citan los artículos (Pausar un periodo, filtro de banda elástica en Ejercicios, Progreso, Mi programa) existen.

**Pruebas:**
- `prueba_articulos.js` revisa ahora los bloques 4, 5 y 6: 16 correctas, 0 fallas. Los 50 artículos abren.
- Navegación: 464, sin fallas.

## 14 de diciembre de 2026: versión 2.108.0, fases de movimiento en 10 ejercicios más
**Por qué:** era el siguiente pendiente (opcional) de la tarea programada. Estos 10 movimientos pasaban directo de la pose inicial a la final, a velocidad pareja y sin pausas.

**Qué cambió** (11 ejercicios, con el mismo criterio de ritmo de la 2.99: ACSM 2009 y NSCA):
- **Core y TRX, con el regreso lento:**
  - rueda abdominal: sale hacia afuera en 1.6 s;
  - pallof press y pallof press con banda: sostienen 2 s con los brazos extendidos, que es el trabajo antirrotación;
  - remo invertido y curl femoral en TRX;
  - rotación externa con banda;
  - Y-T-W en TRX.
- **Balísticos, rápidos y sin pausa larga:**
  - clean con kettlebell: primero extiende la cadera con los brazos largos y después lleva la pesa al pecho;
  - slam: lanza en 0.4 s y recoge el balón sin prisa;
  - wall ball;
  - burpee: antes pasaba de la plancha a estar de pie «flotando»; ahora va de la plancha a la cuclilla con las manos junto a los pies, salta con los brazos arriba y regresa en orden inverso.

**Revisión:**
- Se regeneraron los videos (claro y oscuro) de los 11 ejercicios y se compararon tiras de cuadros antes y después.
- Las imágenes fijas no cambian, porque el inicio y el final son los mismos.
- El visor 3D del navegador no tiene errores.
- Prueba de ilustraciones: 55 correctas, 0 fallas.

## 14 de diciembre de 2026: versión 2.107.0, 30 recetas nuevas calculadas con la base y alergias a la leche corregidas
**Por qué:** era el siguiente pendiente (recetas verificadas, #52). Faltaban recetas post-entreno (31), colaciones (48) y cenas (69), y casi no había pescado rico en omega-3 (2 con sardina y 11 con salmón). El total sube de 353 a 383 recetas.

**Sobre los 8 ingredientes por verificar contra USDA:** ya se habían revisado después de la 2.89 (ver «Revisión de los 8 ingredientes»). No había errores, solo variantes del mismo alimento, y se decidió no mover las recetas anteriores. El recordatorio lo seguía marcando como pendiente por error; ya se quitó.

**Las 30 recetas:**
- **10 post-entreno:**
  - licuados de plátano con avena, de fresa con requesón y de chocolate con cacahuate;
  - yogur griego con mango;
  - bowls de pollo, de salmón y de camarón con arroz integral;
  - tacos de atún;
  - camote con pavo;
  - sándwich de huevo y pavo.
- **8 colaciones:**
  - jícama y pepino con requesón;
  - cottage con piña;
  - huevos cocidos;
  - kéfir con frutos rojos y chía;
  - barquitos de lechuga con atún;
  - yogur con plátano y cacao;
  - sardinas sobre galletas de arroz;
  - yogur con manzana y nuez.
- **12 cenas:**
  - sardinas a la mexicana con nopales;
  - salmón al horno;
  - ensalada de tilapia y tacos de pescado al chipotle;
  - caldo tlalpeño ligero;
  - omelette de champiñones;
  - ensalada de atún con garbanzo;
  - fajitas de arrachera;
  - calabacitas rellenas de pavo;
  - sopa de lentejas (vegana);
  - nopales con huevo y frijoles;
  - atún sellado con jícama y mango.
- **En total:** 13 vegetarianas (1 vegana), 17 con carne o pescado y 4 con pescado rico en omega-3.

**Sin inventar valores:**
- `scripts/recetas/construir_h.py` es una copia del constructor de la 2.89 que acepta carne y pescado.
- Cada ingrediente usa el nombre exacto de un alimento de la base y sus valores por 100 g.
- El constructor se detiene si:
  - un ingrediente no existe en la base;
  - un nombre tiene dos valores distintos;
  - un nombre de receta ya existe (pasó con 3, que se cambiaron por otras recetas);
  - una etiqueta no corresponde.
- «Vegana», «vegetariana», «sin gluten» y «omega-3» siempre se calculan con las mismas reglas de alergias y dietas de la app.

**Error corregido en las reglas de alergias** (`restricciones.py`, que también usa Go):
- La proteína **whey** y el **kéfir** no se detectaban como lácteos. Alguien con alergia a la leche no recibía el aviso al registrarlos, y una receta con whey podía salir como vegana.
- El **colágeno** pasaba como apto para la dieta vegana; ahora cuenta como de origen animal.
- Solo cambian esos 4 alimentos de la base.

**Pruebas:**
- `prueba_recetas.js` revisa ahora también este lote, la corrección de alérgenos y la ficha de las sardinas: 36 correctas, 0 fallas.
- Alimentos: 17. Comer: 14. Reglas: 23. Navegación: 464. Hoy: 48. Todas sin fallas.
- Los ids de los alimentos del diario no cambiaron.

## 14 de diciembre de 2026: versión 2.106.0, 20 artículos nuevos con evidencia verificada
**Por qué:** era el siguiente pendiente de la tarea programada (contenido verificado, #52). El total de artículos sube de 280 a 300.

**Por categoría:**

| Categoría | Antes | Ahora |
|---|---|---|
| Salud y movimiento | 28 | 33 |
| Recuperación y sueño | 11 | 15 |
| Mujeres y etapas de vida | 10 | 13 |
| Pérdida de grasa | 12 | 15 |
| Suplementos | 22 | 25 |
| Nutrición | 16 | 18 |

**Temas:**
- **Recuperación y sueño:** siestas para deportistas, masaje deportivo, cafeína y sueño (cuántas horas antes de dormir) y ropa de compresión.
- **Mujeres y etapas de vida:** síndrome de ovario poliquístico, escapes de orina al entrenar y ejercicio en el embarazo para prevenir la diabetes gestacional y la preeclampsia.
- **Pérdida de grasa:** por qué el ejercicio solo adelgaza menos de lo esperado (gasto «restringido»), comer más lento y bebidas azucaradas.
- **Suplementos:** nitrato o jugo de betabel, colágeno y multivitamínicos.
- **Salud y movimiento:**
  - fuerza de agarre y mortalidad (estudio PURE);
  - pesas y longevidad (30 a 60 minutos por semana);
  - tiempo sentado;
  - ejercicio para la depresión, con la Línea de la Vida 800 911 2000;
  - dolor lumbar crónico (revisión Cochrane).
- **Nutrición:** edulcorantes sin calorías y reducción de sal.

**Cómo se verificó:**
- Cada referencia se buscó en PubMed por autor y título exacto.
- Se cotejaron automáticamente el primer autor, el año y el DOI o PMC de las 20 referencias: las 20 coinciden.
- Las cifras de cada artículo salen del resumen oficial del estudio, y los textos son resúmenes propios.
- Se indica cuando la evidencia es observacional o de certeza baja.
- 11 referencias tienen texto completo gratuito en PubMed Central.

**Pruebas:**
- `prueba_articulos.js` revisa ahora los dos bloques (2.90 y 2.106): 15 correctas, 0 fallas. Los 40 artículos abren con sus secciones y referencias enlazadas.
- Navegación: 464, sin fallas.

**Pendiente:**
- recetas nuevas;
- verificar contra USDA los 8 ingredientes con valores distintos;
- fases opcionales en 10 ejercicios;
- el crunch en el suelo, si el dueño lo aprueba.

## 14 de diciembre de 2026: versión 2.105.0, técnica 3D corregida en máquinas y poleas
**Por qué:** era el siguiente pendiente de la tarea programada. Se revisaron cuadro por cuadro los 30 ejercicios de máquina y polea que faltaban; los 5 restantes ya se habían corregido en la 2.102.

**Lo que estaba mal y cómo quedó** (13 ejercicios):
- **Press de pecho en máquina:** salía acostado sobre un banco y sin barra, agitando los brazos. Ahora está sentado con la espalda apoyada y empuja al frente a la altura del pecho; los brazos de la máquina acompañan.
- **Press de hombro en máquina:** salía de pie y sin máquina. Ahora está sentado con respaldo alto y sube junto a la cara.
- **Elevaciones laterales en máquina:** salía de pie. Ahora está sentado, con el pecho en el cojín y los codos flexionados.
- **Elevaciones laterales en polea:** no tenía cable. Ahora tiene un cable por mano desde la polea baja.
- **Curl en polea baja:** no tenía polea. Ahora la polea queda al frente y la barra sube con los codos pegados.
- **Extensión de tríceps en polea:** la torre tapaba el movimiento. Ahora se ve de perfil, con el codo fijo.
- **Extensión con cuerda sobre la cabeza:** ahora queda de espaldas a la polea, con el tronco inclinado y el cable.
- **Sentadilla hack:** se veía como sentadilla libre con barra. Ahora tiene las guías del carro, la plataforma y el tronco menos inclinado.
- **Sentadilla, zancada y elevación de talones en máquina Smith:** ahora tienen los rieles y la barra sobre la espalda; en la zancada la barra iba en las manos a la altura de la cadera.
- **Prensa de piernas:** el cuerpo quedaba metido en una caja. Ahora está recostado a 45° y la plataforma sube y baja con los pies.

**Sin cambios, porque ya estaban bien:**
- press de banca e inclinado en Smith;
- hip thrust en Smith;
- jalones, remos, pull-over, face pull y deltoide posterior;
- dominadas asistidas;
- extensión de cuádriceps, curl femoral acostado y sentado;
- elevación de talones sentado y de pie;
- pallof press.

**Revisión:**
- Se regeneraron los videos (claro y oscuro), las imágenes anatómicas, las figuras y las miniaturas de los 14 ejercicios.
- El tríceps con banda comparte la cámara nueva.
- El visor 3D del navegador muestra los patrones nuevos sin errores.
- Pruebas de ilustraciones (55), navegación (464) y Entrenar (21): sin fallas.

**Pendiente:** el crunch abdominal en el suelo sigue esperando la aprobación del dueño.

## 14 de diciembre de 2026: versión 2.104.0, Guía de uso, Mi programa y Planes más visuales
**Por qué:** era el primer pendiente de la tarea programada: estas tres páginas seguían siendo casi pura lista de texto en la computadora.

**Guía de uso:**
- cabecera de color con el botón «Repetir el recorrido guiado» a la vista;
- cada apartado lleva su ícono, con el color de su sección de la barra lateral;
- «Cómo usarlo» queda plegado: se ve primero para qué sirve y se abre el paso a paso solo si se necesita;
- el buscador y los filtros funcionan igual que antes.

**Mi programa:**
- tira nueva **«Tu semana»**: una tarjeta por día con el día de la semana, el nombre, los músculos que trabaja y sus ejercicios, series y minutos; al tocarla baja a ese día;
- cada ejercicio de la tabla muestra su miniatura (inicio y final del movimiento);
- en la computadora la columna del ejercicio tiene ancho mínimo para que el nombre no se corte letra por letra; en el celular la tira se desliza de lado.

**Planes:**
- cada plan lleva su ícono (corazón para Gratis, estrella para Pro y grupo para Coach);
- se ven los 5 beneficios principales y el resto se abre con «Ver todo lo que incluye»;
- «¿En qué se diferencian?» pasó de filas de texto a tarjetas.

**Corrección encontrada en la revisión:** en la tarjeta «Hoy toca» de la página de inicio, las series × repeticiones («3 × 6–8») salían en lila claro sobre fondo blanco. Solo se notaba en días de entrenamiento, por eso no había salido antes. Ahora son gris legible en los dos temas.

**Revisión:**
- 13 pruebas automáticas sin fallas:
  - navegación 464; Hoy 48; gestión 31; gimnasio 72;
  - Entrenar 21; Comer 14; Progreso 21; recetas 26;
  - alimentos 17; artículos 13; reglas 23; IA 19; ilustraciones 55.
- Revisor de diseño: 0 hallazgos en las 6 combinaciones, después de la corrección.
- Apartados: 162 controles (cliente en computadora), 222 (cliente en celular) y 299 (profesional), sin hallazgos.
- Enlaces: 882, 1192 y 641 revisados, sin problemas; 0 errores de JavaScript.
- Diagnóstico: 30 pruebas, 0 fallas y los 2 avisos de siempre (traducciones y datos del responsable legal).

## 13 de diciembre de 2026 (noche): versión 2.103.0, portada con la esencia de la primera, más minimalista y persuasiva
**Lo que pidió el dueño:** le gustaba más la primera portada, porque atraía a la gente nueva y a la vez dejaba claro que también entrenamos a profesionales. Pidió mejorar el marketing y la persuasión, recalcar lo mejor de FitBase y hacerla más minimalista y actualizada, conservando la esencia de la primera.

**Lo que se conservó de la primera portada:**
- portada oscura con brillo violeta y el titular «Tu mejor versión empieza con un plan que sí entiendes»;
- las palabras que rotan («ti que empiezas, ti que ya entrenas, ti que compites, entrenadores»);
- el celular con tarjetas flotantes;
- la cinta «Desde tu primer día en el gym hasta la tarima»;
- la sección oscura para entrenadores y la llamada final.

**Lo que se hizo más minimalista:**
- se quitaron la retícula y los orbes, el teléfono fijo por pasos, el mosaico de 8 funciones, el selector de dos caminos y los dispositivos con vista en vivo (la demo sigue en «Explorar la demo»);
- mide unos 6,900 px de alto en computadora, frente a 12,141 de la primera.

**Mensajes que venden** (solo datos reales; sin testimonios ni cifras inventadas):
- en la portada: «Sin tarjeta · Sin anuncios · Listo en 2 minutos»;
- **«Por qué FitBase»**, en tres bloques:
  - «Cada ejercicio, bien hecho», con cuatro ejercicios en movimiento (videos propios);
  - «Un plan con criterio profesional»: la IA propone y las reglas profesionales revisan, y las calorías y los pesos se ajustan solos;
  - «Comida de aquí, sin contar a mano»: 353 recetas, equivalentes del SMAE y lista del súper;
- bloque nuevo **«Para quien ya compite»**: registro de series con RIR, fuerza estimada (e1RM), plan por semanas hasta la competencia y medidas ISAK;
- entrenadores y gimnasios: alertas, expedientes con su marca, retos con premios, socios y cobros, gratis hasta 3 clientes;
- planes y preguntas frecuentes, con la respuesta para quien ya compite.

**Capturas y cambios técnicos:**
- capturas nuevas a medida exacta: celular de 440 × 956 pt a 2× (iPhone 18 Pro Max) y computadora de 1440 × 900;
- se retiraron 13 capturas sin uso (respaldadas fuera del paquete);
- la barra superior enlaza a Por qué FitBase, Para competidores, Para entrenadores, Planes y Preguntas;
- los videos y las palabras que rotan se detienen fuera de vista o con la pestaña oculta, y respetan «reducir movimiento».
- **Revisión en el navegador:** en computadora y celular las palabras rotan, los 4 videos se reproducen, las 5 imágenes cargan y no hay errores de JavaScript.

## 13 de diciembre de 2026 (noche): versión 2.102.0, catálogo de ejercicios en tarjetas con movimiento, computadora más visual y técnica 3D corregida
**Lo que pidió el dueño:**
- Que los módulos de la web en computadora tengan más diseño, imágenes e ilustraciones, como se ven en el celular.
- Investigar cómo muestra IronFit su catálogo de ejercicios.
- Con un video que él grabó del catálogo de IronFit: mostrar así nuestros ejercicios, pero sin que se vea copiado ni nos afecte legalmente, y mejorar la animación 3D con la realización correcta de esos ejercicios.

**Investigación de IronFit** (solo referencia; no se inició sesión ni se tocó su base de datos):
- **Técnica:** la app parece hecha con Expo / React Native Web y Supabase, y el catálogo pide iniciar sesión.
- **Video del dueño:** cada tarjeta alterna dos imágenes fijas (inicio y final) con un fundido de unos 2.4 s.
- **Diseño:**
  - fondo negro con verde y lista de músculos en una columna lateral con letra condensada;
  - cuatro tarjetas por fila con número de catálogo;
  - figura de rayos X con el músculo en rojo y etiqueta roja.
- **Para no copiar se evitó todo eso:**
  - la columna lateral (además, el dueño ya la había descartado el 6 de diciembre);
  - la paleta negro y verde, los números de catálogo, la figura de rayos X y las etiquetas rojas.
  - Solo se usó la idea general de una cuadrícula de tarjetas con imagen, que es común.

**Lo que se hizo:**
- **Catálogo de ejercicios en tarjetas** (`/ejercicios`, computadora y celular):
  - cada tarjeta lleva la ilustración anatómica grande de FitBase y reproduce en bucle su video propio, con las fases reales del movimiento (no un fundido de dos imágenes);
  - solo suenan las tarjetas que están en pantalla y las demás no descargan nada; con «reducir movimiento» se ve la imagen fija;
  - botones redondos de grupo con su conteo y buscador con contador;
  - equipo y tipo dentro de «Filtros»;
  - colores de FitBase en tema claro y oscuro.
- **Técnica 3D corregida** (en el visor y en los generadores de imágenes y videos):
  - **cruce de poleas:** un cable por mano desde las poleas altas, un pie adelantado, el tronco algo inclinado y las manos que se juntan frente a la parte baja del pecho;
  - **pec deck:** con los brazos de la máquina;
  - **abducción y aducción en máquina:** rango real de unos 40° por lado, cojines por fuera o por dentro de las rodillas y vista de frente;
  - **crunch en polea:** la cadera queda fija y se enrolla la columna, lejos del poste.
  - Se regeneraron sus videos, imágenes (anatomía y figura) y miniaturas.
- **Computadora más visual** (solo de 1024 px en adelante; el celular no cambia):
  - cabecera de color en cada página, con el ícono de la página en un mosaico del color de la sección;
  - letra y tarjetas más grandes, íconos en la barra lateral y mejor uso de los monitores grandes (hasta 1,720 px de ancho).
- **En todas las pantallas:**
  - las casillas se marcan como mosaicos completos;
  - las escalas del 1 al 5 (energía, ánimo, estrés, calidad del sueño) son cinco botones grandes, y el formulario sigue enviando el mismo valor.
- **Correcciones encontradas al probar:**
  - con la cabecera nueva, la ventana «Cambiar mi programa» se extendía por debajo de la barra lateral; ahora se ancla a la orilla derecha de la cabecera;
  - las imágenes de los pasos de la portada se achicaron de 780 a 400 px (de 67–89 KB a 27–35 KB).
- **Pruebas y auditoría:**
  - las 13 pruebas pasan sin fallas: navegación 464, ilustraciones 55 (7 comprobaciones nuevas del catálogo) y Entrenar 21;
  - auditoría completa:
    - revisor de diseño: 0 hallazgos en 6 combinaciones;
    - 589 controles (menús, pestañas, ventanas y filtros): ninguno vacío;
    - 2,715 enlaces internos: todos funcionan;
    - 0 errores de JavaScript.

## 13 de diciembre de 2026 (madrugada): versión 2.101.0, la web ya no se traba, revisión completa y 10 bocetos de portada
**Lo que pidió el dueño:**
- Optimizar la página, porque se llegaba a trabar.
- Revisar con el agente de revisión toda la web: marcos, apartados que no abren contenido, colores e imágenes.
- Diez bocetos de portada para marketing digital (directos, minimalistas y profesionales), con medidas exactas de iPhone 18 Pro Max, laptop, monitor grande y tableta.
- Que los módulos en computadora sean tan visuales como en el celular. Esto se analizó en esta versión y el rediseño va en la siguiente.

**Rendimiento** (lo hizo un agente en segundo plano; medido antes y después en computadora y en celular con la CPU frenada 4×):
- **La traba principal era la transición entre páginas:** capturaba la página entera. Durante 0.45 a 0.6 s después de cada cambio, entre 80 y 100 % de los clics no llegaban a su destino.
  - Se quitó la transición entre documentos.
  - La página ahora responde en 82 ms en computadora (antes 698) y en 238 ms en celular (antes 822).
- **Ejercicios:** se muestran primero 40 y un botón «Ver los 150 ejercicios». Al desplazarse va a 59–60 cuadros por segundo (antes 31–49) y pesa 1.3 MB (antes 2.5).
- **Visor 3D:** solo se carga cuando se va a ver y se detiene cuando no está a la vista. La ficha en reposo bajó de 431–567 a 11–13 ms de CPU por segundo en celular.
- **Otras correcciones:**
  - el punto «En vivo» del panel de entrenador ya no repinta sin parar;
  - las barras de recetas solo se animan al principio;
  - hay menos desenfoque de vidrio en las barras;
  - los contadores de la portada ya no obligan a recalcular la página;
  - se quitó una fuente que se descargaba dos veces;
  - el carrusel de artículos se pausa con la pestaña oculta.
- **Miniaturas de ejercicios:** antes se mostraban imágenes de 480 px a 56 px. Ahora hay 300 miniaturas de 120 × 100 (2.5 KB cada una), generadas con `scripts/anatomia/miniaturas.py`.

**Revisión visual:**
- `revisar_todo.sh` dio 0 hallazgos en 6 combinaciones.
- Se probaron 592 controles (menús plegables, pestañas, ventanas y filtros) y ninguno queda vacío.
- 2,682 enlaces internos: todos funcionan.
- Colores: cada sección tiene el suyo en claro y oscuro.
- Imágenes: se corrigió el logo roto de «Mi marca»; ahora avisa si falta el archivo.
- Ningún error de JavaScript.

**Bocetos de portada:**
- 10 propuestas en un lienzo de diseño (ver el enlace entregado al dueño):
  1. directo;
  2. calculadora como gancho;
  3. antes y después del método;
  4. editorial oscuro;
  5. el ejercicio en movimiento;
  6. dos públicos;
  7. embudo por objetivo;
  8. prueba social;
  9. producto en todas las pantallas;
  10. hecho para México.
- **Dispositivos con medidas exactas:**
  - **iPhone 18 Pro Max:** 6.9″, 2868 × 1320 px, 440 × 956 pt y cuerpo de 163.4 × 78.0 mm, según la ficha técnica de Apple. Las capturas se tomaron a 1320 × 2868 px.
  - **Tableta 13″:** 1032 × 1376 px.
  - **Laptop 15″:** 1440 × 900 px.
  - **Monitor 27″:** 2560 × 1440 px.
- Los testimonios, las fotos de antes y después y la calificación en tiendas quedaron como espacios para llenar con material real; no se inventaron datos.
- Falta que el dueño elija uno o una combinación.

**Análisis de computadora contra celular:**
- En 52 páginas el contenido es el mismo y casi ninguna tiene imágenes en ninguno de los dos tamaños.
- El celular se siente más visual por la letra más grande, las tarjetas de ancho completo y la barra de íconos de color.
- En computadora la letra es chica, la barra lateral es solo texto y en un monitor de 27″ la página usa poco más de la mitad del ancho.
- Eso es lo que corrige el rediseño de la siguiente versión.

## 13 de diciembre de 2026 (noche): versión 2.100.0, la página ya no se bloquea al entrar, portada minimalista y videos de ejercicios
El dueño avisó que al entrar no podía mover ni tocar nada, y pidió terminar el diseño y hacer la página de inicio más minimalista, conservando el estilo de marketing.

**Causa del bloqueo (encontrada con una prueba que entra como cliente y como cuenta nueva):**
- La guía de uso se abría sola al entrar y ponía una capa encima de toda la página.
- Los clics fuera de su burbuja no hacían nada.
- Desde el segundo paso esa capa era transparente, así que la página se veía normal pero no respondía.

**Lo que se hizo:**
- **Guía que no bloquea:**
  - Al entrar solo aparece una tarjeta pequeña, «¿Primera vez en FitBase?», con «Ver la guía» y «Ahora no». No tapa nada.
  - El recorrido completo empieza solo si la persona lo pide (o desde Yo → Guía de uso).
  - Durante la guía, un clic fuera de la burbuja, la tecla Esc o el nuevo botón × la cierran.
  - Se comprobó en computadora y celular: después de entrar no queda ninguna capa encima, se puede desplazar y los menús responden.
- **Página de inicio minimalista** (mismo mensaje de marketing en menos espacio):
  - Pasó de 12,141 px a unos 5,700 px de alto en computadora y de 16,827 a 8,219 en celular.
  - Secciones: portada con computadora y celular, cifras, cómo funciona en 3 pasos, 6 funciones, para entrenadores, planes, preguntas y llamada final.
  - Fondo claro u oscuro según el tema, un solo color de acento, íconos de línea en lugar de emojis.
  - Capturas nuevas con el diseño actual. Las anteriores mostraban el diseño oscuro viejo y el chat Coach IA, que ya no existe.
  - Se quitó el anuncio «Coach con inteligencia artificial».
  - Se respaldó la versión anterior fuera del paquete.
- **Videos cortos en bucle por ejercicio** (punto pendiente de la investigación de imágenes):
  - 300 videos MP4 de 150 ejercicios (uno por tema, claro y oscuro), con un promedio de 22 KB y 6.5 MB en total.
  - Usan el estilo limpio de las ilustraciones y las mismas fases y pausas del visor 3D.
  - Las fases ahora viven en una sola función (`movimiento`), que comparten el visor y el generador.
  - En la ficha, la vista «Anatomía» empieza con el movimiento en bucle; «Ver inicio y final» muestra las dos imágenes.
  - Con «reducir movimiento» empiezan las imágenes fijas y el video no se descarga.
  - El video solo se reproduce mientras se ve. Tocarlo lo pausa o lo reanuda.
- **Pruebas:** todas sin fallas.

  | Prueba | Correctas |
  |---|---|
  | Navegación | 464 |
  | Hoy | 48 |
  | Gestión de clientes | 31 |
  | Gimnasio | 72 |
  | Entrenar | 21 |
  | Comer | 14 |
  | Progreso | 21 |
  | Recetas | 26 |
  | Alimentos | 17 |
  | Artículos | 13 |
  | Guías y revisión profesional | 23 |
  | IA | 19 |
  | Ilustraciones (con 7 comprobaciones nuevas del video) | 51 |

**Lo que sigue:**
1. Hacer más visuales la Guía de uso, Mi programa y Planes.
2. Contenido verificado (recetas y artículos).
3. Opcional: fases en los 10 ejercicios candidatos que siguen con dos posiciones.

## 13 de diciembre de 2026 (tarde): versión 2.99.0, fases técnicas en 28 movimientos más
La tarea programada pidió seguir con lo pendiente: pasar más ejercicios a fases técnicas en la animación 3D.

**Corrección de un dato anterior:** en 2.98.0 se escribió que faltaban 136 ejercicios por pasar a fases. No era así: los 14 patrones con fases de la 2.95.0 ya cubrían 59 de los 150 ejercicios.

**Lo que se hizo:**
- Los 28 patrones de movimiento que solo iban en línea recta entre dos posiciones ahora tienen fases: bajada, pausa, subida y pausa, con la parte excéntrica más lenta que la concéntrica (ACSM 2009; NSCA, 4.ª ed., 2016; Schoenfeld y cols., 2015).
  - Ejemplos: aperturas, fondos, face pull, remos en máquina y polea, extensiones y curls de pierna, abducción y aducción, talones, crunch en polea, elevación de piernas colgado y swing con kettlebell.
  - En face pull, remos, crunch en polea, elevación de piernas y swing se ajustó también la posición intermedia, para que el codo, la cadera o el tronco sigan la trayectoria correcta.
- **Cobertura:** de 59 a 95 de los 150 ejercicios con fases técnicas. Los 55 restantes siguen con dos posiciones:
  - casi todos son cardio, planchas e isometría, estiramientos, yoga, pilates y liberación con rodillo, donde la técnica no depende de una bajada lenta y una subida;
  - 10 son candidatos para la siguiente ronda: rueda abdominal, Pallof, cargada, remo y curl femoral en TRX, rotación externa, YTW, slam, wall ball y burpee.
- La imagen de «Final» de cada ficha no cambia (es la misma posición), así que no hizo falta regenerar las 300 ilustraciones.
- **Prueba de ilustraciones más estable:** la comprobación de que la animación avanza ahora toma varias capturas, porque las pausas técnicas podían hacer coincidir dos cuadros. El cambio a la pestaña «Video» se hace con un clic directo: con el render 3D por software, Playwright a veces creía que el lienzo tapaba el botón. Se revisó a mano que no se enciman.
- **Revisión visual:** se tomaron tiras de cuadros de face pull, remo en polea baja, crunch en polea, fondos y swing. Las fases avanzan y no hay errores de JavaScript.
- **Pruebas:**

  | Prueba | Correctas |
  |---|---|
  | Ilustraciones | 44 (3 de 3 veces) |
  | Entrenar | 21 |
  | Gimnasio | 72 |
  | Hoy | 48 |
  | Diagnóstico | 30 pruebas, 0 fallas |

**Lo que sigue:**
1. Un video corto en bucle por ejercicio (MP4 o WebM, de 20 a 60 KB) con el estilo limpio. Con «reducir movimiento» se ven las dos imágenes fijas.
2. Hacer más visuales la Guía de uso, Mi programa y Planes.
3. Contenido verificado (recetas y artículos).

## 13 de diciembre de 2026 (mañana): versión 2.98.0, orden, revisión completa e ilustraciones limpias
El dueño mandó capturas del panel de notificaciones recortado y de la barra lateral. Pidió:
- revisar toda la página;
- ordenar los submódulos por importancia y con menos texto;
- subir la campana junto a FitBase;
- investigar imágenes de ejercicios más limpias.

**Lo que se hizo:**
- **Barra lateral:**
  - submódulos agrupados del más usado al menos usado y con nombres cortos («Registro diario y hábitos» → «Registro diario», «Zen: yoga, pilates y meditación» → «Zen»);
  - la campana arriba, junto a la marca;
  - las vistas en un selector compacto.
- **Panel de notificaciones:** siempre cabe en la pantalla.
- **Revisión completa:** un revisor automático recorrió 436 páginas (cliente, profesional y administración, en computadora y celular, en tema claro y oscuro).
  - Pasó de 124 hallazgos a 0.
  - Además se revisaron a ojo todas las ventanas que se abren encima del contenido.
  - Se corrigieron contrastes, desbordes en el celular, el menú «Más» recortado y «Cambiar mi programa», que se abría detrás de la tabla.
- **Imágenes de ejercicios:**
  - Un agente investigó estilos limpios y fuentes con licencia: MakeHuman y Quaternius son CC0; wger es casi todo CC-BY-SA; las imágenes de free-exercise-db no tienen licencia clara y no se deben usar.
  - Recomendó renderizar fuera de línea con el modelo propio, en un estilo plano de tonos.
  - Con eso se generaron de nuevo las 300 imágenes con figura limpia, músculo principal en color, contorno y fondo liso, y una transición con pausas.
- **Pendiente propuesto** (de la misma investigación): generar también un video corto en bucle por ejercicio y completar las fases de técnica de los 136 ejercicios que faltan.
- **Pruebas:**

  | Prueba | Correctas |
  |---|---|
  | Navegación | 464 |
  | Hoy | 48 |
  | Gestión | 31 |
  | Gimnasio | 72 |
  | Entrenar | 21 |
  | Comer | 14 |
  | Progreso | 21 |
  | Recetas | 26 |
  | Alimentos | 17 |
  | Artículos | 13 |
  | Guías | 23 |
  | IA | 19 |

  - Todas sin fallas.
  - Ilustraciones dio 44 correctas en tres repeticiones seguidas. Falló una vez, sin repetirse, al correr detrás de las demás: un clic que no esperó a que el visor 3D se acomodara. Queda anotado como prueba intermitente.

## 13 de diciembre de 2026 (madrugada): versión 2.97.0, páginas con mucho texto más visuales
Siguiente paso de la tarea programada: pulir las páginas con más texto con el estilo 2.96.0.

- **Recetas:** tarjetas con ilustración por tiempo de comida, calorías grandes y una barra de proteína, carbohidratos y grasa; primero 36 recetas y un botón para ver todas. Antes era la página más cargada (9,314 palabras y casi 28 mil px de alto).
- **Alimentos:** calorías, barra de macros y porción principal; el detalle se abre al tocar (o solo, al buscar). Filtros en una fila.
- **Artículos:** resúmenes de dos líneas, búsqueda en una fila y carrusel más bajo.
- **Promedio de palabras visibles por página:** de 651 a 486.
- **Dieta y Diario** se ven compactas: su conteo alto viene de las listas de alimentos de los selectores, no del texto en pantalla.
- **Pruebas:** recetas 26, alimentos 17, artículos 13, comer 14 y navegación 457, todas correctas.

## 13 de diciembre de 2026 (noche, 4): versión 2.96.0, rediseño aprobado y aplicado a toda la app
El dueño aprobó el prototipo y pidió terminar todos los módulos con marcos, pestañas y ventanas bien diseñados.

- **Computadora:**
  - barra lateral translúcida con cada sección en su color y todos sus submódulos a la vista (sin menú «Más»);
  - abajo de la barra: Registrar, tema, Yo y notificaciones;
  - vistas para profesionales y un bloque de Administración con sus 10 páginas.
- **Tableta y celular:** las barras de arriba y de abajo, ahora de vidrio; en tableta las pestañas son más compactas para que no se corten.
- **Tema claro, oscuro o automático:** en la barra lateral, Ajustes y Yo.
- **Inicio:**
  - modelo anatómico de FitBase según el sexo del sondeo, con los músculos de la sesión del día;
  - anillos de entrenamiento (sesiones de la semana), comida, agua y sueño, más el porcentaje del día.
- **Transiciones suaves entre páginas** y entrada escalonada de tarjetas, solo con opacidad y posición (60 cuadros por segundo).
- **Revisión visual de todas las páginas:**
  - 60 del cliente en computadora (tema claro) y en celular (tema oscuro), 12 del profesional, 10 de administración y 7 de gimnasio;
  - se corrigieron los filtros de Zen, Calentamiento y Artículos, la tarjeta «Entrenamiento de hoy», el contraste de los botones grises de Yo y los de color en el tema oscuro.
- **Prueba de navegación:** 457 correctas y 0 fallas.

## 13 de diciembre de 2026 (noche, 3): purga de versiones y nueva dirección de diseño
**Purga:**
- El repositorio tenía 93 paquetes zip en `versiones/` (620 MB). Se retiraron todos menos el más reciente (2.95.0).
- Las computadoras con FitBase no se ven afectadas: `version.json` apunta solo al paquete nuevo y a los programas de `binarios/`.
- Las versiones pasadas siguen en el historial de git; no se borró historia.
- Desde ahora, al publicar una versión nueva se retira la anterior. La regla quedó en `CLAUDE.md`.

**Diseño:**
- El dueño no aprobó ninguna de las 5 propuestas ni la 5B.
- Pidió que la página se inspire en el macOS más reciente, en Apple Health y en otras apps de Apple, con transiciones suaves a 60 cuadros por segundo y los marcos de cada módulo bien ordenados.
- Se prepara un prototipo navegable con diseño propio, sin copiar íconos, logotipos ni pantallas de Apple, para que lo apruebe antes de aplicarlo.
- El dueño pidió además usar al inicio el modelo anatómico del mapa muscular (hombre o mujer según el sexo del cliente).
- **Prototipo entregado:**
  - Barra lateral translúcida en computadora y barra de pestañas en celular.
  - Al inicio, el modelo anatómico real de FitBase con los músculos de la sesión del día en naranja, rodeado de anillos de entrenamiento, comida, agua y sueño.
  - Tarjetas de resumen en los 8 módulos.
  - Animaciones solo de opacidad y posición, para mantener 60 cuadros por segundo; se apagan si el sistema pide reducir el movimiento.
  - Espera la aprobación del dueño antes de aplicarlo a la app.

## 13 de diciembre de 2026 (noche, 2): propuesta 5B minimalista
- El dueño eligió la propuesta 5 (cuerpo al centro) como la más cercana y pidió algo más minimalista y visual, con un inicio que se entienda de entrada.
- Se hizo la 5B:
  - una silueta al centro con cuatro anillos delgados (entrenar, comer, agua y sueño);
  - cuatro datos grandes alrededor y una sola acción principal;
  - en computadora y celular, en modo oscuro y claro, además de los 8 módulos.

## 13 de diciembre de 2026 (noche): 5 propuestas de rediseño en bocetos, esperando aprobación
El dueño pidió menos texto y más imágenes: comida, vasos de agua y otros datos dibujados. También pidió un color fácil de recordar para cada módulo y submódulo, y 5 propuestas en bocetos que abarquen toda la página, en computadora y en celular, con ilustraciones muy detalladas.

Entregado (lienzo de diseño privado del dueño):
- **Propuesta 1 · Anillos (oscuro):** cada módulo abre con un anillo o dibujo grande y dos datos.
- **Propuesta 2 · Tarjetas ilustradas (claro):** una tarjeta grande con dibujo sobre el color suave del módulo y tres tarjetas chicas.
- **Propuesta 3 · Línea del día:** lo hecho, lo de ahora (en grande) y lo que sigue, en una línea.
- **Propuesta 4 · Mosaico:** bloques de distintos tamaños; el principal va lleno de color.
- **Propuesta 5 · Cuerpo al centro:** el dibujo principal al centro, rodeado de datos.
- **Colores por módulo y submódulo:**

  | Módulo | Color |
  |---|---|
  | Hoy | azul #2563EB |
  | Entrenar | naranja #EA580C |
  | Comer | verde #16A34A |
  | Progreso | morado #9333EA |
  | Yo | gris pizarra #64748B |
  | Clientes | turquesa #0D9488 |
  | Gimnasio | ámbar #D97706 |
  | Administración | carmesí #BE123C |

  - Los submódulos usan cuatro tonos del color de su módulo.
  - Colores de apoyo: agua, sueño, proteína, carbohidratos, grasas y alerta.

Cada propuesta muestra los 8 módulos en computadora y en celular. Las ilustraciones son un componente reutilizable: anillo, vasos con agua, botella, plato con comida, receta, luna, pesa, cuerpo, barras, línea, lista, dinero, tabla, trofeo y escudo. Las cifras son datos de ejemplo.

Siguiente paso:
1. El dueño elige una propuesta (o una mezcla).
2. Se aplica a FitBase por etapas, empezando por las páginas con más texto: Recetas, Dieta, Alimentos, Artículos y Diario.
3. Cada etapa pasa el diagnóstico y la prueba de actualización.

## 13 de diciembre de 2026 (tarde): pedido del dueño sobre diseño, roles, nutriólogos y animación 3D
El dueño señaló que las pestañas se cortaban (por ejemplo, «Feedback de clie…» en el modo profesional) y pidió cuatro cosas:
- distribuir mejor cada módulo, con colores característicos por sección y por sus subventanas;
- mejorar la animación 3D, estudiando cómo se realiza cada ejercicio;
- herramientas para nutriólogos que atiendan a más de 300 personas;
- unificar la app para cliente, entrenador, dueño y un administrador con todo desbloqueado gratis.

Plan por etapas:
1. 2.92.0: navegación y colores.
2. Roles unificados.
3. Herramientas para muchos clientes.
4. Animación 3D.

### Versión 2.95.0: animación 3D por fases (técnica más realista)
- **Qué cambió en el motor:**
  - Antes, cada ejercicio iba en línea recta entre dos posiciones (inicio y final). Eso se veía robótico: todas las articulaciones llegaban a la vez.
  - Ahora un ejercicio puede tener varias fases (fotogramas clave) unidas con una curva suave (Hermite). El movimiento no se detiene en las fases intermedias; solo se detiene al inicio, en el punto de giro y donde hay pausa.
  - Cada fase tiene su tiempo: la bajada (excéntrica) es más lenta que la subida, con pausas cortas abajo o arriba según el ejercicio.
  - El mismo dato del punto final (`pico`) lo usan la animación, las ilustraciones con contorno y las anatómicas.
- **14 ejercicios principales con sus fases**, según criterios técnicos consultados:
  - **sentadilla (barra atrás y frontal):** cadera y rodillas se flexionan a la vez, el tronco se inclina más con la barra atrás que con la frontal, y la subida va con el pecho arriba;
  - **peso muerto:** al subir, cadera y hombros juntos hasta pasar la rodilla y luego termina la cadera; al bajar, primero la cadera atrás;
  - **peso muerto rumano:** bisagra con rodillas casi fijas;
  - **press de banca:** baja controlada al pecho bajo y sube en «J» hacia los hombros, con pausa breve en el pecho;
  - **press militar:** sube rápido junto a la cara y baja más lento;
  - **remo y jalón:** tirar y apretar arriba, bajar controlado;
  - **dominada:** primero bajan las escápulas y luego se flexionan los codos hasta la barbilla sobre la barra;
  - **curl:** codo fijo, sube en ~1 s y baja en ~2 s;
  - **también:** elevación lateral, zancada, lagartija y hip thrust (pausa de 0.5 s arriba).
- **Fuentes consultadas.** No se pueden ver videos de YouTube desde aquí, así que se usaron descripciones técnicas escritas:
  - revisiones biomecánicas de la sentadilla: barra alta frente a baja (PubMed 28570490) y cinemática y cinética (PubMed 20182386);
  - trayectoria de la barra en press de banca: Stronger by Science y el estudio clásico de cinemática (PubMed 6493018);
  - guías técnicas del peso muerto: barra sobre el medio del pie, cadera y hombros juntos.
  - Algunas fuentes son de entrenadores y no estudios controlados; se usaron solo los criterios en los que coinciden.
- **Ilustraciones:** el inicio y el final no cambian (son las mismas posiciones), así que las imágenes siguen iguales. Se comprobó regenerando algunas: idénticas, salvo ruido de compresión (3 píxeles).
- **Pruebas:**
  - Ilustraciones: 44 de 44, con la comprobación nueva de que la animación por fases avanza sin errores.
  - Navegación: 417. Entrenar: 21.
  - Se grabaron cuadros de la sentadilla, el press de banca y la dominada en vivo.
- **Lo que sigue:** pasar a fases los demás ejercicios (hoy 14 de 150 las tienen; el resto sigue con 2 posiciones y su tempo).

### Versión 2.94.0: herramientas para atender a más de 300 clientes
- **Por qué:** el panel de tarjetas calcula el score de cada cliente con varias consultas y dibuja una tarjeta por persona. Con cientos de clientes se vuelve lento y difícil de recorrer, así que se agregó una página nueva sin quitar las tarjetas.
- **Gestión de clientes** (Profesional · Clientes, segunda pestaña):
  - Una tabla compacta que sale de una sola consulta, con búsqueda por nombre, correo o etiqueta, orden y 50 clientes por página.
  - **Filtros rápidos con conteo:** necesitan atención, sin registrar 3+ días, sin evaluación, nuevos (30 días), constantes, en pausa y sin etiqueta.
  - **Cola de atención por prioridad:**
    - alta: sin evaluación, sin registros o 7+ días sin registrar;
    - media: 3–6 días;
    - baja: poca constancia o cliente nuevo.
    - Las pausas y los clientes marcados como atendidos no cuentan.
  - **Etiquetas para agrupar**, por ejemplo por empresa, grupo, horario o condición, con filtro por etiqueta.
  - **Acciones en bloque**, para los marcados o para todos los del filtro:
    - enviar un mensaje (llega a las notificaciones de cada cliente);
    - agregar o quitar una etiqueta;
    - marcar como atendido por 3–30 días;
    - volver a la cola.
    - Pide confirmación con más de 20 personas.
  - **Exportar a Excel (CSV)** la lista filtrada.
  - En el celular, la tabla se ve como tarjetas.
- **Invitar por lista:**
  - se pega una lista (nombre y teléfono o correo, hasta 500) y se crea una invitación personal por renglón, con su enlace de WhatsApp y un botón para copiar todos;
  - la etiqueta del grupo se aplica sola cuando la persona se registra;
  - FitBase no envía mensajes por su cuenta.
- **Datos:** tablas nuevas `coach_etiquetas` y `coach_atencion`, e índice de `usuarios.coach_id`. No se borra nada del cliente.
- **Pruebas:**
  - Gestión (nueva, `qa/prueba_gestion.js`, con 355 clientes simulados): 31 de 31. Cubre:
    - rendimiento menor a 2.5 s, páginas y orden por prioridad;
    - búsqueda y filtros;
    - las pausas fuera de la cola;
    - etiquetas, mensaje a todo el filtro, marcar atendido y quitar etiqueta;
    - CSV;
    - invitar por lista;
    - que no se pueda etiquetar a quien no es su cliente y que un cliente no entre;
    - celular.
  - Diagnóstico: 30 pruebas, 0 fallas.
  - Navegación: 417. Gimnasio: 72.

### Versión 2.93.0: roles unificados y administrador con todo desbloqueado
- **Un solo selector de vista** arriba, en lugar del botón «Profesional/Lo mío» y del ícono de administración. Cada vista tiene su color y una descripción:

  | Vista | Contenido | Color |
  |---|---|---|
  | Mi cuenta | entrenamiento, comidas y progreso | morado |
  | Clientes | clientes, equipo, marca y contenido | verde azulado |
  | Gimnasio | socios, recepción, tienda y finanzas | ámbar |
  | Administración | usuarios, planes, legal y actualizaciones | rojo |

  Cada persona ve solo las vistas que le corresponden: un cliente no ve el selector; un dueño de gimnasio ve Mi cuenta y Gimnasio; un entrenador ve Mi cuenta y Clientes; el administrador ve las cuatro.
- **El administrador tiene todo gratis:** ya tenía el plan «todo desbloqueado», pero 27 revisiones del código exigían literalmente el rol «entrenador» y lo rechazaban. Ahora una sola regla (`esEntrenador`) lo reconoce como profesional en:
  - clientes, actividad en vivo e invitaciones (con su propio código, que se crea solo);
  - equipo, feedback, retos, logros y premios;
  - marca y estudio de contenido;
  - agenda, dietas de clientes, videos de ejercicios, fotos y reportes PDF.
- **Alta del gimnasio:** quien tiene vista profesional abre la página para dar de alta su gimnasio dentro de la vista Gimnasio, con su color. Ya no aparece dentro de «Yo».
- **Pruebas:**
  - Navegación: 413 de 413. Las nuevas cubren las 4 vistas, el cambio entre ellas con su color, 8 páginas profesionales abiertas por el administrador y un administrador que no es entrenador, con su código para invitar.
  - Diagnóstico: 30 pruebas, 0 fallas.
  - Gimnasio: 72. Reglas: 23. IA: 19. Comer: 14. Progreso: 21. Entrenar: 21. Hoy: 48. Recetas: 26. Ilustraciones: 43.

### Versión 2.92.0: navegación sin cortes y un color por sección
- **Pestañas que caben:**
  - cada sección muestra sus 6 opciones más usadas y el resto va en un menú «Más»; la pestaña abierta siempre queda a la vista;
  - antes había hasta 19 pestañas en una fila y se cortaban;
  - se reordenaron por uso, por ejemplo en Comer: Mi plan, Registrar comida, Diario, Menú semanal, Recetas y Tabla de alimentos.
- **Color característico por sección**, en modo claro y oscuro:

  | Sección | Color |
  |---|---|
  | Hoy | azul |
  | Entrenar | naranja |
  | Comer | verde |
  | Progreso | morado |
  | Yo | gris pizarra |
  | Profesional · Clientes | verde azulado |
  | Profesional · Gimnasio | ámbar |

  El color se ve en:
  - la franja superior;
  - el ícono de cada sección;
  - la sección y la pestaña activas;
  - el fondo de la barra de pestañas;
  - el menú «Más»;
  - la barra de abajo en el celular.
- **Ruta «Sección › página»** arriba de cada título (por ejemplo, «COMER › Mi plan»), con el color y el ícono de la sección. Las pestañas también llevan ícono.
- **Modo profesional en dos áreas:** «Clientes» (entrenador o nutriólogo) y «Gimnasio» (dueño o recepción), con un selector para quien tiene las dos. Cada una muestra solo sus pestañas.
- **Pruebas:**
  - Navegación: 390 de 390 (39 comprobaciones nuevas: color por sección, que las pestañas quepan a 1440 px, el menú «Más», la ruta y el cierre al tocar fuera).
  - Gimnasio: 72. Hoy: 48.

## 13 de diciembre de 2026

### Versión 2.91.0: los 150 ejercicios ya tienen animación e ilustraciones
- **Qué incluye:** los 12 ejercicios que no tenían animación 3D ni ilustraciones ya las tienen:
  - encogimientos con mancuernas, curl de muñeca, levantamiento turco, giro ruso con balón;
  - halo con disco, pinza con discos, burpees, patada lateral acostado (pilates);
  - rodillo de espuma en cuádriceps y en espalda alta, pelota de masaje en glúteo y respiración diafragmática.
- **Cada uno tiene:**
  - animación en el visor 3D de la ficha;
  - ilustración con contorno (hombre y mujer, inicio y final);
  - ilustración anatómica (inicio y final).
- **Movimientos nuevos del motor 3D**, en el visor (`visor3d.js`) y en el generador anatómico (`scripts/anatomia/pagina.js`):
  - giro del tronco;
  - flexión de muñeca;
  - elevación de hombros (en el modelo anatómico, con la clavícula);
  - giro lateral del cuerpo (acostado de lado).
- **Accesorios nuevos:**
  - pesa rusa en una sola mano;
  - discos tomados de pinza;
  - rodillo de espuma y pelota de masaje que se colocan solos bajo el muslo, la espalda alta o el glúteo.
- **Revisión visual:** se revisaron las 72 imágenes y se ajustaron:
  - los encogimientos, para que la elevación se note;
  - el curl de muñeca, con los antebrazos apoyados en los muslos;
  - el giro ruso, con las manos juntas sosteniendo el balón.
  - La animación en vivo se probó en la ficha de 4 ejercicios nuevos, sin errores.
- **Pruebas:**
  - Ilustraciones: 43 de 43, con la nueva comprobación «todos los ejercicios tienen animación».
  - Diagnóstico: 30 pruebas, 0 fallas.
  - Navegación: 351. Entrenar: 21. Hoy: 48.

### Revisión de los 8 ingredientes de recetas que no coincidían con la base (pendiente de la 2.89.0)
Se consultó la base FoodData Central de USDA (SR Legacy) por su API pública. Resultado: **no hay errores**, sino variantes distintas del mismo alimento.

- **Coinciden exactamente con un registro de USDA:**

  | Ingrediente | Recetas | Base de alimentos |
  |---|---|---|
  | Arroz integral cocido | USDA FDC 169704 (grano largo) | otra variedad de arroz integral |
  | Chayote cocido | USDA FDC 170403 (cocido sin sal) | USDA FDC 169344 (con sal) |
  | Elote desgranado | USDA FDC 169998 (crudo) | USDA FDC 169999 (cocido); diferencia de ~10 % |

- **Chile poblano:** las recetas usan el chile verde picante de USDA (40 kcal por 100 g); la base, un valor de tablas mexicanas (25 kcal). Se usa en cantidades pequeñas, así que el efecto en una receta es de unas pocas kcal.
- **Productos que cambian según la marca** (jamón de pavo, queso panela, salsa verde y tostada horneada): no tienen un valor único de referencia. Se dejan como están y se recomienda revisar la etiqueta. Esta advertencia ya aparece en los tips de las recetas.
- **Decisión:** no se cambian los valores de las 312 recetas anteriores, porque son datos reales y cambiarlos movería sus macros sin necesidad. Las recetas nuevas (desde la 2.89.0) usan siempre el alimento exacto de la base.

### Versión 2.90.0: 20 artículos nuevos con evidencia verificada (contenido #52)
- **Qué incluye:** 20 artículos de investigación; el total sube de 260 a 280. Van en las categorías que tenían menos:

  | Categoría | Antes | Ahora |
  |---|---|---|
  | Nutrición | 12 | 16 |
  | Pérdida de grasa | 7 | 12 |
  | Recuperación y sueño | 7 | 11 |
  | Mujeres y etapas de vida | 6 | 10 |

  Además hay uno nuevo en Ganar músculo y dos en Salud y movimiento.
- **Temas:**
  - fibra;
  - ultraprocesados;
  - huevo y colesterol (aviso de la Asociación Americana del Corazón);
  - soya y testosterona (41 estudios);
  - proteína vegetal frente a animal;
  - café;
  - proteína alta en déficit;
  - desayuno y peso;
  - ritmo de pérdida de peso;
  - pausas de dieta (estudio MATADOR);
  - NEAT;
  - pausas activas para la glucosa;
  - sueño y rendimiento;
  - alcohol y recuperación;
  - proteína antes de dormir;
  - rodillo de espuma;
  - ciclo menstrual;
  - anticonceptivos;
  - posparto (ACOG 804);
  - pesas en la menopausia.
- **Cómo se verificó:**
  - Las 22 referencias se comprobaron en PubMed: título, primer autor, revista, año y DOI o PMC.
  - Las cifras de cada artículo salen del resumen oficial del estudio, que se leyó completo. Así se corrigieron detalles antes de publicar, por ejemplo la dosis real del estudio de proteína antes de dormir y la cantidad de alcohol del estudio de recuperación.
  - Se señalan los límites de cada estudio: tamaño pequeño, solo hombres, evidencia de calidad baja.
- **Pruebas:**
  - Artículos (nueva, `qa/prueba_articulos.js`): 13 de 13.
  - Diagnóstico: 30 pruebas, 0 fallas.
  - Navegación: 351. Recetas: 26.

### Versión 2.89.0: 41 recetas de proteína vegetal y con huevo (contenido #52)
- **Qué incluye:** 41 recetas nuevas; el total sube de 312 a 353.
  - 24 veganas con proteína vegetal: tempeh, tofu, edamame, soya texturizada, frijol de soya, lenteja, garbanzo, alubia, cáñamo y pepitas.
  - 17 con huevo.
  - Por tipo: desayuno, comida, cena, colación y post-entreno.
  - Cada una trae medida casera, pasos y consejos con evidencia (seguridad de los alimentos, cómo combinar proteínas, absorción de hierro, sodio).
- **Sin inventar valores:**
  - Cada ingrediente usa el nombre exacto de un alimento de la base de FitBase, y sus macros por 100 g se toman de ahí (USDA FoodData Central).
  - El script `scripts/recetas/construir_g.py` calcula los macros y las etiquetas. Se detiene si un ingrediente no existe en la base, si un nombre tiene dos valores distintos o si una etiqueta no corresponde.
  - Las etiquetas «vegana», «sin gluten», «alta proteína» y «alta fibra» salen de las mismas reglas de alergias y dietas que usa la app.
- **Correcciones encontradas al hacerlas:**
  - **Tofu firme:** la base decía 15.6 g de proteína y 8.0 g de grasa. Se comprobó con la API de USDA (FDC 172475) y se corrigió a 17.3 g de proteína, 2.8 g de carbohidratos y 8.7 g de grasa.
  - **Alérgenos:**
    - la harina de garbanzo y el tahini (pasta de ajonjolí) ya no se marcan con gluten;
    - la salsa de soya sí se marca con gluten, porque lleva trigo;
    - el tempeh y el edamame cuentan como leguminosas en la dieta paleo;
    - las hojas de amaranto (quintonil) ya no cuentan como cereal.
    - Se corrigió en Python (`restricciones.py`) y en Go (`nutricion_base.go`).
  - **Ids del diario:** los ingredientes de recetas que no estaban en los primeros archivos se agregaban a la lista ordenada de alimentos, y con ingredientes nuevos eso habría recorrido los ids que guarda el diario. Ahora los ingredientes tomados de la base no se duplican.
    - Se comprobó que los 2,504 alimentos conservan el mismo id que en la 2.88.0; el único cambio es el tofu.
- **Pendiente de revisar:** otros 8 ingredientes de las recetas anteriores tienen valores algo distintos a los de la base (arroz integral cocido, chayote, chile poblano, elote desgranado, jamón de pavo, queso panela, salsa verde y tostada horneada). No se cambiaron sin verificar contra USDA; las recetas nuevas no los usan.
- **Pruebas:**
  - Recetas (nueva, `qa/prueba_recetas.js`): 26 de 26.
  - Diagnóstico: 30 pruebas, 0 fallas.
  - Navegación: 351. Hoy: 48. Progreso: 21. Alimentos: 17. Comer: 14. Reglas: 23. IA: 19.

### Versión 2.88.0: ilustraciones anatómicas de los ejercicios (pedido del dueño)
- **Qué pidió el dueño:** buscar en internet modelos o renders 3D, mostrar cómo se hace bien cada ejercicio y lograr un estilo parecido a las imágenes de IronFit (figura translúcida con los músculos trabajados resaltados), sin copiar su forma y sin la lista de músculos en una columna lateral.
- **Búsqueda (resultado):**
  - Solo un modelo cumple las tres condiciones (anatomía muscular completa, esqueleto articulado para poner poses y licencia que permite usarlo en un producto con pagos): **human-muscle-rig** de Robin Neubauer. Su código tiene licencia MIT y el modelo, CC BY 4.0. Está hecho con BodyParts3D (CC BY 4.0).
  - Descartados:
    - CoachKova, porque es CC BY-SA y obligaría a compartir con la misma licencia;
    - MoveKit, Gym Animations y Vital Animations, porque son de pago;
    - Mixamo, porque no permite redistribuir los archivos;
    - CMU mocap, porque no tiene levantamientos de gimnasio;
    - SFU y NUS mocap, porque son de uso no comercial.
  - Open-anatomy (Apache/CC BY) se queda como alternativa.
- **Qué se hizo:**
  - Con ese modelo se generaron **276 imágenes**: los 138 ejercicios con animación, en posición inicial y final.
  - Estilo propio de FitBase: figura translúcida azul gris, esqueleto marfil y músculos trabajados en morado (principal intenso y secundario claro), sobre fondo oscuro.
  - Las poses salen de la técnica ya validada en el visor 3D de FitBase, con sus aparatos (barra, mancuernas, poleas, bancos, Smith, TRX, bosu, caminadora, agua).
  - Se revisaron las 7 hojas a ojo y se corrigieron 13 ejercicios cuyo patrón compartido no los representaba bien:
    - sentadillas goblet y con pesa al pecho: manos juntas y codos abajo;
    - puente de glúteo y puente de hombros: en el piso;
    - plancha lateral;
    - lagartija inclinada: manos sobre el banco;
    - hiperextensiones: en su banco a 45°;
    - elevación de talones sentado.
- **En la app:**
  - La ficha de cada ejercicio muestra primero la vista **«Anatomía»**, con un selector **«Anatomía | Figura»** que el dispositivo recuerda. La ilustración con contorno (hombre o mujer) sigue disponible en «Figura».
  - La transición entre inicio y final funciona en las dos vistas. Las miniaturas de la biblioteca y de la sesión usan la vista anatómica.
  - No hay lista lateral de músculos.
- **Licencia:**
  - El crédito obligatorio (CC BY) aparece al pie de cada ilustración y en la nueva página **«Créditos y licencias»** (`/creditos`), enlazada en el pie de página público, en «Yo» y en el centro de privacidad. También queda en `static/ilustraciones/anat/CREDITOS.txt`.
  - El modelo 3D no se incluye en FitBase: solo las imágenes (3.6 MB).
- **Pruebas:**
  - Diagnóstico: 30 pruebas, 0 fallas.
  - Ilustraciones: 43 de 43, incluye las comprobaciones nuevas de la vista anatómica, el selector, la memoria de la elección y los créditos.
  - Navegación: 351. Hoy: 48. Entrenar: 21. Gimnasio: 72.
- **Pendiente opcional:** mostrar la silueta de la posición inicial en la imagen final; ilustrar los 12 ejercicios que aún no tienen animación.

## 12 de diciembre de 2026

### Versión 2.87.0 publicada: módulo para dueños de gimnasios (pedido del dueño)
- **Qué incluye:**
  - Socios y membresías: cobro, renovación sin perder días, congelar, cancelar con reembolso, paquetes de visitas e inscripción.
  - Recepción: entrada con código y pases de visita.
  - Tienda con inventario: ventas, compras de mercancía y cancelaciones.
  - Finanzas: gastos por categoría, utilidad, margen, periodos y exportación a Excel.
  - Corte de caja y tablero con ingreso recurrente y avisos por WhatsApp.
  - Rol de **Recepción** para el personal, que no ve el dinero.
- **Diseño:**
  - Nada se borra: todo se anula con motivo.
  - Los montos se guardan en centavos.
  - Cada consulta se limita al gimnasio que corresponde.
- **Pruebas:**
  - Gimnasio: 72/72 (dueño, recepción, montos verificados en la base, seguridad y celular).
  - Diagnóstico: 30/30.
  - Las demás pruebas de la web: sin fallas.
  - Actualización desde la 2.86.1: aprobada.
  - Actualizador: 33/33.
- **Ilustraciones de ejercicios tipo IronFit:**
  - Se encontró un modelo anatómico abierto que encaja: **human-muscle-rig** (CC BY 4.0, basado en BodyParts3D, también CC BY 4.0). Tiene 261 músculos, huesos y tendones, se posa por ángulos de cada articulación, permite resaltar músculos y tiene modo rayos X (figura translúcida), como la vista de IronFit.
  - Para usarlo hay que construir el modelo con su propio proceso (Blender como librería de Python). Esa ejecución de código externo quedó **pendiente de la aprobación del dueño**.
  - Otras opciones revisadas:
    - CoachKova Motion: CC BY-SA, obligaría a compartir con la misma licencia.
    - MoveKit, Gym Animations y Vital Animations: de pago.
    - Mixamo: no permite redistribuir los archivos.
    - Base de captura de movimiento de CMU: sin los ejercicios de gimnasio.

### Decisión del dueño (12 de diciembre de 2026)
- **El dominio y los pagos (Stripe) quedan para el final.**
- La prioridad es que el dueño pueda instalar FitBase y probarlo en su computadora (`localhost`). La migración a Go ya está completa desde la 2.75.0.

### Versión 2.86.1 publicada: lista para probar en localhost
- **Prueba de instalación limpia desde GitHub,** igual que la haría el dueño:
  - descarga del ZIP público;
  - instalador sin Python;
  - arranque con el acceso directo;
  - en `http://localhost:5000` abrieron bien 421 páginas (cliente, entrenador y celular), sin errores de JavaScript;
  - el administrador se creó desde la computadora y Administración y Actualizaciones funcionaron.
- **Mejora encontrada en esa prueba:** una instalación nueva ya trae configurado el repositorio de actualizaciones. Antes había que escribirlo a mano.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Pruebas de la web: todas sin fallas.
  - Actualización desde la 2.86.0: aprobada.
  - Actualizador: 33/33.

### Versión 2.86.0 publicada: alimentos, segunda parte
- **397 alimentos más.** Con estos, los nuevos de la USDA suman 1,007 y se cumple la meta de más de 1,000. La base queda en 2,504.
- **Lo que se agregó:** enlatados, embutidos, platillos mexicanos y latinos, verduras cocidas, caldos, panadería, botanas, bebidas y carnes como borrego, cabrito y venado.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Pruebas de la web: todas sin fallas.
  - Alimentos: 17/17.
  - Actualización desde la 2.85.0: aprobada.
  - Actualizador: 33/33.
- **Sigue:**
  - Prueba de instalación limpia desde GitHub en `localhost`.
  - Recetas y artículos.

### Versión 2.85.0 publicada: 610 alimentos nuevos (contenido, primera parte)
- **Fuente:** USDA FoodData Central, SR Legacy. Es de dominio público, y cada alimento lleva su número FDC.
- **No se inventó ningún valor nutrimental.**
  - Los nombres están traducidos y revisados a mano.
  - Las porciones son las de la USDA.
  - El grupo SMAE lo asigna FitBase con reglas explícitas, y así se indica en cada ficha.
- **La base pasa de 1,497 a 2,107 alimentos.** Los ids anteriores no cambian, así que los diarios y las dietas guardadas quedan iguales.
- **Se omitieron:**
  - 55 que ya existían;
  - 3 casi repetidos;
  - 11 sin medida casera en la USDA.
- **El proceso se puede repetir** con `scripts/usda/`.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Pruebas de la web: todas sin fallas.
  - Alimentos: 17/17.
  - Actualización desde la 2.84.0: aprobada.
  - Actualizador: 33/33.
- **Sigue el contenido, segunda parte:**
  - unos 400 alimentos más, para llegar a +1000;
  - recetas;
  - artículos con evidencia.

### Versión 2.84.0 publicada: 59 ejercicios más con animación e ilustración
- **138 de 150 ejercicios** tienen animación 3D e ilustración en dos posiciones; antes eran 79.
  - Se agregaron 43 poses nuevas para máquinas, poleas, TRX, bosu, balón, cardio, estiramientos, yoga y pilates.
  - Las posturas en el piso se ven de perfil.
- **Quedan 12 sin animación.** Se documentan como pendientes, sin simular nada. Necesitan que el maniquí 3D pueda:
  - girar el tronco y elevar las escápulas;
  - mover la muñeca;
  - acostarse de lado;
  - encadenar más de dos fases (burpees, levantamiento turco).
  También quedan fuera los de recuperación con rodillo, pelota o respiración.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Pruebas de la web: todas sin fallas (ilustraciones 27/27).
  - Visor 3D en vivo: 138/138 sin errores.
  - Actualización desde la 2.83.0: aprobada.
  - Actualizador: 33/33.
- **Sigue:** contenido continuo (alimentos, recetas y artículos).

### Versión 2.83.0 publicada: R3b, ilustraciones propias en dos posiciones
- **Mejora pedida cumplida:** ilustraciones de ejercicios propias, en dos posiciones (inicio y final) y con transición.
  - Se hicieron con el modelo 3D de FitBase.
  - El estilo es distinto al de IronFit: trazo plano con contorno y el músculo principal en morado.
- **Alcance:**
  - Hay 79 ejercicios ilustrados, con cuerpo de hombre y de mujer: 316 imágenes que pesan 2.4 MB.
  - Aparecen en la ficha del ejercicio, en la sesión de hoy y en la biblioteca.
  - Los otros 71 ejercicios necesitan poses nuevas en el visor. Quedan para otra etapa.
- **Error encontrado y corregido:** el visor 3D de las fichas no cargaba desde el paso a Go.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Navegación: 347/347.
  - Hoy: 48/48.
  - Entrenar: 21/21.
  - Comer: 14/14.
  - Progreso: 21/21.
  - Guías y revisión: 23/23.
  - IA: 19/19.
  - Ilustraciones: 27/27.
  - Actualización desde la 2.82.0: aprobada.
  - Actualizador: 33/33.
- **Con esto quedan hechas las etapas R1 a R6 de la nueva web.**
- **Sigue:**
  - Poses para los 71 ejercicios que faltan.
  - Contenido continuo.
  - Los pendientes del dueño: claves de Claude y Stripe, precios, datos legales, hospedaje con HTTPS y revisión del abogado.

### Versión 2.82.0 publicada: R6c, rutinas y dietas propuestas por la IA
- **Decisión del dueño cumplida:** la IA propone rutinas y dietas desde el sondeo inicial y las reglas profesionales las validan.
  - La IA solo elige ejercicios de la biblioteca y grupos del SMAE.
  - Si la revisión marca errores, la IA tiene un segundo intento con esos errores. Lo que siga con errores no se puede aplicar.
  - La persona ve la propuesta y su revisión antes de aceptarla; queda en el historial del programa.
  - No se envían nombre ni correo.
- **Pendiente del dueño:** la clave de Claude (Administración → IA) para usarlo de verdad. Se probó con un Claude de prueba local, sin simular nada en la app.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Navegación: 347/347.
  - Hoy: 48/48.
  - Entrenar: 21/21.
  - Comer: 14/14.
  - Progreso: 21/21.
  - Guías y revisión: 23/23.
  - IA: 19/19.
  - Actualización desde la 2.81.0: aprobada.
  - Actualizador: 33/33.
- **Sigue:** R3b, ilustraciones propias de ejercicios en dos posiciones con el modelo 3D.

## 8 de diciembre de 2026

### Decisiones del dueño sobre la nueva web («toma la mejor opción tú»)
1. **Las 5 secciones (Hoy, Entrenar, Comer, Progreso y Yo): aprobadas.**
2. **«Profesional» va como modo aparte**, con un interruptor arriba.
   - En el celular no cabe una sexta pestaña.
   - Quien es entrenador también entrena: así cambia entre «lo mío» y «mis clientes» sin mezclar las dos cosas.
3. **Valencia por omisión en adultos** cuando no hay masa magra medida. Si la hay, sigue Cunningham. El profesional puede elegir otra fórmula.
4. **Adecuación con semáforo:** verde de 95 a 105 % (Ascencio), ámbar de 90 a 110 % y rojo fuera de ese rango.

### Versión 2.81.0 publicada: R6a y R6b, guías por nivel y revisión profesional
- **Guías por nivel** (mejora pedida): principiante, intermedio y avanzado.
- **Revisión profesional** de rutinas y dietas con las reglas de los libros. Es la base para validar lo que proponga la IA (decisión del dueño).
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Navegación: 347/347.
  - Hoy: 48/48.
  - Entrenar: 21/21.
  - Comer: 14/14.
  - Progreso: 21/21.
  - Guías y revisión: 23/23.
  - Actualización desde la 2.80.0: aprobada.
  - Actualizador: 33/33.
- **Sigue:**
  - R6c: rutinas y dietas propuestas por la IA desde el sondeo y validadas por estas reglas. Necesita la clave de Claude del dueño para usarse de verdad.
  - R3b: ilustraciones en dos posiciones.

### Versión 2.80.0 publicada: R5, Progreso
- **Pausar un periodo** (mejora pedida): las rachas no se rompen, el entrenador ve el motivo y no recibe avisos de «días sin registrar».
- **Subir una hoja de medidas** (mejora pedida): CSV, Excel o foto (con IA); siempre se revisa antes de guardar.
- **Grasa por cintura (Lean).**
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Navegación: 343/343.
  - Hoy: 48/48.
  - Entrenar: 21/21.
  - Comer: 14/14.
  - Progreso: 21/21.
  - Además, las barras quedan fijas en las transiciones entre páginas y las pruebas ignoran un aviso propio del navegador al navegar muy rápido.
  - Actualización desde la 2.79.0: aprobada.
  - Actualizador: 33/33.
- **Sigue:**
  - R6: guías por nivel e IA de rutinas y dietas validada por las reglas profesionales.
  - R3b: ilustraciones en dos posiciones.

### Versión 2.79.0 publicada: R4, Comer (criterios de los libros)
- Valencia por omisión en adultos sin MLG (decisión del dueño) y FAO/OMS.
- Peso ajustado con obesidad y método del nutriólogo (reposo × factor de actividad).
- Semáforo de adecuación 95–105 / 90–110 (decisión del dueño) y aviso de un tiempo de comida con un solo grupo.
- **Aviso para los usuarios:** las calorías objetivo pueden cambiar un poco por la ecuación nueva.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Navegación: 339/339.
  - Hoy: 48/48.
  - Entrenar: 21/21.
  - Comer: 14/14.
  - Actualización desde la 2.78.0: aprobada.
  - Actualizador: 33/33.

### Versión 2.78.0 publicada: R3, Entrenar
- **Músculo protagonista** (mejora pedida): sus ejercicios van primero y con una serie más, su tope de volumen sube 4 series, y se puede deshacer.
- **Registro de pesos completo** para todos los niveles: tipo de serie y tempo; el calentamiento no cuenta para el tonelaje.
- **Pruebas:**
  - Diagnóstico: 30/30.
  - Navegación: 339/339.
  - Hoy: 48/48.
  - Entrenar: 21/21.
  - Actualización desde la 2.77.0: aprobada.
  - Actualizador: 33/33.
- **Sigue:** R3b, ilustraciones propias en dos posiciones con el modelo 3D. Luego R4 (Comer).

### Versión 2.77.0 publicada: R2, la página Hoy
- Tres tarjetas arriba del inicio: entrenamiento de hoy, comidas de hoy y pendientes (con el mensaje del entrenador). El panel completo sigue abajo.
- **Pruebas:**
  - Diagnóstico de Go: 30/30.
  - Navegación: 339/339.
  - Página Hoy: 48/48.
  - Actualización desde la 2.76.0: aprobada.
  - Actualizador: 33/33.

### Versión 2.76.0 publicada: R1, la navegación nueva
- 5 secciones con pestañas, botón «+», buscador que también es menú, página «Yo» y modo profesional. Sin columna lateral.
- **Pruebas:**
  - Diagnóstico de Go: 30/30.
  - Prueba nueva de la navegación con navegador real: 339/339.
  - Actualización desde la 2.75.0: aprobada.
  - Actualizador en carpeta aislada: 33/33.

### Plan de la reestructuración (una versión por etapa, cada una con diagnóstico, prueba de actualización y GitHub)
- **R1 (2.76.0):** navegación nueva.
  - 5 secciones arriba (computadora) o abajo (celular), con pestañas dentro de cada una.
  - Botón «+» para registrar y buscador que también sirve de menú.
  - Página «Yo» y modo profesional.
  - Sin columna lateral.
- **R2:** página Hoy nueva.
- **R3:** Entrenar: músculo protagonista, registro de pesos completo e ilustraciones en dos posiciones.
- **R4:** Comer: Valencia, método del nutriólogo, peso ajustado, semáforo de adecuación y reparto por tiempos.
- **R5:** Progreso: hoja de medidas, pausar un periodo, grasa por cintura y somatotipo con nombre.
- **R6:** guías por nivel e IA de rutinas y dietas validada por las reglas profesionales.
- **Pruebas:** el comparador con Python queda como referencia de la 2.75.0. Desde R1 las páginas cambian a propósito, así que se prueba con el bot de diagnóstico de Go, la prueba de actualización, la del actualizador y pruebas nuevas de cada etapa.

## 7 de diciembre de 2026

### Versión 2.75.0: termina la migración a Go (etapa 8, 6.ª parte)

| Versión | Qué pasó a Go | Comparador Python ↔ Go |
|---|---|---|
| 2.75.0 | **Un solo programa: Python retirado.** Scripts de inicio e instaladores solo con Go; `crear-admin` en Go | 5929/5929 |

- **FitBase ya es un solo programa.** Se abre sin Python, sin `.venv` y sin instalar componentes en cada arranque.
- **Instalación:** el instalador descarga el programa de la computadora y comprueba su huella SHA-256. Si falla, usa la instalación con Python de antes.
- **Instalaciones que ya existen:** al actualizarse cambian solas a los scripts nuevos. La base de datos no se toca.
- **Recuperar el administrador:** `fitbase-go crear-admin`.
- **Pruebas:**
  - Diagnóstico: 30/30 con el bot de Python y con el de Go.
  - Actualización desde la 2.74.0: aprobada.
  - Actualizador en carpeta aislada: 33/33.
  - Instalador de Linux probado de verdad con la versión publicada: descarga, huella y respaldo cuando la descarga falla.
  - Instalación nueva desde GitHub, ya publicada la 2.75.0: el instalador descargó el programa, no creó `.venv`, FitBase abrió como «servidor Go» y no se encendió ningún proceso de Python.
- **Sin probar en Windows:** el instalador y el script de inicio de Windows se revisaron a mano, pero en este entorno no hay Windows ni PowerShell. Conviene probarlos en una PC con Windows.

### Estudio de los libros del dueño (terminado)
- Se estudiaron los 9 materiales pendientes y se resumieron en `docs/20_CONOCIMIENTO_PROFESIONAL.md` (secciones 5 a 10).
  - Ascencio.
  - *Manual de fórmulas y tablas*.
  - Requerimientos nutricionales.
  - Gasto energético.
  - Billat.
  - Somatotipo.
  - FODMAP.
  - Higiene.
  - Retención USDA.
- *Composición de alimentos* queda solo de consulta.
- Se registraron solo fórmulas con su autor y criterios en palabras propias. No se copiaron textos ni tablas, y los libros no se suben al repositorio.
- **Hallazgos más útiles para FitBase:**
  - **Fórmula de Valencia**, hecha con mexicanos.
  - **Método del nutriólogo** (basal × factor de actividad).
  - **Peso ajustado** para obesidad.
  - **Adecuación de 95 a 105 %** (FitBase usa hoy 90–110 %).
  - Reparto en el día por fracciones, con la alerta de tiempos de comida con un solo grupo.
  - Lógica EAR/RDA/AI/UL para «Qué te falta».
  - Grasa por cintura (Lean).
  - Somatotipo con nombre.
  - Sesiones de VMA de Billat.
  - Factores de retención USDA (de dominio público).
- Las 14 propuestas están en la sección 10. Se incluirán en la reestructuración y servirán de reglas para validar lo que proponga la IA.

### Diseño de la nueva web con sesión (presentado para aprobación)
- Lienzo con 7 pantallas: https://claude.ai/artifact/63tY6NN2xNtpPv6acfT3uG
  - El resumen.
  - En el celular: Hoy, Entrenar, Sesión, Comer y Progreso.
  - Hoy en la computadora.
- **Propuesta:**
  - El menú pasa de 66 opciones en 8 grupos a **5 secciones**: Hoy, Entrenar, Comer, Progreso y Yo, más «Profesional» para entrenadores y nutriólogos.
  - Un botón «+» para registrar cualquier cosa.
  - Pestañas dentro de cada sección y un buscador que también funciona como menú.
  - Sin columna lateral.
- Incluye las mejoras pedidas y lo aprendido de los libros.
- **Decisiones pendientes del dueño:**
  1. Aprobar las 5 secciones y sus nombres.
  2. «Profesional» como sexta pestaña o como modo aparte.
  3. Valencia como ecuación por omisión.
  4. Adecuación de 95–105 % o la actual de 90–110 %.
- No se programa nada hasta la aprobación.

### Lo que sigue
1. ✅ **Estudiar los libros del dueño** (ver arriba).
2. ⏳ **Diseño de la nueva web con sesión** para la aprobación del dueño, antes de programarla (solo en Go), junto con las mejoras pedidas: músculo protagonista, registro de pesos para avanzados, guías por nivel, hoja de medidas, pausar un periodo e ilustraciones propias en dos posiciones.
3. **IA de rutinas y dietas** desde el sondeo, validada por las reglas profesionales.

## 6 de diciembre de 2026

### Decisiones del dueño
- **Primero se termina la migración a Go** (resto de la etapa 7 y la etapa 8, que retira Python). Después viene la **reestructuración total de la web con sesión**: más intuitiva, simple y completa, hecha una sola vez y solo en Go. El diseño se presenta antes para su aprobación.
- **IA:**
  - Se **elimina el chat Coach IA**.
  - Se **mantienen las fotos** de comida (para calcular macros) y de máquinas.
  - **Las rutinas y las dietas sí las puede generar la IA**, a partir del sondeo inicial y siempre ceñidas a criterios profesionales (ver `docs/20_CONOCIMIENTO_PROFESIONAL.md`). Las reglas validan cada propuesta.
- **Mejoras pedidas (después de la migración):**
  - Elegir el músculo protagonista.
  - Registro de pesos completo para avanzados.
  - Guías por nivel.
  - Subir una hoja de medidas.
  - Pausar un periodo (vacaciones, lesión, descanso).
  - Ilustraciones propias de cada ejercicio en dos posiciones (inicio y final), hechas con el modelo 3D de FitBase y con estilo propio.
  - **No** poner la lista de músculos en una columna lateral.
- **Al terminar** se le entrega al dueño la forma de abrir FitBase para revisar los cambios.
- Todos los avances se entregan en español y se anotan en esta bitácora.

### Análisis y estudio
- **Competencia (IronFit):** `docs/19_ANALISIS_COMPETENCIA.md`. Ellos son mejores en el registro rápido de series en el celular, las superseries, la app nativa y en cómo venden. FitBase es más completo en nutrición, entrenadores, gimnasios, relojes, mediciones y la parte legal. Trae una lista para revisar la competencia cada trimestre.
- **Ilustraciones de ejercicios:**
  - Las imágenes de *free-exercise-db* no tienen procedencia clara (su autor lo reconoce) y las de *RepDB* no tienen una licencia clara.
  - Las de *wger* son CC-BY-SA, con atribución.
  - **Decisión:** generar ilustraciones propias con el modelo 3D de FitBase.
- **Libros y documentos del dueño (10 materiales, ~1,700 páginas):** el texto ya se extrajo y el estudio va por capítulos hacia `docs/20_CONOCIMIENTO_PROFESIONAL.md`. No se copian textos ni tablas completas y no se suben al repositorio.
- **Caso real «paciente A»** (dieta de un nutriólogo y dos mesociclos de entrenamiento): analizado en `docs/20_CONOCIMIENTO_PROFESIONAL.md`, sección 2.
  - **Dieta:** Mifflin × 1.4 + 300 kcal = 2,200 kcal. Proteína 2.0 g/kg, grasa 1.0 g/kg e hidratos como resto. 5 tiempos con equivalentes SMAE y ~40 g de proteína por comida principal. 3 menús alternativos y lista de frutas intercambiables.
  - **Entrenamiento:** progresión de 8–15 a 6–10 repeticiones, biseries, trabajo unilateral, prioridad a pierna y glúteo, tempo 3-1, 1–2 repeticiones antes del fallo y sesión de 75 min como máximo.
  - **Lo que FitBase debe mejorar:**
    - Una sola fuente de verdad en los equivalentes.
    - Grasa por g/kg o por %.
    - Superávit en kcal fijas o en ritmo.
    - Proteína editable de 1.6 a 2.2.
    - Cuadro dietosintético por tiempo con la colación de después de entrenar.
    - Mesociclos.
    - Prioridad muscular.
    - Biseries donde convienen.
    - Descanso según el ejercicio.
    - Notas de técnica visibles.

### Versiones publicadas hoy (migración a Go, etapa 7)

Todas pasaron el diagnóstico (30/30), la prueba de actualización y están en GitHub.

| Versión | Qué pasó a Go | Comparador Python ↔ Go |
|---|---|---|
| 2.74.0 | Etapa 8 (5.ª parte): actualizaciones en Go; Python ya no responde ninguna página | 5921/5921 |
| 2.73.0 | Etapa 8 (4.ª parte): Administración → Diagnóstico y el bot de diagnóstico en Go | 5900/5900 |
| 2.72.0 | Etapa 8 (3.ª parte): los últimos casos raros; Go ya no delega ninguna página de la app | 5888/5888 |
| 2.71.0 | Etapa 8 (2.ª parte): pagos con tarjeta y OXXO (Stripe) en Go, probados con un Stripe falso | 5724/5724 |
| 2.70.0 | Etapa 8 (1.ª parte): el arranque de la base, los datos de demostración y la biblioteca en Go | 5646/5646 |
| 2.69.0 | El logo de la marca y sus colores (como Pillow); **fin de la etapa 7** | 5550/5550 |
| 2.68.0 | Administración → Idiomas (traducción con IA) y código de barras desde una foto | 5524/5524 |
| 2.67.0 | **Se eliminó el chat Coach IA** (decisión del dueño); Administración → IA en Go | 5480/5480 |
| 2.66.0 | Comida por foto, alimentos no reconocidos con IA, máquina por foto; análisis de competencia | 5513/5513 |
| 2.65.0 | Coach IA con el SDK oficial de Anthropic (se eliminará por decisión del dueño) | 5461/5461 |
| 2.64.0 | Libros de Excel en la importación; **toda la importación de archivos ya corre en Go** | 5398/5398 |
| 2.63.0 | Hojas CSV en la importación (detección de separador como Python) | 5390/5390 |
| 2.62.0 | Importar Apple Salud, Google Fit, GPX y TCX | 5379/5379 |
| 2.61.0 | Subir el video de técnica de los ejercicios | 5351/5351 |
| 2.60.0 | Invitar clientes con código QR; código de barras y captura de productos (Open Food Facts) | 5325/5325 |

**Hallazgos y correcciones del día:**
- **Diagnóstico:** importaba la base antes de apuntar a la copia de prueba y podía escribir en una base real. Se corrigió.
- **Pruebas:** se corrigieron varios fallos de las propias pruebas, que no eran de la app.
- **Ficha del ejercicio:** ante un `enlaces.json` dañado, Go ahora responde igual que Python.

### Cierre de la etapa 7 (7 de diciembre de 2026)

**Lo que se hizo:** todo lo que dependía de librerías especiales de Python ya corre en Go.
- Invitaciones con QR y productos por código de barras (Open Food Facts).
- Videos de técnica.
- Importación de Apple Salud, Google Fit, GPX, TCX, CSV y Excel.
- Fotos de comida y de máquinas con IA.
- Administración → IA.
- Traducción con IA.
- Código de barras desde una foto.
- Logo de la marca.

**Por decisión del dueño, se eliminó el chat Coach IA.**

**Cómo se verificó:** cada versión se comparó con Python en más de 5,500 casos, con servidores falsos de Claude y Open Food Facts para no usar servicios reales. Las únicas diferencias aceptadas son los píxeles de un logo en JPEG (imperceptibles).

**Lo que sigue: etapa 8.** Llevar a Go lo último que responde Python:
- Actualizaciones.
- Diagnóstico.
- Stripe: se probará con un Stripe falso, porque faltan las claves del dueño.
- Migraciones de la base y siembra de la biblioteca.

Después se entrega un solo programa y se retira Python.

### Lo que sigue
1. ✅ **2.67.0 publicada:** sin chat Coach IA y Administración → IA en Go.
2. ✅ **2.68.0 publicada:** traducción con IA en Idiomas y lectura del código de barras desde una foto, ya en Go.
3. ✅ **2.69.0 publicada: termina la etapa 7.** El logo de la marca y sus colores ya los procesa Go.
4. ✅ **2.70.0 (etapa 8, 1.ª parte):** el arranque de la base (tablas, migraciones, datos de demostración, retos y biblioteca) ya lo hace Go.
5. ✅ **2.71.0 (etapa 8, 2.ª parte):** pagos con Stripe en Go (probados con un Stripe falso; faltan las claves reales del dueño para cobrar).
6. ✅ **2.72.0 (etapa 8, 3.ª parte):** los últimos casos raros; Go ya no delega ninguna página de la app.
7. ✅ **2.73.0 (etapa 8, 4.ª parte):** Diagnóstico y su bot en Go (mismas 30 pruebas, en la mitad del tiempo).
8. ✅ **2.74.0 (etapa 8, 5.ª parte):** actualizaciones en Go. Además se corrigió que Go no creaba la clave de sesiones en una instalación nueva.
9. ✅ **2.75.0 (etapa 8, 6.ª parte):** un solo programa y Python retirado (ver 7 de diciembre). Los scripts de inicio arrancan solo Go y la instalación ya no necesita Python; su código se conserva en el paquete para las computadoras con versiones viejas.
10. **En paralelo:** estudio de los libros del dueño y diseño de la nueva web para su aprobación.
11. **Después de la etapa 8:** reestructuración de la web e IA de rutinas y dietas con reglas profesionales.

### Pendiente legal
- El aviso de privacidad y el consentimiento «ia» aún mencionan el Coach IA: actualizarlos en la próxima revisión del abogado.

### Pendientes del dueño (no se simulan)
- Precios.
- Datos legales.
- Hosting con HTTPS para abrir FitBase desde internet.
- Servidor TURN para videollamadas.
- Claves de Meta y TikTok.
- Claves OAuth de Strava, Garmin, Fitbit y Google.
- Cuentas de desarrollador para App Store y Google Play (si se decide la app nativa).
