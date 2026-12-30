# Cambios de Noctambo

Noctambo es un reproductor de música y video para Android, sin internet, sin anuncios y sin cuentas. Funciona desde Android 6 y apunta a Android 16.

Los cambios van del más nuevo al más antiguo. De las primeras versiones (1.0 a 2.2) se agrupan por tramos.

---

## 3.4.1

**Corregido**
- El cielo de la cabecera quedaba cortado bajo la barra de estado desde la 3.4. Vuelve a llegar hasta el borde de la pantalla.

**Cambiado**
- En la notificación, el modo «en orden» se muestra con las flechas de repetir atenuadas, en lugar de unas líneas que se confundían con «ordenar».

## 3.4 · Movimiento

**Mejorado**
- Las pantallas crecen desde donde se toca y se alejan al volver. Las pestañas se deslizan hacia su lado.
- Cada pantalla se construye antes de empezar a moverse, así que la animación no pierde fotogramas.
- Música y Video se preparan mientras el menú está quieto.
- Pasar de Música a Video en el menú ya no redibuja el cielo a tamaño completo en cada paso.
- Menos trabajo en reposo. Las carátulas se cargan con menos prioridad que la pantalla y la música.
- Se respeta el ajuste de Android para quitar las animaciones.

## 3.3.1

**Corregido**
- Un video cerrado en segundo plano dejaba en negro al siguiente hasta reiniciar la aplicación.

**Mejorado**
- La música lleva unos 4 segundos preparados por adelantado (antes 0,4), para que no se corte al deslizar listas largas.
- Las carátulas se leen de dos en dos como máximo.

## 3.3 · Videos musicales

**Añadido**
- Pestaña **Videos musicales** en Música: suena solo el audio del video, sin convertir el archivo, y va en la cola como una canción más.
- La misma colección en Video › Colecciones, con imagen. Añadir o quitar en un lado cambia el otro.
- Reconocimiento automático por el nombre, la carpeta, la duración y la música que ya hay en el teléfono. Los dudosos se preguntan y la decisión del usuario siempre manda.
- Paso de audio a video, y al revés, sin perder el punto.
- Título y artista editables para cada video musical.

## 3.2 · Navegar con el video en marcha

**Añadido**
- El video en segundo plano pasa a la barra inferior y se puede usar el resto de la aplicación.
- La ventana flotante sigue abierta mientras se navega por Noctambo.

**Corregido**
- Las listas daban tirones al deslizar. Ahora hay una velocidad máxima fija y los empujones seguidos ya no se suman.
- El toque que devolvía el video a pantalla completa pulsaba también lo que aparecía debajo.

## 3.1 · Ventana flotante propia

**Añadido**
- Ventana flotante de Noctambo: se arrastra desde cualquier punto, se queda donde se suelta, cambia de tamaño y muestra subtítulos de texto. La de Android sigue disponible.

**Corregido**
- El botón de pausa de la ventana flotante de Android mostraba el estado de la música y no pausaba el video.

## 3.0.1

**Añadido**
- Botón de **modo** en la notificación: en orden, repetir la lista, repetir la canción y aleatorio. Los botones se eligen en Ajustes.

**Corregido**
- Al añadir la cruz a la notificación se había perdido uno de los botones de aleatorio y repetir.

## 3.0 · Venir desde otra aplicación

**Añadido**
- **Tiempo de reproducción** en Resumen, con las horas que el usuario ya tenía en otras aplicaciones. No altera las estadísticas reales.
- Página propia en la presentación, aviso en el menú y opción **Traer de otra app** en Ajustes.

## 2.9 · Traer listas

**Añadido**
- Noctambo aparece en el menú Compartir: recibe varias canciones desde Lark Player u otro reproductor y crea una lista con ellas.
- Importación agrupada: desde otra aplicación o desde un archivo M3U, M3U8 o PLS.

## 2.8 · Listas largas

**Añadido**
- Índice lateral por letra, fecha o duración, según el orden. Reconoce alfabetos no latinos.
- Fundido entre canciones al cambiar a mano.
- Cuatro tipografías para la interfaz.

## 2.7

**Añadido**
- Las lunas del Resumen se llenan según las horas escuchadas, con otro color en cada vuelta. Las horas se eligen en Ajustes.
- Los videos de la cola se pueden reordenar.

**Corregido**
- Las lunas aparecían siempre llenas.

**Cambiado**
- Vuelve el vinilo de la 1.8.2.

## 2.6 · Video en segundo plano

**Añadido**
- El sonido del video sigue con la pantalla apagada o fuera de la aplicación.
- Una sola notificación para música y video.

**Corregido**
- La cruz de la notificación cerraba la aplicación. Ahora detiene la reproducción y quita la notificación.

## 2.5 y 2.5.1

**Añadido**
- Los iconos del reproductor se pueden cambiar de sitio.
- Icono de luna en la notificación.

**Corregido**
- Los videos no se leían después de conceder el permiso.
- La carátula no se actualizaba en la vista previa del fondo.

## 2.4

**Añadido**
- Cruz en la notificación.

**Cambiado**
- El eclipse de Video deja a la vista una cuarta parte del sol y lleva una nube.
- Textos de toda la interfaz revisados.

**Corregido**
- La tarjeta de Música del menú latía por una animación del tutorial.

## 2.3

**Añadido**
- Reproductor más ligero: herramientas elegibles y botones que se ocultan solos.

**Corregido**
- Al arrastrar canciones en la cola, las filas saltaban.
- El segundo toque se perdía después de un gesto rápido.

## 2.0 a 2.2

**Añadido**
- Elección inicial: música y video, solo música o solo video.
- Decodificadores propios de AC-3, E-AC-3 y DTS, para el sonido que el teléfono no sabe leer.
- Fondo y color distintos para Música y para Video.
- Apariencia separada en apartados, con tres estilos de barra de avance.
- Biblioteca con carpetas, formatos, duplicados y ocultos, para música y para video.
- Presentación nueva y tutorial interactivo de los dos reproductores.

## 1.8 a 1.9

**Añadido**
- **Sección Video:** carpetas, todos, colecciones y listas. Series reconocidas por el nombre, géneros, «Seguir viendo», velocidad, repetición A-B y varias pistas de audio.
- **Subtítulos** SRT, ASS/SSA, VTT, PGS y VobSub, con sincronización, tamaño y dos idiomas a la vez.
- **Modo estudio:** frases, palabras guardadas, notas y repetición por frase.
- **Menú principal** con Música, Video, Sonido, Resumen y Ajustes.
- **Sonido:** modo experto, perfiles completos, ajustes por salida de audio, ambientes, modo noche y mezcla para auriculares.
- Temas de color y temas propios.

**Corregido**
- «Corta agudos» podía dejar la canción en silencio.

## 1.5 a 1.7

**Añadido**
- El nombre pasa de Sonámbulo a **Noctambo**.
- Presentación inicial.
- Tarjetas para compartir una canción.
- Copia automática de las listas en el teléfono, y exportación e importación en M3U.

## 1.0 a 1.4 · Primeras versiones

**Añadido**
- Motor de audio propio: reproducción sin pausas, fundido cruzado, ecualizador de 10 bandas, velocidad y tono independientes, y volumen parejo.
- Biblioteca por canciones, álbumes, artistas, listas y carpetas, con filtro para los audios de mensajería.
- Letras del archivo o en `.lrc`, con sincronización a mano y palabra a palabra.
- Visualizadores, forma real de la onda en la barra, fondos personalizables y color según la carátula.
- Resumen mensual y anual, y mezcla inteligente.
- Repetición A-B, marcas, temporizador, creador de tonos, edición de datos y ficha técnica.
- Notificación, pantalla de bloqueo, botones de los auriculares, widget y copia de seguridad.

**Corregido**
- Pantalla en negro al abrir en algunos teléfonos.
- La aplicación no continuaba después de conceder el permiso.
- El icono no aparecía en el menú de aplicaciones.
- El cielo según la hora no cambiaba.

---

## Pendiente de confirmar en teléfonos reales

Lo siguiente está probado en simulador, pero todavía no en variedad de dispositivos:

- Recibir una lista entera desde Lark Player, completa y en orden.
- La ventana flotante propia.
- El audio al pasar entre un video musical y su imagen.
- La fluidez de la 3.4 en teléfonos modestos.
