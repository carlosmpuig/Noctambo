# Noctambo

Este es mi reproductor de música y video para Android. Sin internet, sin anuncios y sin cuentas.

La idea: hacer un reproductor propio que me ofreciera todas las libertades que no me brindaba ningún otro, pensado para ser lo más ligero posible, en memoria, en RAM y visualmente.

Aún no es oficial y puede estar sujeto a errores. Ayúdame a hacer de Noctambo el reproductor multimedia offline más completo, totalmente gratis.

![Menú, álbumes, reproductor, visualizador, Video y Resumen](capturas.jpg)

- **Versión actual:** 4.3.2 · [todos los cambios](CAMBIOS.md)
- **Funciona en:** Android 6 o posterior
- **Tamaño del APK:** 1 MB

## Instalar

1. Descarga `Noctambo.apk` desde la sección **Releases** de este repositorio.
2. Ábrelo en el teléfono y acepta la instalación desde esa fuente si Android lo pide.
3. Para actualizar, instala la versión nueva encima: tus listas, estadísticas y ajustes se conservan.

## Qué hace

### Música
- Canciones, álbumes, artistas, listas, carpetas, videos musicales y audiolibros, con índice lateral por letra o fecha.
- Cada pestaña en línea, lista o cuadrícula; se cambia pellizcando.
- Reproducción sin pausas entre canciones o con fundido cruzado.
- Letras del archivo o en `.lrc`, con sincronización a mano, palabra a palabra.
- Mezcla inteligente, repetición A-B, marcas, temporizador y creador de tonos.
- Edición de título, artista, álbum y carátula.
- Cuatro visualizadores que siguen la música.
- La canción encima de la pantalla de bloqueo, con cinco estilos: carátula, vinilo, onda, letra o cielo.
- Compartir una canción como imagen o como archivo.

### Video
- Carpetas, colecciones automáticas, géneros, listas y «Seguir viendo». Reconoce series y capítulos por el nombre.
- Subtítulos SRT, ASS/SSA, VTT, PGS y VobSub, con ajuste de sincronización y dos idiomas a la vez.
- Ventana flotante propia, sonido en segundo plano y navegación por la aplicación con el video en marcha.
- Modo estudio para aprender idiomas: frases, palabras guardadas, notas y repetición por frase.

### Sonido
- Ecualizador de 10 bandas y modo experto, ambientes, modo noche y mezcla para auriculares.
- Perfiles completos y ajustes distintos para cada salida de audio.
- Velocidad y tono independientes.
- Volumen extra hasta el 200 %.

### Resumen
- Minutos, canciones, artistas y momentos destacados, por mes y por año.
- Tarjeta del mes o del año para guardar o compartir, con lo que tú elijas.
- Tiempo de reproducción que ya tenías en otras aplicaciones, guardado aparte.

### Apariencia
- Temas, fondos, colores, tipografías y tres barras de avance, con ajustes separados para Música y Video.

## Si vienes de otro reproductor

- **Listas:** se importan desde archivos M3U, M3U8 y PLS, o compartiendo las canciones con Noctambo desde la otra aplicación.
- **Tiempo de reproducción:** se añade a mano en Resumen, una entrada por aplicación.

## Si te pierdes

En **Ajustes › Ayuda** está la Guía, que explica cada botón, tiene buscador, y «Enséñame» te lleva hasta lo que buscas.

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
| Mostrar sobre otras aplicaciones | Ventana flotante propia y, desde Android 10, que la pantalla de bloqueo salga sola. Opcional |
| Modificar ajustes del sistema | Poner una canción como tono. Opcional |

## Estado

Proyecto personal en desarrollo. Al final de [CAMBIOS.md](CAMBIOS.md) está lo que falta confirmar en más teléfonos. Si algo falla, abre un *issue* con el modelo del teléfono, la versión de Android y qué estabas haciendo.

## Créditos

- Tipografías Bricolage Grotesque, Nunito, Lora y Atkinson Hyperlegible, con licencia SIL Open Font License 1.1.
- Las tablas numéricas de AC-3 y DTS proceden de las normas ETSI TS 102 366 y TS 102 114, leídas de su transcripción en [FFmpeg](https://ffmpeg.org) (libavcodec). Los decodificadores son código propio.
- Las carátulas, canciones y videos de las capturas son inventados.
