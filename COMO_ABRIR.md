# Cómo abrir FitBase en tu computadora

FitBase es un solo programa que se instala en tu computadora y se abre en el navegador. No necesitas saber programar ni instalar Python.

## 1. Descarga

1. Entra a la carpeta **versiones** del repositorio: https://github.com/EGOArrogant/Fitbase/tree/main/versiones
2. Abre el archivo `fitapp-X.Y.Z.zip`. Siempre está solo la versión más reciente.
3. Pulsa **Download raw file**: es el ícono de descarga, a la derecha.
4. Descomprime el zip en una carpeta fija, por ejemplo `Documentos\FitBase`. No la dejes en Descargas ni la abras desde dentro del zip.

## 2. Instala (una sola vez, con internet)

**Windows:**
1. Abre la carpeta `fitapp` y haz doble clic en **`instalar_windows.bat`**.
2. Si Windows muestra «Windows protegió tu PC», pulsa *Más información* → *Ejecutar de todas formas*. Aparece porque el archivo no tiene firma comercial.
3. El instalador descarga el programa de FitBase para Windows (unos 12 MB), comprueba su huella SHA-256 y crea el acceso directo **FitBase** en el escritorio.

**Mac / Linux:** abre una terminal en la carpeta `fitapp` y escribe:

```bash
bash instalar_mac_linux.sh
```

## 3. Abre FitBase

- Haz doble clic en el acceso directo **FitBase** del escritorio. También puedes usar `iniciar_windows.bat` o, en Mac/Linux, `bash iniciar_mac_linux.sh`.
- Se abre una ventana negra: es el servidor. **No la cierres** mientras usas FitBase.
- El navegador entra solo a **http://localhost:5000**. Si no se abre, escribe esa dirección en Chrome, Edge o Safari.

## 4. Entra

- **Para ver todo de inmediato:** usa la cuenta de demostración **demo@fitapp.local** con la contraseña **demo1234**. También sirve el botón «Ver demo» de la portada.
- **Para tu propia cuenta de administrador:** en la pantalla de inicio de sesión pulsa «Crear administrador», o entra a http://localhost:5000/admin/crear.

## 5. Revisa mientras sigo trabajando (actualización automática)

Publico una versión nueva varias veces al día. Para que te lleguen solas, sin descargar ni reinstalar:

1. Con FitBase abierto, entra a **http://localhost:5000/actualizaciones**. También llegas desde el menú lateral (**Actualizaciones**) o desde **Ajustes → Versión y actualizaciones**.
2. En **Actualización automática**, activa **«Instalar las versiones nuevas automáticamente»** y en **«Revisar cada»** elige **hora**.
3. Pulsa **Guardar**. El repositorio `EGOArrogant/Fitbase` ya viene configurado.
4. Si quieres la versión nueva en ese momento, pulsa **«Buscar ahora»**. FitBase la descarga, comprueba su huella y se reinicia solo en unos segundos. Recarga la página del navegador.

En «Qué trae:» ves las novedades de cada versión. El historial completo está en [BITACORA.md](BITACORA.md).

**Tus datos no se pierden:** la base de datos, las fotos y la configuración nunca se borran ni se suben al actualizar.

## 6. Qué revisar de lo más reciente

- **Ejercicios en 3D:** abre cualquier ejercicio (Entrenar → Ejercicios). Fíjate en:
  - **Pies:** están planos y apoyados, sin deslizarse.
  - **Espalda:** neutra al inclinarse.
  - **Ritmo:** pausado y suave.
- **Correcciones de técnica:**
  - el peso muerto arranca desde el piso;
  - el press de banca toca el pecho;
  - el inclinado llega a la parte alta del pecho;
  - en las lagartijas las manos quedan fijas bajo los hombros;
  - en la zancada los dos pies se quedan en su lugar;
  - la búlgara apoya el pie de atrás en el banco;
  - la subida a escalón tiene su cajón;
  - el remo a una mano apoya en el banco;
  - la goblet lleva la pesa al pecho y el sumo tiene la postura abierta.
- **Máquinas:** entra a Máquinas, elige una y baja a **«La máquina en 3D»**. Puedes girarla, separar las piezas, medirla y ver la barra de fases. Hay **46 equipos**. Los más nuevos:
  - sentadilla péndulo, belt squat, crunch en máquina y press declinado;
  - patada de glúteo;
  - pantorrilla sentado, banco de hiperextensión y banco olímpico inclinado.
- **Tema oscuro:** el músculo que trabaja se ve en rojo, como en tus imágenes de referencia.
- **Recetas y artículos:** hay 20 desayunos nuevos (1,090 recetas en total) y bloques nuevos de artículos de suplementos y de recuperación y sueño (734 artículos).

## Cómo mandarme tus comentarios

Escríbeme el nombre del ejercicio, de la máquina o de la pantalla, y qué ves mal. Por ejemplo: «Peso muerto sumo: las rodillas se cierran al subir». Si puedes, agrega una captura de pantalla. Corrijo y te llega en la siguiente actualización.

## Desde el celular

1. Deja la computadora encendida con FitBase abierto.
2. Conecta el celular al mismo wifi.
3. Entra a la dirección `http://192.168.x.x:5000` que aparece en la ventana negra.
4. Si Windows pregunta por el firewall, permite **redes privadas**.
