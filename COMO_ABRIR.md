# Cómo abrir FitBase en tu computadora

FitBase es un solo programa que se instala en tu computadora y se abre en el navegador. No necesitas saber programar ni instalar Python.

## 1. Descarga

1. Entra a la carpeta **versiones** del repositorio: https://github.com/EGOArrogant/Fitbase/tree/main/versiones
2. Abre el archivo `fitapp-X.Y.Z.zip` (siempre está solo la versión más reciente) y pulsa **Download raw file** (el ícono de descarga, a la derecha).
3. Descomprime el zip en una carpeta fija, por ejemplo `Documentos\FitBase`. No la dejes en Descargas ni la abras desde dentro del zip.

## 2. Instala (una sola vez, con internet)

- **Windows:** abre la carpeta `fitapp` y haz doble clic en **`instalar_windows.bat`**.
  - Si Windows muestra «Windows protegió tu PC», pulsa *Más información* → *Ejecutar de todas formas* (pasa porque el archivo no tiene firma comercial).
  - El instalador descarga el programa de FitBase para Windows (unos 12 MB), comprueba su huella SHA-256 y crea el acceso directo **FitBase** en el escritorio.
- **Mac / Linux:** abre una terminal en la carpeta `fitapp` y escribe:

  ```bash
  bash instalar_mac_linux.sh
  ```

## 3. Abre FitBase

- Doble clic en el acceso directo **FitBase** del escritorio (o en `iniciar_windows.bat`; en Mac/Linux `bash iniciar_mac_linux.sh`).
- Se abre una ventana negra: es el servidor, **no la cierres** mientras usas FitBase.
- El navegador entra solo a **http://localhost:5000**. Si no se abre, escribe esa dirección en Chrome, Edge o Safari.

## 4. Entra

- **Para ver todo de inmediato:** usa la cuenta de demostración **demo@fitapp.local** con la contraseña **demo1234**. También puedes usar el botón «Ver demo» de la portada.
- **Para tu propia cuenta de administrador:** en la pantalla de inicio de sesión pulsa «Crear administrador», o entra a http://localhost:5000/admin/crear.

## 5. Qué revisar de lo nuevo

- **Ejercicios:** abre cualquier ejercicio. La animación estilo estudio va primero, con cámara lenta y pausa, y le siguen los datos clave y los ejercicios relacionados. En el catálogo, el selector «Estudio | Ilustración» cambia el estilo de las tarjetas.
- **Máquinas:** entra a Máquinas, elige una y baja a **«La máquina en 3D»**. Puedes girarla, ver las vistas, separar las piezas, medirla y ver la barra de fases. Con el tema oscuro, el músculo se ve en rojo.
- **Alimentos:** ordena por calorías o macros, cambia a la vista en lista y escribe gramos en la calculadora de cada alimento.

## Desde el celular

Con la computadora encendida y FitBase abierto, conecta el celular al mismo wifi y entra a la dirección `http://192.168.x.x:5000` que aparece en la ventana negra. Si Windows pregunta por el firewall, permite **redes privadas**.

## Actualizaciones

FitBase avisa cuando hay una versión nueva y se actualiza sin reinstalar. Tus datos (base de datos, fotos y configuración) nunca se borran ni se suben.
