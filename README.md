# Noctambo

Reproductor de música y video para Android. Sin internet, sin anuncios y sin cuentas.

![Menú, Música, reproductor, Video, Sonido y Apariencia](capturas.jpg)

- **Versión actual:** 3.4.1 · [todos los cambios](CAMBIOS.md)
- **Funciona en:** Android 6 o posterior
- **Tamaño del APK:** 0,7 MB

## Instalar

1. Descarga `Noctambo.apk` desde la sección **Releases** de este repositorio.
2. Ábrelo en el teléfono y acepta la instalación desde esa fuente si Android lo pide.
3. Para actualizar, instala la versión nueva encima: tus listas, estadísticas y ajustes se conservan.

## Qué hace

### Música
- Canciones, álbumes, artistas, listas, carpetas y videos musicales, con índice lateral por letra o fecha.
- Reproducción sin pausas entre canciones o con fundido cruzado.
- Letras del archivo o en `.lrc`, con sincronización a mano, palabra a palabra.
- Mezcla inteligente, repetición A-B, marcas, temporizador y creador de tonos.
- Edición de título, artista, álbum y carátula.

### Video
- Carpetas, colecciones automáticas, géneros, listas y «Seguir viendo». Reconoce series y capítulos por el nombre.
- Subtítulos SRT, ASS/SSA, VTT, PGS y VobSub, con ajuste de sincronización y dos idiomas a la vez.
- Ventana flotante propia, sonido en segundo plano y navegación por la aplicación con el video en marcha.
- Modo estudio para aprender idiomas: frases, palabras guardadas, notas y repetición por frase.

### Sonido
- Ecualizador de 10 bandas y modo experto, ambientes, modo noche y mezcla para auriculares.
- Perfiles completos y ajustes distintos para cada salida de audio.
- Velocidad y tono independientes.

### Resumen
- Minutos, canciones, artistas y momentos destacados, por mes y por año.
- Tiempo de reproducción que ya tenías en otras aplicaciones, guardado aparte.

### Apariencia
- Temas, fondos, colores, tipografías y tres barras de avance, con ajustes separados para Música y Video.

## Si vienes de otro reproductor

- **Listas:** se importan desde archivos M3U, M3U8 y PLS, o compartiendo las canciones con Noctambo desde la otra aplicación.
- **Tiempo de reproducción:** se añade a mano en Resumen, una entrada por aplicación.

## Formatos

Noctambo reproduce lo que admite cada teléfono y añade lectores propios para lo que muchos no saben abrir:

| | Lectura propia |
|---|---|
| Sonido | AC-3, E-AC-3 y DTS (núcleo) |
| Contenedores | MKV y AVI |
| Subtítulos en imagen | PGS y VobSub |

La imagen del video la decodifica el teléfono, así que los códecs de video disponibles dependen de cada modelo.

## Privacidad y permisos

La aplicación **no tiene permiso de internet**: nada puede salir del teléfono por su cuenta. No recopila datos.

| Permiso | Para qué |
|---|---|
| Leer audio y video (almacenamiento, en Android 12 o anterior) | Mostrar y reproducir tus archivos |
| Escribir en el almacenamiento (Android 10 o anterior) | Guardar listas y editar canciones |
| Notificación de reproducción y mantener activo el procesador | Seguir sonando con la pantalla apagada |
| Mostrar sobre otras aplicaciones | Ventana flotante propia. Opcional |
| Modificar ajustes del sistema | Poner una canción como tono. Opcional |

## Estado

Proyecto personal en desarrollo. Al final de [CAMBIOS.md](CAMBIOS.md) está lo que falta confirmar en más teléfonos. Si algo falla, abre un *issue* con el modelo del teléfono, la versión de Android y qué estabas haciendo.

## Créditos

- Tipografías Bricolage Grotesque, Nunito, Lora y Atkinson Hyperlegible, con licencia SIL Open Font License 1.1.
- Las tablas numéricas de AC-3 y DTS proceden de las normas ETSI TS 102 366 y TS 102 114, leídas de su transcripción en [FFmpeg](https://ffmpeg.org) (libavcodec). Los decodificadores son código propio.
- Las carátulas, canciones y videos de las capturas son inventados.
