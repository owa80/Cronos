# Cronos

App Android para cronometrar controles de piragüismo (200, 500, 1000, 1500, 2000, 3000 y 5000 m) a partir de las fotos de los palistas. Funciona sin conexión a internet.

## Funciones

- Biblioteca de fotos: se cargan una sola vez y quedan guardadas en el móvil. El nombre sale del nombre del archivo; tocándolo se abre una ventana para poner el del palista.
- Parrilla de salida de 4 columnas: la primera casilla sale la primera y se sigue por filas. Al tocar un hueco con + se eligen fotos de la biblioteca. Las fotos que no se colocan no participan.
- Salida individual con intervalo (30″, 1′ u otro) o salida conjunta.
- Al pulsar Iniciar sale el primero (amarillo, en ruta) y el siguiente se marca en verde. Con cada intervalo sale el verde y se marca el siguiente. Al llegar, se marca en rojo.
- Cada llegada se registra tocando la foto. El tiempo descuenta la salida escalonada, y la tabla se ordena de menor a mayor tiempo con el día y la diferencia con el ganador.
- Guardar resultados: crea la hoja de cálculo `temporadaXX.xlsx` en Descargas/Cronos (XX lo elige el usuario) con una hoja por día (día-mes-año). Si el archivo ya existe, añade la hoja; varios controles del mismo día van uno debajo de otro. «Nueva temporada» empieza un archivo nuevo.
- Ver último control y Ver resumen: leen el archivo de la temporada actual. El resumen pone una columna por control (del último al primero) y ordena a los palistas por la media de sus puestos; quien falta a un control cuenta como último + 1. Se puede filtrar por distancia.
- Exportar PDF: en «Ver último control» (o cualquier control guardado) y en la tabla del control en curso, el botón **Exportar PDF** crea una hoja A4 con la clasificación del control: puesto, palista, tiempo, diferencia con el ganador y orden de salida. En Android se guarda en Descargas/Cronos y se abre el menú de compartir; en iPhone se abre el menú de compartir («Guardar en Archivos», WhatsApp, correo…).
- Exportar PDF del resumen: en «Ver resumen», el botón **Exportar PDF** saca la tabla del resumen en A4 horizontal (con el filtro de distancia elegido). Si hay muchos controles, siguen en otras hojas.
- «Nueva temporada» solo aparece en la pantalla principal. Al terminar un control ya guardado, el botón «Cerrar» vuelve directamente a la pantalla principal.
- Si se cancela el autoguardado, junto a Guardar aparece «Descartar» para no guardar el control (pide un segundo toque porque borra los tiempos).
- Cuenta atrás: desde el 2º palista, los 5 últimos segundos antes de cada salida aparecen en grande con un pitido por segundo, y la salida suena con un pitido más agudo y largo. Se puede silenciar con el botón Sonido.
- Al pulsar Terminar, el botón Guardar parpadea y arranca un autoguardado de 5 segundos que se puede cancelar.
- Cuando llega el último palista, el botón Terminar parpadea.
- La pantalla no se apaga mientras la app está abierta.

## Obtener el .apk sin Android Studio

1. GitHub compila la app en cada push a `main` y en cada PR.
2. Entra en la pestaña **Actions** del repositorio, abre la última ejecución y descarga el artefacto `Cronos-apk`.
3. En las versiones publicadas en `main`, el .apk también aparece en **Releases**.
4. Copia el .apk al móvil y ábrelo. Android pedirá permiso para instalar apps desconocidas la primera vez.

El .apk se firma con una clave de depuración fija incluida en el repositorio, así que cada versión nueva se instala encima de la anterior y conserva las fotos y los datos.

## iPhone (y cualquier móvil con navegador)

La misma app se publica como web en **https://owa80.github.io/Cronos/** cada vez que cambia en `main`.

1. Abre esa dirección en **Safari** en el iPhone.
2. Pulsa **Compartir → Añadir a pantalla de inicio**. Aparece el icono de Cronos y se abre a pantalla completa, como una app.
3. Tras la primera vez funciona sin conexión.

Diferencias con Android:
- El archivo `temporadaXX.xlsx` se guarda dentro de la app (así el autoguardado funciona solo). Para sacarlo, pulsa **Exportar** y elige «Guardar en Archivos», WhatsApp, correo, etc.
- El iPhone no vibra desde una web; el resto de avisos (parpadeo, pitidos) funciona.
- Los pitidos suenan con el modo silencio en iOS 17 o posterior; en versiones anteriores, quita el modo silencio.
- Los datos viven en Safari: si se borran los datos de sitios web, se pierden fotos y archivos (exporta la temporada de vez en cuando).

## Estructura

- `app/src/main/assets/index.html`: la app completa (HTML, CSS y JavaScript en un solo archivo).
- `app/src/main/assets/xlsx.mini.min.js`: SheetJS 0.18.5 (Apache 2.0), para leer y escribir las hojas de cálculo sin internet.
- `app/src/main/java/com/cronos/SeasonFiles.kt`: guarda y lee los archivos de temporada en Descargas/Cronos.
- `app/src/main/java/com/cronos/MainActivity.kt`: muestra la página en un WebView, abre el selector de fotos y bloquea cualquier acceso a internet.
- `.github/workflows/build-apk.yml`: compilación automática del APK.
- `.github/workflows/pages.yml`: publicación de la versión web (iPhone) en GitHub Pages.
- `app/src/main/assets/manifest.webmanifest`, `sw.js` e iconos: lo que necesita la versión web para instalarse y funcionar sin conexión.

## Datos

Las fotos, la parrilla y los tiempos se guardan en el almacenamiento del propio móvil (IndexedDB y localStorage del WebView). Si se borran los datos de la app desde los ajustes de Android, habrá que cargar las fotos de nuevo.
