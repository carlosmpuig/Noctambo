# Cambios de Noctambo

Noctambo es un reproductor de música y video para Android, sin internet, sin anuncios y sin cuentas. Funciona desde Android 6 y apunta a Android 16.

Los cambios van del más nuevo al más antiguo. De las primeras versiones (1.0 a 2.2) se agrupan por tramos.

---

## 4.4

Una versión para que Noctambo aguante en cualquier teléfono. Se ha probado contra un Android simulado que se porta como 22 marcas distintas y que falla a propósito en cada cosa que la aplicación le pide.

**Nuevo**
- **Este teléfono**, en Ajustes › Ayuda: revisa si el tuyo tiene algo puesto que pueda cortar la música, da los pasos para cada marca (Samsung, Xiaomi, Redmi, POCO, Huawei, Honor, OPPO, realme, OnePlus, vivo, Tecno, Infinix, itel, ASUS, Sony, Nokia…) y abre el ajuste que toca. Desde Android 11 dice también por qué se cerró la aplicación las últimas veces.

**Corregido**
- Las canciones recién copiadas podían no salir en la lista mientras Android no terminaba de mirarlas. Ahora salen, y si Android las dejó a medias se le pide que las repase.
- En Android 15 y posteriores, con la aplicación cerrada o tras un rato en pausa, el botón de los auriculares podía no hacer nada.
- Si el sonido del teléfono se reiniciaba a mitad de una canción, el tiempo saltaba hacia atrás.
- En teléfonos donde la salida de sonido no está disponible o no admite la calidad de siempre, la aplicación se cerraba al abrirse. Ahora prueba otra y, si no hay, espera a que la haya.
- Si el «WebView» de Android se está actualizando o está desactivado, lo explica en vez de cerrarse.
- Si un teléfono rechaza la notificación de música y cierra la aplicación, la siguiente vez se usa la sencilla. Hasta Android 12.
- Hay teléfonos que invierten los colores de las aplicaciones por su cuenta: con Noctambo ya no.
- Muchos otros fallos del sistema que antes cerraban la aplicación ahora solo se apuntan, y la música sigue.

**Mejorado**
- La onda de cada canción solo se calcula cuando se va a ver: con la pantalla apagada o en otra aplicación ya no gasta en eso.

## 4.3.2

**Corregido**
- En los Xiaomi, Redmi y POCO, la pantalla de bloqueo de la canción salía después de desbloquear y se cerraba sola. Esos teléfonos tienen un permiso propio para salir encima del bloqueo: ahora la aplicación avisa de que falta y lleva a activarlo.
- En cualquier teléfono, si no ha podido salir a tiempo, ya no asoma al desbloquear.

## 4.3.1

**Corregido**
- La pantalla de bloqueo podía no volver a salir si se encendía el teléfono poco después de apagarlo, sobre todo al venir de otra aplicación.
- Si se cambiaba su aspecto en Ajustes, alguna vez seguía saliendo el anterior.

## 4.3

**Cambiado**
- **La pantalla de bloqueo tiene ahora los estilos de las tarjetas para compartir:** Carátula, Vinilo, Onda, Letra y Cielo, cada uno con el color de la carátula, oscuro o claro, y con la hora, el álbum y las veces escuchada si se quiere.
- Se elige igual que al compartir: en Ajustes › Apariencia › Pantalla de bloqueo, «Elegir cómo se ve», deslizando para cambiar de estilo.
- En Onda, la propia onda es la barra: se toca o se arrastra para moverse por la canción.
- En Letra se ven también los versos que vienen.

**Quitado**
- Los visualizadores en la pantalla de bloqueo, para gastar menos batería: ahí ya no se mueve nada, solo se pone al día una vez por segundo y, en pausa, una por minuto. Dentro de la aplicación siguen igual. Quien tuviera uno puesto verá la carátula.

## 4.2.1

**Corregido**
- Al bajar un menú con el dedo daba tirones, y al soltarlo se paraba un momento antes de irse. Ahora sigue al dedo exactamente y se va con su impulso.

**Mejorado**
- Los menús y los apartados de Ajustes, como Apariencia, entran y salen ya dibujados, sin volver a dibujarse en cada imagen.

## 4.2

**Añadido**
- **Línea, lista o cuadrícula.** Canciones, Álbumes y Artistas se pueden ver de las tres formas, y cada pestaña guarda la suya. Se cambia pellizcando con dos dedos o con los iconos del menú de ordenar.
- En Video, lo mismo en la pestaña Todos y dentro de carpetas, colecciones y listas, que guardan su vista aparte.
- El cambio sigue a los dedos y se puede interrumpir: si se cambia de idea, vuelve desde donde está. Lo que se estaba mirando se queda en su sitio.

**Cambiado**
- Los álbumes se ven más pequeños, en proporción con las canciones y los artistas: cuatro, tres o dos por fila según el tamaño de la interfaz.

**Corregido**
- Con la interfaz en Grande, «Reproducir» y «Mezcla inteligente» no cabían en sus botones.

## 4.1.5

**Corregido**
- La pantalla de bloqueo de la canción volvía a salir si se quitaba con los botones del teléfono. Ahora sale una sola vez cada vez que se apaga el teléfono, se quite como se quite.

**Cambiado**
- En esa pantalla ya no se ven los botones de atrás, inicio y recientes. Se sale deslizando hacia arriba.

## 4.1.4

**Corregido**
- La pantalla de bloqueo de la canción volvía a salir después de quitarla para desbloquear. Ahora no vuelve hasta que se apaga otra vez el teléfono.

**Cambiado**
- «Ayuda» es un apartado más de Ajustes, el último, con su propia página.

## 4.1.3

**Corregido**
- La pantalla de bloqueo, ya preparada, podía quitarse sola justo al encender y tener que abrirse otra vez.
- Con el teléfono apagado, la pantalla de bloqueo podía seguir moviendo el visualizador sin verse. Ahora no dibuja nada hasta que se enciende.

## 4.1.2

**Añadido**
- En la pantalla de bloqueo, la barra de la canción se puede tocar o arrastrar para adelantar o atrasar.

**Corregido**
- La pantalla de bloqueo podía tardar unos cinco segundos en salir, también al apagar dentro de Noctambo. Se pide por dos caminos y, si al encender todavía no está, se vuelve a pedir.
- Con la pantalla apagada, la canción nueva se deja preparada: al encender ya no asoma la anterior.
- Al abrir la aplicación, la curva del ecualizador del menú salía un momento con el color de la última vez.

## 4.1.1

**Corregido**
- La lista de Canciones podía quedarse vacía aunque la música estuviera leída. Ahora cada lista confirma que ha llegado; si no, se manda otra vez, y si sigue fallando queda apuntado en el informe de error.
- Al salir con «atrás» y volver a entrar muy rápido, el reproductor podía dejar de recibir avisos.
- En audiolibros y MP3 largos, avanzar o retroceder 15 segundos podía saltar más de un minuto. Ahora el salto va al punto exacto.
- Los videos ya empezados tardaban más en mostrar imagen que los nuevos. Siguen desde una imagen cercana y, mientras se abren, se ve la miniatura en lugar del negro.
- «Detalles» y «Compartir archivo» tenían el mismo icono.

**Añadido**
- Deslizar hacia abajo en Música y en Video actualiza la lista.

**Mejorado**
- La biblioteca se recuerda de una vez para otra: al abrir se enseña la última y después se comprueban los cambios.
- La pantalla de bloqueo se prepara en cuanto se apaga el teléfono, para que esté puesta al encenderlo. También al apagarlo justo después de salir de Noctambo.
- Halo, Onda y Barras gastan menos. El cálculo del sonido que los mueve cuesta la mitad.
- La barra de volumen la dibuja Android y ya no va a tirones con el visualizador puesto.
- El giro del video mueve menos cosas a la vez.
- Las carátulas de todas las listas comparten tres hilos, que se cierran cuando no hacen falta.

**Cambiado**
- El video ya no gira solo: lo gira el usuario con su botón. El giro según el video queda como opción en Preferencias del video.
- La Ayuda sale directamente al final de Ajustes: Guía, tutoriales, presentación, traer de otra app e informe de error.

**Quitado**
- La opción «Menú y listas › Versión anterior».

## 4.1

**Añadido**
- **Pantalla de bloqueo**: la canción a pantalla completa encima del bloqueo, con la hora y los controles. Ocho estilos (como la app, carátula, redonda, vinilo, halo, barras, onda o letra) y tres fondos. Sale al tocar la notificación o, si se activa, sola al encender la pantalla. Deslizar a los lados cambia de canción y hacia arriba desbloquea. Se elige en Ajustes › Apariencia › Pantalla de bloqueo.
- **Compartir canción**: una sola opción en lugar de «Crear tarjeta» y «Compartir archivo». Se abre con la imagen de la canción y permite compartirla, guardarla o enviar el archivo de audio. En las letras, «Compartir letra».
- **Tipo de notificación** en Ajustes › General: la normal o una compatible, más sencilla, para los teléfonos que no enseñan bien la primera. Si la normal falla, la compatible entra sola.
- Tutorial corto del visualizador, la primera vez que se usa.

**Mejorado**
- La notificación se cambia una sola vez con cada toque y ya no espera a la carátula: el nombre llega primero. También da el título y el artista con las etiquetas que buscan las pantallas de bloqueo de algunos fabricantes.
- Con el teléfono desbloqueado, tocar la notificación abre la canción.
- El visualizador se queda puesto al salir del reproductor y al cerrar la aplicación. Solo se dibuja con la canción o la pantalla de bloqueo a la vista.
- En el visualizador hay que deslizar más lejos para cambiar de canción, así no cambia al tocarlo.
- La cola de reproducción de los videos usa la misma lista que la de música, con miniaturas, y va igual de fluida al ordenar.
- **Modo reposo**: fuera de la pantalla, la aplicación revisa su estado con mucha menos frecuencia; al minuto suelta las imágenes que no hacen falta y, sin música, detiene los relojes de la interfaz.
- Con el ahorro de batería del teléfono, los visualizadores van a la mitad de imágenes por segundo.

**Cambiado**
- En las instalaciones nuevas, la barra de avance es la combinada: una línea que muestra la onda al arrastrar. Quien ya tenía otra la conserva.

## 4.0.1

**Corregido**
- Al abrir la aplicación, los colores salían un momento en morado antes de pasar a los del tema elegido.

## 4.0 · Pantallas nativas

La 4.0 se instala encima de la 3.4.1 y conserva listas, estadísticas y ajustes.

**Mejorado**
- Todas las pantallas se dibujan ahora con piezas de Android. Las listas, las pestañas y las animaciones van mucho más fluidas.
- La onda de la canción sale aproximada enseguida y se va afinando. La de la canción siguiente se prepara por adelantado.
- El visualizador ya no se desliza al cambiar de canción: se recoge, cambia la carátula y vuelve a abrirse. Al pasar de un visualizador a otro, uno se transforma en el siguiente.
- Un toque en el centro cambia de visualizador. Manteniendo pulsado se ven los cuatro a la vez para elegir.
- Sol, atardecer, luna y eclipse redibujados.
- Si Android cierra la aplicación mientras se usa otra, al volver se sigue en la misma pantalla y a la misma altura de la lista.

**Añadido**
- **Guía** en Ajustes: explica cada botón, tiene buscador y «Enséñame» lleva hasta lo que se busca.
- **Guardar resumen**: una tarjeta del mes o del año con el tamaño, el fondo y los datos que se elijan, para guardarla o compartirla.
- Pestaña **Audiolibros**: recuerda por dónde va cada libro, con capítulos y velocidad propia.
- Volumen extra hasta el 200 %, con aviso.
- Audios de WhatsApp y Telegram, notas de voz aparte y carpetas añadidas a mano.
- Quitar la sincronización de una letra, y elegir entre guardar, repetir o descartar al terminar.
- Interruptor para la fila de lo reciente en el menú.
- El último informe de error queda en Ajustes › General. Solo sale del teléfono si se comparte.

**Corregido**
- En los álbumes, una canción sin número de disco salía delante de la primera.
- La lista de Favoritas no se ponía al día al momento.
- El color del tema iba a tirones al arrastrar la barra.
- El teléfono vibraba al pasar de Música a Video y al empezar a deslizar desde el índice de letras.

**Cambiado**
- Tras pausar la música, la aplicación sigue activa diez minutos para que Android no la cierre. Hasta Android 12, en ese rato la notificación se quita con su cruz, no deslizando.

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
- La fluidez de la 4.0 en teléfonos distintos del Samsung Galaxy con Android 9 en el que se ha probado.
- Por qué la lista de Canciones salía vacía en un teléfono: no se ha podido repetir. La 4.1.1 lo repara y apunta la causa.
- Cuánto tarda la aplicación en abrir con la biblioteca recordada, y que la pantalla de bloqueo salga sin espera (4.1.5), en teléfonos reales.
- La pantalla de bloqueo y la notificación de la 4.1 en cada fabricante. En algunos teléfonos, Android pide desbloquear antes de abrir nada desde la notificación.
- Los lectores de pantalla todavía no leen bien las pantallas nativas.
