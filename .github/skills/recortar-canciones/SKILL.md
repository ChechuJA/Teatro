---
name: recortar-canciones
description: Recorta una canción local entre los segundos de inicio y final indicados, conserva el original y guarda una copia MP3. Úsalo cuando pidan cortar, recortar o extraer un fragmento de una canción por tiempo.
---

# Recortar canciones

Recorta archivos de audio locales usando FFmpeg. Trabaja únicamente con el archivo solicitado y no modifiques ni reemplaces el original.

## Datos necesarios

- Identifica el archivo de audio y los tiempos de inicio y final.
- Acepta segundos (incluidos decimales) o formatos `mm:ss` y `hh:mm:ss`.
- Interpreta el tiempo final como una posición absoluta dentro de la canción, no como la duración del fragmento. Por ejemplo, de 35 a 52 segundos produce un corte de 17 segundos.
- Si falta algún dato o hay varios archivos posibles, pregunta antes de elegir o cortar.

## Procedimiento

1. Comprueba que el archivo existe y que `ffmpeg` y `ffprobe` están disponibles. Si no están disponibles, explica el bloqueo; no instales herramientas ni uses servicios externos sin permiso.
2. Lee la duración del archivo con:

   ```powershell
   ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 "cancion.mp3"
   ```

3. Valida que el inicio sea igual o mayor que cero, que el final sea posterior al inicio y que el final no supere la duración del archivo. Si los tiempos no son válidos, explica el problema y no generes un corte.
4. Calcula la duración del fragmento como `final - inicio`.
5. Guarda el resultado en la misma carpeta que la canción, usando el nombre `<nombre>_corte_<inicio>-<final>s.mp3`. No sobrescribas un archivo existente; elige un nombre libre y notifícalo.
6. Para crear el MP3, re-encodea el fragmento para que los límites temporales sean precisos:

   ```powershell
   ffmpeg -hide_banner -ss INICIO -i "cancion.mp3" -t DURACION -map 0:a:0 -vn -c:a libmp3lame -q:a 2 "cancion_corte_INICIO-FINALs.mp3"
   ```

   Sustituye `INICIO` por los segundos de inicio y `DURACION` por `FINAL - INICIO`. Usa comillas para las rutas, que pueden contener espacios o acentos. No ejecutes el comando si las validaciones anteriores han fallado.
7. Comprueba que el MP3 de salida existe, tiene tamaño mayor que cero y su duración se aproxima a la solicitada. Si FFmpeg informa un error, comunícalo claramente y no presentes el corte como completado.
8. Indica el nombre del archivo creado, los tiempos usados y la duración verificada. No actualices páginas HTML, guiones ni otros materiales salvo que también lo pidan.

No subas archivos de audio a servicios externos ni elimines archivos.
