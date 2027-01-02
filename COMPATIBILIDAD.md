# En qué teléfonos funciona Noctambo

Android 6 a 17. Cada marca añade algo suyo encima de Android, casi siempre para ahorrar batería, y eso es lo que más falla en un reproductor. Esta tabla dice qué hace cada una, qué hace Noctambo solo y qué hay que tocar a mano. En la aplicación está en Ajustes › Ayuda › Este teléfono, con un botón para cada ajuste.

«Dureza» es lo agresiva que es con las aplicaciones en segundo plano, de 0 a 5, según [dontkillmyapp.com](https://dontkillmyapp.com).

| Sistema | Marcas | Dureza | Lo que puede pasar | Lo que hay que tocar si pasa |
|---|---|---|---|---|
| One UI | Samsung | 5 | Suspende las aplicaciones que no se abren en unos días | Batería › Sin restricción, y añadirla a las que nunca se suspenden |
| MIUI y HyperOS | Xiaomi, Redmi, POCO | 5 | No sale nada encima del bloqueo sin un permiso suyo; invierte colores; corta en segundo plano | Inicio automático, ahorro «Sin restricciones», «Mostrar en pantalla de bloqueo» |
| EMUI y HarmonyOS con Android | Huawei | 5 | Cierra lo que lleva mucho rato en segundo plano; rechaza algunas notificaciones | Inicio de aplicaciones: manual, con las tres opciones puestas |
| MagicOS | Honor | como Huawei | Lo mismo | Lo mismo |
| OxygenOS | OnePlus | 5 | Corta en segundo plano | Permitir actividad en segundo plano e inicio automático |
| ColorOS | OPPO | 4 | Corta en segundo plano; permiso propio para la pantalla de bloqueo | Lo mismo que OnePlus, y ese permiso |
| realme UI | realme | 3 | Lo mismo que OPPO | Lo mismo que OPPO |
| Funtouch OS y OriginOS | vivo, iQOO | 3 | Permisos propios para la pantalla de bloqueo y las ventanas en segundo plano | Inicio automático, consumo alto en segundo plano y esos permisos |
| HiOS, XOS e itel OS | Tecno, Infinix, itel | 3 | Phone Master cierra lo que no se usa | Inicio automático en Phone Master |
| ZenUI | ASUS | 4 | Mobile Manager impide que se despierte | Permitir el inicio automático |
| Flyme | Meizu | 4 | Corta en segundo plano | Permitir que siga en segundo plano |
| My UX y ZUI | Motorola, Lenovo | 3 | A veces limita la batería | Batería › Sin restricciones |
| Xperia | Sony | 2 | El modo STAMINA la para | Añadirla a las excepciones |
| Android One y HMD | Nokia | 0 | Casi nada | Nada |
| Pixel | Google | 0 | Recibe antes las reglas nuevas de Android | Nada |
| Nothing OS, TCL, ZTE | Nothing, TCL, Alcatel, ZTE, nubia | sin datos | Lo normal de Android | Batería › Sin restricciones |

## Lo que cambia con cada Android

| Android | Regla | Cómo la cumple Noctambo |
|---|---|---|
| 6 a 8 | Notificaciones sencillas | Tiene una versión compatible |
| 9 a 11 | Una aplicación no puede abrir ventanas desde atrás | La pantalla de bloqueo sale por el sistema o con el permiso de mostrarse encima |
| 12 | No se puede empezar en primer plano desde atrás salvo por un botón | Solo empieza por un botón o un mando |
| 14 | El servicio tiene que decir de qué tipo es | Dice que es de música |
| 15 | El sonido solo se da a quien se ve o ya está en primer plano | Desde la 4.4 se pone en primer plano antes de pedirlo |
| 17 | El sonido desde atrás se calla sin avisar si no hay servicio en primer plano | Siempre suena con él. Falta probarlo en un teléfono |

## Cómo se ha comprobado

- Teléfonos de verdad: Samsung Galaxy A20 (Android 9), y una prueba suelta en un Redmi Note 11.
- Android simulado: 22 sistemas (los de la tabla menos Flyme, y los Android 6 y 7 sin marca) en varias versiones, de la 6 a la 16, con 13 situaciones cada uno (un día normal, pausas largas, una llamada, otra aplicación que toma el sonido, encender y apagar la pantalla deprisa, el sistema que la cierra…). Las 949 pruebas salen bien.
- Además, cada llamada a Android se ha hecho fallar a propósito, una por una, en Android 9, 13 y 15.

El simulador copia las reglas conocidas de cada marca; no lleva su programa de verdad. Lo que haga un modelo concreto solo se sabe probándolo en él. Si algo falla, «Este teléfono» › Compartir la revisión y el último informe de error dicen casi todo lo necesario.
