# Cómo abrir FitBase en tu computadora

FitBase es un solo programa que se abre en tu navegador. No necesitas saber programar ni instalar Python.

## Windows: un solo archivo (recomendado)

1. Descarga **FitBase-Instalador.exe**: https://github.com/EGOArrogant/Fitbase/raw/main/binarios/FitBase-Instalador.exe
2. Ábrelo con doble clic.
   - Si Windows muestra «Windows protegió tu PC», pulsa *Más información* → *Ejecutar de todas formas*. Aparece porque el archivo no tiene firma comercial.
3. El instalador hace todo solo:
   - trae todo dentro, así que no necesita internet;
   - no pide permisos de administrador;
   - instala FitBase en tu carpeta de usuario (`%LOCALAPPDATA%\FitBase`);
   - crea el acceso directo **FitBase** en el Escritorio y en el menú Inicio;
   - abre FitBase en tu navegador.
4. Para abrirlo después, usa el acceso directo **FitBase**. Ya no aparece la ventana negra.

Si vuelves a abrir el instalador sobre una instalación existente, actualiza el programa y deja tus datos como están.

**Para cerrar FitBase:** desde la versión 2.244.0, entra a **Yo → Preferencias → Programa** y presiona **Cerrar FitBase**. Tus datos quedan guardados. En versiones anteriores, reinicia la computadora o termina «fitbase-go» en el Administrador de tareas. No pasa nada si lo dejas abierto: casi no consume recursos.

## Mac o Linux

1. Descarga el paquete más reciente desde la carpeta **versiones** del repositorio: https://github.com/EGOArrogant/Fitbase/tree/main/versiones (el archivo `fitapp-X.Y.Z.zip`, botón **Download raw file**).
2. Descomprímelo en una carpeta fija, por ejemplo `Documentos/FitBase`.
3. Abre una terminal en la carpeta `fitapp` y escribe:

   ```bash
   bash instalar_mac_linux.sh
   ```

4. Ábrelo con el acceso directo **FitBase** o con:

   ```bash
   bash iniciar_mac_linux.sh
   ```

## Entra

- **Para ver todo de inmediato:** usa la cuenta de demostración **demo@fitapp.local** con la contraseña **demo1234**. También sirve el botón «Ver demo» de la portada.
- **Para tu propia cuenta de administrador:** en la pantalla de inicio de sesión pulsa «Crear administrador», o entra a http://localhost:5000/admin/crear.

## Actualizaciones: llegan solas y pesan poco

1. Con FitBase abierto, entra a **http://localhost:5000/actualizaciones**. También llegas desde el menú lateral (**Actualizaciones**) o desde **Ajustes → Versión y actualizaciones**.
2. Activa **«Instalar las versiones nuevas automáticamente»** y en **«Revisar cada»** elige **hora**.
3. Pulsa **Guardar**. Para tenerla en ese momento, pulsa **«Buscar ahora»**.

Lo que cambia con cada actualización:
- **Ya no se guardan archivos que no sirven.** El paquete solo trae lo necesario (sin Python ni archivos de desarrollo).
- **Se borran solos los archivos viejos** de versiones anteriores, y solo quedan los 2 respaldos de código más recientes.
- **Tus datos nunca se tocan:** la base de datos, las fotos, los comprobantes y la configuración.

Si ya tenías FitBase instalado con el zip, la próxima actualización hace esta limpieza sola.

## Qué revisar de lo más reciente

- **Ejercicios:** galería de GIF propios con fondo claro, tarjetas ordenadas y franja de color por dificultad (verde principiante, amarillo intermedio, rojo avanzado).
- **Comer y Hoy:** plato, anillo de calorías, macros, comidas con «Registrar» y vasos de agua.
- **Mi plan:** menos texto y recetas por color de tiempo de comida.
- **Recorrido:** la primera vez en cada módulo, 3 pasos con íconos. El botón «?» lo vuelve a mostrar.

## Cómo mandarme tus comentarios

Escríbeme el nombre del ejercicio, de la máquina o de la pantalla, y qué ves mal. Si puedes, agrega una captura de pantalla. Corrijo y te llega en la siguiente actualización.

## Desde el celular

1. Deja la computadora encendida con FitBase abierto.
2. Conecta el celular al mismo wifi.
3. Entra a `http://192.168.x.x:5000`, con la dirección de tu computadora en la red. En Windows la ves con el comando `ipconfig`.
4. Si Windows pregunta por el firewall, permite **redes privadas**.
