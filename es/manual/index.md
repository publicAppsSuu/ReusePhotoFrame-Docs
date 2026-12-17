---
title: Manual de usuario
lang: es
---

[日本語](../../manual/) · [English](../../en/manual/) · [Deutsch](../../de/manual/) · [Français](../../fr/manual/) · **Español** · [Italiano](../../it/manual/) · [Português](../../pt/manual/)

# ReusePhotoFrame Manual de usuario
{: id="reusephotoframe-manual-de-usuario"}

- Se aplica a: aplicación 0.3.1 (en desarrollo)
- Last Update: 2026-12-10
- Capturas de pantalla: tomadas en una tableta con Android 9 (una en una tableta con Android 4.3), con el idioma del dispositivo en español. El menú de la presentación se tomó en un smartphone con Android 16 en horizontal. Los colores y las formas varían un poco según la versión de Android y el modelo. Las fotos y carpetas que aparecen («Samples», «Mountains», «Sea», «Flowers», `nas/photos`, `frame`) son inventadas para este manual. En las filas con el nombre de carpeta en blanco se borraron los nombres de las carpetas del propietario del dispositivo
- Esta es una traducción del manual en japonés. Si hay diferencias, prevalece la versión japonesa

Cómo usar la aplicación que **reutiliza como marco de fotos una tableta Android que ya no usa**.
Está escrito para el propietario del dispositivo (la persona que decide dónde están las fotos y dónde se coloca el dispositivo).

> **La aplicación aún está en desarrollo y solo hace una parte de lo previsto.** Por ahora, usted elige las ubicaciones de las fotos (las carpetas que se muestran en la presentación; tantas como quiera), el orden, el tiempo de visualización y la transición de fotos, y la aplicación muestra esas fotos y vídeos como presentación.
> También se pueden mostrar en la presentación fotos y vídeos de carpetas compartidas de un NAS (§4, §5).
> El temporizador detiene la presentación a horas fijas y, a la hora de inicio, enciende la pantalla y la vuelve a mostrar. Si el dispositivo se enciende dentro de una franja de inicio, la presentación también aparece (§5).
> Los eventos de hoy (eventos y aniversarios de Google Calendar) se pueden mostrar en la parte superior derecha de las fotos («Eventos de hoy» en el §5).

## Índice
{: id="índice"}

1. [Dispositivos compatibles](#1-dispositivos-compatibles)
2. [Instalar la aplicación](#2-instalar-la-aplicación)
3. [Al abrir la aplicación y la pantalla de ajustes](#3-al-abrir-la-aplicación-y-la-pantalla-de-ajustes)
4. [Elegir las carpetas de fotos y vídeos](#4-elegir-las-carpetas-de-fotos-y-vídeos)
5. [Presentación](#5-presentación)
6. [Solución de problemas](#6-solución-de-problemas)
7. [Fotos e información personal](#7-fotos-e-información-personal)

## 1. Dispositivos compatibles
{: id="1-dispositivos-compatibles"}

- Tabletas y smartphones con **Android 4.3 o posterior**. Los dispositivos más nuevos también funcionan
- La versión del dispositivo está en «Ajustes» → «Información del teléfono» (el nombre varía según el modelo, como «Información de la tableta» o «Acerca del dispositivo») → «Versión de Android»
- **La forma de elegir carpetas varía un poco según la versión de Android** (§4). Hasta Android 10, todas las carpetas del dispositivo aparecen desde el principio. Desde Android 11, primero se añade una carpeta principal con «Añadir carpeta»
- **Las pantallas siguen el idioma del dispositivo** (japonés, inglés, alemán, francés, español, italiano, portugués; con cualquier otro idioma, inglés). El idioma se cambia en los «Ajustes» del dispositivo

### Fotos y vídeos que la presentación puede mostrar
{: id="fotos-y-vídeos-que-la-presentación-puede-mostrar"}

| Tipo | Formatos de archivo |
|---|---|
| Fotos | jpg, jpeg, png, webp, bmp, gif (solo el primer fotograma de un gif) |
| Vídeos | mp4, m4v, 3gp, webm |

- HEIC (el formato de fotos del iPhone) no se puede mostrar por ahora. Conviértalo antes a jpg
- Incluso en mp4, los vídeos grabados con smartphones recientes (H.265, etc.) pueden no reproducirse en dispositivos antiguos. Se omiten y se muestra el siguiente elemento
- Las fotos dañadas o ilegibles se omiten y se muestra el siguiente elemento

## 2. Instalar la aplicación
{: id="2-instalar-la-aplicación"}

Instale la aplicación desde Google Play Store.

1. En el dispositivo, abra la [página de ReusePhotoFrame en Google Play](https://play.google.com/store/apps/details?id=dev.suu400mh.photoframe)
2. Toque «Instalar»
3. «**ReusePhotoFrame**» aparece en la pantalla de inicio o en la lista de aplicaciones

**Cuando salga una versión nueva**, toque «Actualizar» en Google Play Store (en los dispositivos con la actualización automática de aplicaciones activada, se actualiza sola). Sus ajustes (carpetas elegidas, NAS, temporizador, etc.) se conservan.

## 3. Al abrir la aplicación y la pantalla de ajustes
{: id="3-al-abrir-la-aplicación-y-la-pantalla-de-ajustes"}

- **La primera vez que abre la aplicación** (cuando aún no se ha elegido ninguna ubicación de fotos), se abre la **pantalla de ajustes**. Elija las carpetas de fotos y vídeos y toque «Iniciar presentación»
- **Desde la segunda vez, la presentación empieza en cuanto abre la aplicación** (§5). Para ir a la pantalla de ajustes, toque la pantalla de la presentación y elija «**Ajustes**» en el menú que aparece

La pantalla de ajustes es así (después de elegir las ubicaciones de fotos).

<img src="images/settings.png" width="300" alt="La pantalla de ajustes. El número y los nombres de las carpetas de la presentación, el número de fotos y vídeos, y 8 botones">

- Cómo se muestran los nombres de carpeta depende de la versión de Android. **Hasta Android 10, se muestran desde el inicio del almacenamiento, como `/storage/emulated/0/Pictures/Samples`.** Desde Android 11, se muestran desde la carpeta añadida, como `Pictures/Samples`. Un NAS se muestra como `\\nas\photos`
- En los dispositivos con Android 4.3, los botones y el color de fondo se ven un poco distintos (imagen de abajo, al abrir por primera vez)

<img src="images/settings-android43.png" width="400" alt="La pantalla de ajustes en un dispositivo con Android 4.3, al abrir la aplicación por primera vez">

| Lo que se muestra | Significado |
|---|---|
| Todavía no se ha elegido ninguna carpeta de fotos o vídeos | La aplicación se abre por primera vez. Toque «Elegir carpetas de fotos y vídeos» (§4) |
| Carpetas en la presentación: N | El número de carpetas que marcó en el §4. Debajo aparecen los nombres de las 3 primeras (el resto como «N más»). Las carpetas que hay debajo de una carpeta marcada no se cuentan aquí |
| Contando fotos y vídeos… | La aplicación está leyendo las carpetas. En dispositivos antiguos con muchas fotos tarda un poco |
| Fotos: N · Vídeos: N | El número de fotos y vídeos de la presentación (incluidos los de las carpetas que hay debajo de las carpetas marcadas) |
| No se encontraron fotos ni vídeos. Vuelva a elegir las carpetas | Las carpetas marcadas no contienen fotos ni vídeos que se puedan mostrar. Vea el §6 |
| «Orden: Aleatorio» | El orden en que se muestran las fotos y vídeos. Tóquelo para abrir la lista «Orden» y elija uno (tabla de abajo) |
| «Tiempo de visualización: 10 s» | Cuánto tiempo se muestra cada foto. Tóquelo para abrir la lista «Tiempo de visualización» y elija 5 s, 10 s, 30 s, 1 min, 5 min o 10 min. Por defecto, 10 s. Los vídeos siempre se reproducen hasta el final, sea cual sea el tiempo de visualización (§5) |
| «Transición: Fundido» | Cómo cambia una foto a la siguiente. Tóquelo para abrir la lista «Transición de fotos» y elija una (tabla de abajo). Por defecto, Fundido |
| «Temporizador: Desactivado» | Tóquelo para abrir la **pantalla del temporizador**. Para cada día de la semana, elija las franjas horarias en que se muestra la presentación (una hora de inicio y una de fin; hasta 4 al día) («Temporizador» en el §5). Mientras se usa el temporizador, muestra «Temporizador: Activado» |
| «Eventos: Desactivado» | Tóquelo para ver «¿Mostrar los eventos de hoy sobre las fotos?» y elija «No mostrar» o «Mostrar los eventos de hoy». Para mostrarlos, elija también de qué cuenta de Google son («Eventos de hoy» en el §5). Mientras se muestran, aparece «Eventos: Activado (nombre de la cuenta)» |
| «Iniciar presentación» | Tóquelo para iniciar la presentación (§5). Solo se puede tocar cuando termina el recuento y hay al menos una foto o un vídeo |
| «Acerca de esta aplicación» | Tóquelo para ver el nombre y la versión de la aplicación (como «ReusePhotoFrame 0.3.0») y una lista con «Manual de usuario» y «Política de privacidad». Al elegir uno se abre la página de ese documento (en Internet) en el navegador del dispositivo, en el mismo idioma que las pantallas de la aplicación. En dispositivos sin una aplicación que pueda abrir la página, muestra «No hay ninguna aplicación que pueda abrir la página. Abra lo siguiente en el navegador de otro dispositivo» con la dirección de la página. **En dispositivos anteriores a Android 7.1, antes de abrirla muestra «Es posible que el navegador de este dispositivo no pueda abrir la página (puede mostrar «La conexión no es privada»). Las versiones antiguas de Android no pueden verificar el certificado de la página; no es un fallo de esta aplicación. Si no se abre, abra lo siguiente en el navegador de un smartphone o un ordenador» con la dirección. «Abrir» abre el navegador** (§6) |

<img src="images/about.png" width="300" alt="Tras tocar Acerca de esta aplicación. El título muestra ReusePhotoFrame 0.3.0 y la lista muestra Manual de usuario y Política de privacidad">

Elija el orden entre estos 3. Por defecto, Aleatorio.

| Orden | Cómo se ordena |
|---|---|
| Aleatorio | Un orden al azar. Nada se repite hasta que cada elemento se ha mostrado una vez (una vuelta). Tras cada vuelta, el orden se vuelve a mezclar |
| Por fecha de captura | De la más antigua a la más reciente por fecha de captura. Si la foto no tiene fecha de captura, se usa la fecha del archivo. Los vídeos usan la fecha del archivo |
| Por nombre | Agrupado por carpeta, en orden de nombre de carpeta. Dentro de una carpeta, en orden de nombre de archivo. Los números se ordenan como números (IMG_2 antes que IMG_10). Las carpetas dentro de una carpeta van después de las fotos de esa carpeta. Las fotos del NAS van después de las del dispositivo. El orden entre almacenamientos (interno y tarjeta SD), y entre carpetas añadidas con «Añadir carpeta» en Android 11 y posteriores, puede no seguir los nombres (cada uno sigue agrupado por carpeta) |

Elija la transición de fotos entre estas 6. Por defecto, Fundido.

| Transición | Cómo cambia la foto |
|---|---|
| Ninguna | La siguiente foto aparece al instante |
| Fundido | La siguiente foto aparece suavemente sobre la anterior |
| Deslizar | La siguiente foto entra por la derecha y empuja la anterior hacia la izquierda |
| Zoom | Cambia con un fundido y luego se agranda lentamente mientras se muestra (los bordes de la foto se recortan un poco) |
| Giro | La foto anterior gira y desaparece, y la siguiente entra girando desde el reverso |
| Al azar | En cada cambio elige uno entre Fundido, Deslizar, Zoom y Giro |

- El movimiento dura menos de un segundo. **No hay movimiento al pasar a un vídeo o al salir de uno** (la foto que sigue a un vídeo entra desde una pantalla negra). Tampoco hay movimiento cuando solo se muestra una foto
- Al elegir Por fecha de captura, aparece «Para ordenar por fecha de captura, primero se leen las fechas de las fotos, así que la presentación puede tardar en empezar». Como se abre cada foto para leer su fecha de captura, en dispositivos antiguos con muchas fotos puede quedarse mucho tiempo en «Leyendo fotos…»
- El orden, el tiempo de visualización y la transición elegidos se aplican al instante (no hay botón «Aceptar»). Se aplican a la presentación en cuanto vuelve a ella
- La pantalla no se apaga mientras esta pantalla está abierta (para que el dispositivo pueda quedarse como marco de fotos)
- Las ubicaciones, el orden, el tiempo de visualización, la transición, el temporizador y los eventos elegidos se conservan al cerrar la aplicación

## 4. Elegir las carpetas de fotos y vídeos
{: id="4-elegir-las-carpetas-de-fotos-y-vídeos"}

Toque «**Elegir carpetas de fotos y vídeos**» en la pantalla de ajustes para abrir la **pantalla del árbol de carpetas**.
Igual que en la pantalla en la que se eligen las funciones que se instalan al instalar un programa en un ordenador, **marque las carpetas que se mostrarán en la presentación. Puede elegir tantas como quiera.**

En la parte superior de la pantalla dice «Marque las carpetas que se mostrarán en la presentación. También se muestran las carpetas que hay debajo de una carpeta marcada (incluso las creadas más tarde). Toque un nombre para abrirlo».

```
  Elegir carpetas de fotos y vídeos
  ──────────────────────────
  − [▪] Almacenamiento del dispositivo
      ＋ [ ] Alarms
      − [▪] DCIM
          ＋ [✓] Camera
          ＋ [ ] Screenshots
      ＋ [✓] Pictures
      ＋ [✓] \\nas\photos
  [ Añadir carpeta ] [ Añadir NAS ] [ Usar estas ]
```

(«Añadir carpeta» solo aparece en Android 11 y posteriores. «Añadir NAS» aparece en todas las versiones)

En un dispositivo con Android 9, se ha marcado «Samples» dentro de «Pictures». «Mountains», «Sea» y «Flowers» dentro de «Samples» también quedan marcadas, y «Pictures», arriba, queda marcada en parte (un cuadradito dentro).

<img src="images/tree.png" width="300" alt="La pantalla del árbol de carpetas con Samples marcada">

### Cómo marcar las carpetas
{: id="cómo-marcar-las-carpetas"}

| Acción | Qué ocurre |
|---|---|
| Tocar el cuadrado (casilla) | Se marcan esa carpeta y todas las que tiene debajo. Al volver a tocar, se desmarcan todas |
| Tocar el nombre de una carpeta | Abre o cierra las carpetas que tiene debajo («＋»: se puede abrir; «−»: está abierta) |
| Tocar «**Usar estas**» | Conserva las carpetas elegidas y vuelve a la pantalla de ajustes |
| Botón Atrás | Vuelve a la pantalla de ajustes sin cambiar nada |

Hay 3 tipos de marca.

| Aspecto | Significado |
|---|---|
| [✓] Marca de verificación | Esta carpeta y todas las que tiene debajo se muestran en la presentación |
| [ ] Vacía | No se muestran ni esta carpeta ni las que tiene debajo |
| [▪] Cuadradito dentro | Solo se muestran algunas de las carpetas que tiene debajo |

- **Las carpetas que cree más tarde debajo de una carpeta marcada también se muestran.** Por ejemplo, si «Viajes» está marcada y más tarde crea «2027» dentro con fotos, también se muestran. Desmarque las carpetas de debajo que no quiera mostrar (las carpetas creadas más tarde se muestran hasta que las desmarque)
- Las carpetas cuyo nombre empieza por «.» (como `.thumbnails`, donde se guardan las miniaturas) no aparecen en el árbol ni en la presentación
- Las carpetas se pueden abrir hasta 8 niveles por debajo de la parte superior

### En Android 4.3 a 10
{: id="en-android-43-a-10"}

1. En Android 6.0 a 10, antes de que se abra el árbol, se le pregunta «**¿Permitir el acceso a fotos y contenido multimedia?**» (la redacción varía según el modelo). **Toque «Permitir»**

   <img src="images/permission.png" width="400" alt="La pantalla que pregunta si se permite el acceso a las fotos (Android 9)">

   - Si no lo permite, muestra «Sin permiso para leer fotos, no se pueden leer las carpetas de este dispositivo. Aun así, puede añadir carpetas compartidas de un NAS» y el árbol se abre sin las carpetas del dispositivo. Si solo usa un NAS, no hace falta permitirlo. Para usar las carpetas del dispositivo, vea el §6
   - En Android 4.3 a 5.1 no se pregunta (se decidió al instalar la aplicación)
2. En la parte superior del árbol aparece «**Almacenamiento del dispositivo**». Si hay tarjeta SD, también aparece «**Tarjeta SD, etc. (/storage/…)**»
3. Marque las carpetas que se mostrarán en la presentación y toque «**Usar estas**»

### En Android 11 y posteriores
{: id="en-android-11-y-posteriores"}

Desde Android 11, las aplicaciones no pueden mirar libremente dentro del dispositivo. Por eso, **primero se añade una carpeta principal y luego se eligen en el árbol las carpetas que tiene debajo.**

1. Al principio muestra «Añada una carpeta con fotos con «Añadir carpeta» o «Añadir NAS»». Toque «**Añadir carpeta**» (para un NAS, vea «Añadir una carpeta compartida de un NAS» más abajo)
2. Se abre la pantalla de archivos de Android (su aspecto varía según el modelo y la versión). En el menú de la parte superior izquierda (≡), elija el almacenamiento interno o la tarjeta SD
3. Abra la carpeta que será la carpeta principal (como `DCIM` o `Pictures`) y toque «**Usar esta carpeta**» abajo
4. Cuando se le pregunte «¿Permitir que ReusePhotoFrame acceda a los archivos de ○○?», toque «**Permitir**»
5. De vuelta en el árbol, la carpeta añadida aparece **ya marcada**. Abra las carpetas de debajo y desmarque las que no quiera mostrar
6. Puede añadir otras carpetas principales con «Añadir carpeta» del mismo modo (por ejemplo, `DCIM` y `Pictures`)
7. Toque «**Usar estas**»

- **No se puede añadir una carpeta por encima o por debajo de una carpeta ya añadida** (para evitar que las mismas fotos se muestren dos veces, o que se sigan mostrando tras desmarcarlas). Si lo intenta, aparece uno de estos mensajes
  - La misma carpeta: ««Pictures» ya se ha añadido»
  - Una carpeta dentro de una carpeta añadida: ««Pictures/Trip» está dentro de la carpeta «Pictures», que ya se ha añadido. Márquela debajo de «Pictures»» → abra «Pictures» en el árbol y marque «Trip»
  - Una carpeta que contiene una carpeta añadida: ««Pictures» contiene la carpeta «Pictures/Trip», que ya se ha añadido. Quite primero «Pictures/Trip» manteniéndola pulsada y después añada esta»
- **Para quitar una carpeta principal**, mantenga pulsado su nombre. Cuando se le pregunte «¿Quitar «○○» de la lista?», toque «**Quitar**»
- En Android 11 y posteriores, **la raíz del almacenamiento interno y la carpeta «Download» no pueden ser carpetas principales** (una norma de Android). Añada en su lugar una carpeta que esté debajo
- Esta aplicación solo puede leer **las carpetas principales añadidas (y las que tienen debajo)**. No lee fotos de otras carpetas

### Añadir una carpeta compartida de un NAS
{: id="añadir-una-carpeta-compartida-de-un-nas"}

Las fotos de una **carpeta compartida** de un NAS (u ordenador) de casa también se pueden añadir como ubicación de fotos. Funciona igual en todas las versiones de Android. El dispositivo y el NAS deben estar conectados al **mismo Wi-Fi (red local de casa)**.

1. Toque «**Añadir NAS**» en la pantalla del árbol
2. En la pantalla «**Carpeta compartida del NAS**», escriba 3 cosas (si no conoce el nombre del NAS, vea «Buscar NAS en la red local» más abajo)

   <img src="images/nas.png" width="300" alt="La pantalla Carpeta compartida del NAS, con la carpeta compartida escrita después de smb:// y un nombre de usuario escrito. Debajo, Buscar NAS en la red local">

   - El campo después de «smb://» (que muestra «p. ej., nas/photos»): el nombre (o la dirección IP) del NAS y el nombre de la carpeta compartida. **Delante del campo ya aparece `smb://`, así que no hace falta escribir `smb://`** (se lee aunque lo escriba. También vale la forma de Windows, `\\nas\photos`). Para empezar en una carpeta dentro de la carpeta compartida, continúe, por ejemplo `nas/photos/2024`
   - «Nombre de usuario (vacío para invitado)»: el nombre de usuario del NAS. Para invitado (una carpeta compartida que cualquiera puede leer), déjelo vacío. Si hay un dominio de Windows, `dominio\usuario`
   - «Contraseña»: la contraseña de ese usuario
   - Teclados japoneses: si se cuela como separador un «／», «＼», «￥» o «・» de ancho completo, aparece debajo del campo «Contiene un «／», «＼», «￥» o «・» de ancho completo. Si quería un separador, use una «/» normal (si forma parte del nombre de una carpeta, déjelo así)». La aplicación no lo cambia (estos caracteres pueden usarse en nombres de carpeta). Si quería un separador, cámbielo por la «/» normal

   **Si no conoce el nombre del NAS**, escriba primero el nombre de usuario y la contraseña y toque «**Buscar NAS en la red local**».

   1. Aparece «Buscando NAS en la red local…» y se buscan NAS en el mismo Wi-Fi (unos 5 segundos)
   2. Elija el NAS en la lista «**NAS encontrados**» (un NAS que anuncia su nombre aparece por su nombre; los demás, por su dirección IP, como `192.168.1.20`)
   3. Aparece «Leyendo carpetas compartidas…» y luego la lista «**Carpetas compartidas de «nas»**». Elija la carpeta compartida con las fotos y se escribirá en el campo de arriba como `nas/photos`
   4. Siga con «**Conectar**»

   - Si aparece «No se encontró ningún NAS. Compruebe que el NAS está encendido y que este dispositivo está en el mismo Wi-Fi. Aun así, puede conectarse a un NAS no encontrado escribiendo su nombre o dirección», compruebe la alimentación del NAS y el Wi-Fi y vuelva a tocar. Si el NAS sigue sin aparecer, escriba a mano su nombre o su dirección IP
   - Si aparece «No se pudo leer la lista de carpetas compartidas de «nas». Escriba el nombre de usuario y la contraseña y vuelva a buscar, o escriba el nombre de la carpeta compartida en el campo después del nombre», el campo ya contiene `nas/`. Muchos NAS piden nombre de usuario y contraseña para mostrar sus carpetas compartidas; escríbalos y vuelva a buscar, o escriba el nombre de la carpeta compartida después de `nas/` en el campo
   - Si aparece ««nas» no tiene carpetas compartidas para elegir. Si conoce el nombre de la carpeta compartida, escríbalo en el campo después del nombre», ese dispositivo no tiene carpetas compartidas que mostrar (puede que no sea un NAS, sino una impresora o un ordenador). Elija otro NAS o escriba el nombre de la carpeta compartida después de `nas/` en el campo
3. Toque «**Conectar**». Aparece «Conectando con el NAS…» y se lee el NAS una vez para comprobarlo (puede tardar unos 15 segundos)
4. Si se puede leer, aparece en el árbol como `\\nas\photos`, **ya marcado**. Abra las carpetas de debajo y desmarque las que no quiera mostrar (igual que con las carpetas del dispositivo)
5. Toque «**Usar estas**»

- Abrir carpetas del NAS tarda un momento porque se leen del NAS (mientras se leen, aparece «…» en lugar de «＋»)
- Si no se puede acceder al NAS, aparece «(no accesible)» después de su nombre. Encienda el NAS y toque el nombre para volver a leerlo
- **Si cambia el nombre de usuario o la contraseña**, mantenga pulsado el nombre del NAS y elija «**Cambiar nombre de usuario y contraseña**». La ubicación de la carpeta compartida no se puede cambiar; para cambiarla, toque «**Quitar**» y vuelva a añadirla
- No se puede añadir una carpeta compartida por encima o por debajo de un NAS añadido (como `nas/photos/2024` después de `nas/photos`). Se avisa con los mismos mensajes que para las carpetas del dispositivo (como ««`\\nas\photos`» ya se ha añadido»)
- Se puede leer un NAS que hable SMB1, SMB 2.0.2 o 2.1 (NAS domésticos normales, carpetas compartidas de Windows, Samba). Un NAS configurado para aceptar solo SMB3 no se puede leer

Mensajes que aparecen cuando algo falla.

| Lo que se muestra | Qué hacer |
|---|---|
| No se puede leer cómo está escrita la carpeta compartida. Escríbala como nombre del dispositivo/carpeta compartida (p. ej., nas/photos) | Solo se escribió el nombre del NAS, sin el nombre de la carpeta compartida (como `nas`). Escriba también el nombre de la carpeta compartida. «**Editar**» vuelve con lo que escribió |
| No se pudo conectar con «`\\nas\photos`». Compruebe el nombre de la carpeta compartida, el nombre de usuario y la contraseña, así como la alimentación del NAS y el Wi-Fi | Una errata en el nombre, una contraseña incorrecta, el NAS está apagado o el dispositivo está en otro Wi-Fi. Compruebe que un ordenador puede abrir el mismo nombre y toque «Editar» |

**Sobre la contraseña**: la contraseña que escribe se guarda dentro de esta aplicación (en un lugar que otras aplicaciones no pueden leer). Sin embargo, no está cifrada (las versiones antiguas de Android no tienen un lugar seguro para las claves). **Recomendamos crear en el NAS un usuario que solo pueda leer la carpeta compartida de fotos e iniciar sesión con ese usuario** (§7).

## 5. Presentación
{: id="5-presentación"}

Al abrir la aplicación (la primera vez, al tocar «**Iniciar presentación**» en la pantalla de ajustes), las fotos ocupan la pantalla y cambian a la siguiente en cada tiempo de visualización (10 s por defecto; para el movimiento al cambiar, vea «Transición» en el §3. Por defecto, Fundido). Cuando le toca a un vídeo, se reproduce ahí mismo.

- Alrededor de la foto todo es negro. Se conservan las proporciones de la foto (se muestra tan grande como cabe en la pantalla). Las fotos tomadas con el dispositivo en vertical se muestran en vertical
- El orden es el elegido en la pantalla de ajustes (Aleatorio por defecto; §3). Tras una vuelta (cada foto mostrada una vez), vuelve a empezar desde el principio (en Aleatorio, con un orden nuevo)
- **Las fotos añadidas más tarde a las ubicaciones se muestran desde la siguiente vuelta** (las ubicaciones se vuelven a leer tras cada vuelta)
- La pantalla no se apaga durante la presentación. Las barras de la parte superior e inferior (el reloj y el botón «Atrás») se ocultan. Deslice desde el borde hacia dentro para mostrarlas un momento
  - En Android 4.3, al tocar la pantalla aparecen las barras. Se vuelven a ocultar tras unos 3 segundos
- **Toque la pantalla para mostrar el menú abajo** (desaparece tras unos 5 segundos o al volver a tocar). En Android 4.3, el primer toque solo muestra las barras; vuelva a tocar

<img src="images/slideshow-menu.png" width="480" alt="El menú que aparece tras tocar la pantalla durante la presentación (dispositivo en horizontal)">

| Menú | Qué ocurre |
|---|---|
| «**Ajustes**» | Abre la pantalla de ajustes. Tras cambiar las ubicaciones, el orden, el tiempo de visualización o la transición, toque «Iniciar presentación» (o «Atrás») para volver a la presentación |
| «**Terminar presentación**» | Termina la presentación y cierra la aplicación |

- Pulsar «Atrás» también cierra la aplicación (si las barras están ocultas, deslice primero desde el borde para mostrarlas)
- Si apaga y enciende la pantalla con el botón de encendido, **la presentación sigue donde estaba**. Si cierra y vuelve a abrir la aplicación, empieza desde el principio (en Aleatorio, con un orden nuevo). También empieza desde el principio si cambia las ubicaciones o el orden en la pantalla de ajustes. Si solo cambia el tiempo de visualización, sigue donde estaba

### Vídeos
{: id="vídeos"}

- Los vídeos **se reproducen hasta el final** antes de pasar al siguiente (el tiempo de visualización no los corta). Al terminar un vídeo, su último fotograma queda fijo hasta la siguiente foto
- **No hay sonido**
  - En Android 8.0 y posteriores, la música que suena en otra aplicación sigue sonando. Hasta Android 7.1, la música se detiene cuando empieza un vídeo
- **Los vídeos que no se pueden reproducir se omiten** (como los vídeos H.265 de smartphones nuevos en dispositivos antiguos; §1). Los vídeos que no empiezan, o que se quedan parados 20 segundos, también se omiten
- Se conservan las proporciones (tan grande como cabe en la pantalla, con negro alrededor)
- Si solo hay un vídeo en las ubicaciones, se repite

### Fotos y vídeos del NAS
{: id="fotos-y-vídeos-del-nas"}

- Las fotos de un NAS añadido en el §4 se muestran igual que las fotos de las carpetas del dispositivo (mismo orden y mismo tiempo de visualización). Como se leen del NAS, tardan más en leerse que las fotos del dispositivo. La siguiente foto se lee por adelantado, así que normalmente no hay que esperar
- **Los vídeos del NAS se reproducen igual que los del dispositivo** (sin sonido; al terminar, el siguiente elemento). Se reproducen mientras se leen del NAS, sin copiarse al dispositivo (no se usa almacenamiento del dispositivo). Con un Wi-Fi lento puede tardar un momento en empezar. Si la reproducción no avanza durante 20 segundos, se omite
- **Si deja de poder accederse al NAS** (el NAS se apagó o está en reposo, o se cortó el Wi-Fi), **se omiten las fotos y vídeos de ese NAS y la presentación continúa solo con las fotos de las carpetas del dispositivo**. Tras cada vuelta la aplicación se vuelve a conectar al NAS y, en cuanto está accesible, sus fotos y vídeos vuelven a mostrarse
- Si las fotos solo están en un NAS y no se puede acceder a él, aparece «No se puede acceder al NAS. Compruebe la alimentación del NAS y el Wi-Fi. Las fotos aparecerán en cuanto esté accesible». La aplicación se vuelve a conectar cada minuto, así que en cuanto encienda el NAS la presentación empieza sola

Mensajes que aparecen.

| Lo que se muestra | Significado |
|---|---|
| Leyendo fotos… | La presentación acaba de empezar y se están leyendo las ubicaciones. En dispositivos antiguos con muchas fotos tarda un poco |
| No hay fotos ni vídeos para mostrar. Toque la pantalla y vuelva a elegir las carpetas desde «Ajustes» | No hay fotos ni vídeos en las ubicaciones, o ninguno se puede leer (reproducir). La aplicación los vuelve a leer cada minuto, así que si las fotos vuelven (por ejemplo, al volver a insertar la tarjeta SD), la presentación empieza sola. Vea el §6 |
| No se puede acceder al NAS. Compruebe la alimentación del NAS y el Wi-Fi. Las fotos aparecerán en cuanto esté accesible | No hay fotos ni vídeos que mostrar en las carpetas del dispositivo, y tampoco se pueden leer las ubicaciones del NAS (no se puede acceder al NAS, se cambió el nombre de una carpeta del NAS o se eliminó, o se cambió la contraseña del NAS). La aplicación se vuelve a conectar cada minuto. Vea el §6 |
| No se pueden abrir las carpetas porque falta el permiso para leer fotos | En Android 6.0 a 10, se retiró el permiso en los «Ajustes» del dispositivo. Vea el §6 |
| Detenido por el temporizador. Las fotos volverán a la hora de inicio | Es la franja de parada del temporizador y la pantalla está negra. Solo aparece junto con el menú al tocar la pantalla («Temporizador» más abajo) |

### Temporizador (detener e iniciar a horas fijas)
{: id="temporizador-detener-e-iniciar-a-horas-fijas"}

Puede detener la presentación por la noche o mientras está fuera. Toque «**Temporizador: Desactivado**» en la pantalla de ajustes para abrir la **pantalla del temporizador**.

<img src="images/timer.png" width="300" alt="La pantalla del temporizador con Usar el temporizador marcado y los días entre semana con dos franjas, 6:30–8:00 y 18:00–22:00. Como es un dispositivo HUAWEI, aparece el botón para abrir los ajustes de inicio automático">

En la parte superior de la pantalla dice «Para cada día de la semana, elija las franjas horarias en que se muestra la presentación. Toque una franja para elegir la hora de inicio y la de fin (hasta 4 al día). A la hora de fin, la pantalla se pone negra y se apaga tras el tiempo de espera de pantalla del dispositivo. A la hora de inicio, la pantalla se enciende y vuelven las fotos. Si la hora de fin es anterior a la de inicio, la presentación sigue hasta esa hora del día siguiente».

| Acción | Qué ocurre |
|---|---|
| Marcar «**Usar el temporizador**» | El temporizador se aplica. Si se desmarca, la presentación se muestra a cualquier hora (desmarcado por defecto) |
| Marcar un día de la semana (Domingo, Lunes, Martes, Miércoles, Jueves, Viernes, Sábado) | Solo los días marcados empieza la presentación a la hora de inicio. Los días desmarcados queda detenida todo el día |
| Las franjas a la derecha del día («**7:00–22:00**», o con dos franjas «**6:30–8:00, 18:00–22:00**») | Tóquelas para abrir la **pantalla de franjas horarias** de ese día (como «Franjas horarias: Lunes») (abajo). Por defecto, todos los días empiezan a las 7:00 y se detienen a las 22:00 |

En la **pantalla de franjas horarias**, elija las franjas en que se muestra la presentación ese día y aplique las mismas franjas a otros días.

<img src="images/timer-day.png" width="300" alt="La pantalla de franjas horarias. Dos franjas, 6:30–8:00 y 18:00–22:00, elegidas para el lunes, y Entre semana tocado para marcar de martes a viernes">

En la parte superior de la pantalla dice «Toque la hora de inicio y la de fin para elegirlas. Con «Añadir franja» puede tener hasta 4 al día».

| Acción | Qué ocurre |
|---|---|
| «**Inicio 6:30**», «**Fin 8:00**» | Tóquelo para abrir el selector de hora. Gire hasta la hora (formato de 24 horas) y toque «Listo» («Aceptar» en versiones nuevas) para cambiar la hora en esta pantalla. Si lo cierra con «Atrás» o tocando fuera, la hora no cambia |
| «**Eliminar**» | Elimina esa franja. No se puede tocar cuando solo hay una franja (para no mostrar la presentación ese día, desmarque el día en la pantalla del temporizador) |
| «**Añadir franja**» | Añade una franja (una hora a partir de la hora de fin de la franja que termina más tarde). Después, vuelva a elegir sus horas. **Hasta 4 al día**; con 4 ya no se puede tocar |
| Marcar días en «**Mismas franjas para**» | Las mismas franjas se aplican también a los días marcados (sus franjas anteriores se sustituyen. Los días que estaban desmarcados pasan a usarse) |
| «**Entre semana**», «**Fin de semana**» | Marca a la vez los días entre semana (de lunes a viernes) o el fin de semana (sábado y domingo). Si ya están todos marcados, los desmarca a la vez |
| «**Guardar**» | Aplica las franjas a este día y a los días marcados, y vuelve a la pantalla del temporizador |
| «**Cancelar**», «Atrás» | Vuelve a la pantalla del temporizador sin cambiar nada |

Las franjas se ordenan por hora de inicio. Si elige dos veces la misma franja, se unen en una. Las franjas pueden solaparse (la presentación se muestra mientras esté dentro de cualquiera de ellas).

Mientras la pantalla de franjas horarias está abierta, la aplicación no pasa a la presentación ni siquiera a la hora de inicio (para que no se pierdan las franjas que está eligiendo). Al volver con «Guardar» o «Cancelar», se muestra la presentación si está dentro de una franja de inicio. Si deja la pantalla abierta, la presentación no empieza mientras tanto, así que vuelva cuando termine.

El selector de hora (Android 9. En Android 4.3, los números se giran hacia arriba y hacia abajo).

<img src="images/timer-picker.png" width="300" alt="El selector de hora">

- **Por ejemplo, para mostrarla solo por la mañana y por la noche** (imagen de arriba): en la pantalla de franjas horarias del lunes, ponga «Inicio 6:30» y «Fin 8:00», toque «Añadir franja» y ponga la franja añadida en «Inicio 18:00» y «Fin 22:00». Toque «Entre semana» y luego «Guardar» para aplicar lo mismo de lunes a viernes. Queda detenida de 8:00 a 18:00 y de 22:00 a 6:30 de la mañana siguiente
- **Si la hora de fin es anterior a la de inicio, la franja pasa la medianoche.** Por ejemplo, si pone el viernes «Inicio 18:00» y «Fin 1:00», se muestra hasta la 1:00 del sábado. Si la hora de inicio y la de fin son iguales, se muestra durante 24 horas desde esa hora
- Las franjas elegidas se aplican en cuanto vuelve a la presentación
- **A la hora de fin, la presentación se detiene y la pantalla se pone negra.** Después, la pantalla se apaga cuando pasa el **tiempo de espera de la pantalla (suspensión)** de «Ajustes» → «Pantalla» del dispositivo (el nombre varía según el modelo). Si el tiempo de espera está en «Nunca», la pantalla negra sigue encendida. Póngalo entre 1 y 30 minutos
- Si toca la pantalla mientras está detenida, aparecen el menú y «Detenido por el temporizador. Las fotos volverán a la hora de inicio»
- **A la hora de inicio (con dos o más franjas, en cada hora de inicio), la pantalla se enciende aunque estuviera apagada, y se muestra la presentación.** Aunque haya cerrado la aplicación con «Terminar presentación» o esté usando otra aplicación, a la hora de inicio aparece la pantalla de la presentación. Si la pantalla está encendida, sigue donde estaba
- **Se muestra sobre la pantalla de bloqueo.** Las fotos se ven sin desbloquear (aunque haya un PIN). Si toca la pantalla y elige «Ajustes» en el menú, se le pide desbloquear
- **Al encender el dispositivo (también tras un corte de luz), se muestra la presentación si está dentro de una franja de inicio** (sobre la pantalla de bloqueo). Si está dentro de una franja de parada, no se muestra; la pantalla se enciende y la muestra en la siguiente hora de inicio. Si no se usa el temporizador, no se muestra al encender el dispositivo (ábrala desde la lista de aplicaciones)
  - En Android 7.0 y posteriores, en dispositivos con PIN en la pantalla de bloqueo, no se muestra tras encender hasta que el dispositivo se desbloquea una vez
  - En Android 10 y posteriores, no se muestra si no se permite «Mostrar sobre otras aplicaciones» (abajo) (si se permite, la pantalla se enciende en la siguiente hora de inicio)
  - **En algunos modelos, como HUAWEI, la función de ahorro de batería del dispositivo no deja que las aplicaciones se abran al encenderlo.** Así, la presentación no aparece al encender el dispositivo, y **la pantalla tampoco se enciende en la siguiente hora de inicio** (hasta que se abre la aplicación una vez). En HUAWEI (Android 9), en «Ajustes» → «Batería» → «Inicio de aplicaciones» del dispositivo, desactive el interruptor de «ReusePhotoFrame» (pasa a «Administrar manualmente»), deje activado «Inicio automático» en el cuadro que aparece y toque «Aceptar». En otros modelos, si hay un ajuste llamado «Inicio automático», «Inicio en segundo plano» o similar, permita esta aplicación
  - Según el modelo, la presentación puede tardar unos 2 minutos en aparecer tras encender el dispositivo (alrededor de 1 minuto y 40 segundos en un HUAWEI con Android 9)
- **Para encender la pantalla a la hora de inicio, hay que permitir algunas cosas en los ajustes del dispositivo** (Android 10 y posteriores). Si falta algo, la pantalla del temporizador muestra «Para encender la pantalla a la hora de inicio, permita lo siguiente en los ajustes del dispositivo (toque para abrir los ajustes)» con los botones de abajo. Toque un botón, permita esta aplicación en la pantalla que se abre y vuelva a la pantalla del temporizador con «Atrás»; el mensaje desaparece

  | Botón | Qué permite |
  |---|---|
  | «Mostrar sobre otras aplicaciones» | Android 10 y posteriores. Sin él, la pantalla no se abre a la hora de inicio (aunque la aplicación siguiera abierta y la pantalla se apagara). Tampoco se abre al encender el dispositivo. En Android 11 y posteriores, el botón abre una lista de aplicaciones: busque «ReusePhotoFrame», tóquela y permítala |
  | «Alarmas y recordatorios» | Android 12 y posteriores. Sin él la presentación empieza igualmente, pero puede llegar con unos minutos de retraso |

- **En dispositivos HUAWEI, HONOR, Xiaomi, OPPO, realme, OnePlus y vivo, mientras se usa el temporizador, la pantalla del temporizador muestra «En este modelo, los ajustes de ahorro de batería pueden impedir que la presentación aparezca tras reiniciar y que la pantalla se encienda a la hora de inicio. En la pantalla que se abre, permita el inicio automático de esta aplicación (en HUAWEI, en «Inicio de aplicaciones», desactive el interruptor de esta aplicación, deje activado «Inicio automático» y toque «Aceptar»). Si ya lo permitió, puede dejarlo así» con el botón «Abrir ajustes de inicio automático»** (vea «Inicio de aplicaciones» de HUAWEI más arriba). El botón abre la pantalla de ajustes de inicio automático del dispositivo («Inicio de aplicaciones» en HUAWEI). Permita esta aplicación y vuelva a la pantalla del temporizador con «Atrás». Si en su modelo no se puede abrir esa pantalla, se abre en su lugar la pantalla «Información de la aplicación» de esta aplicación; busque ahí un elemento como «Batería»
  - La aplicación no puede saber si lo permitió, así que **el mensaje sigue apareciendo aunque lo haya permitido**. Si lo permitió, puede dejarlo así
  - En HUAWEI (Android 9), en la lista «Inicio de aplicaciones» que se abre, desactive el interruptor de «ReusePhotoFrame» (pasa a «Administrar manualmente»), deje activado «Inicio automático» en el cuadro que aparece y toque «Aceptar»
  - En OPPO (Android 16), el botón abre la pantalla «Información de la aplicación». En el único dispositivo probado, con los dos elementos de la tabla anterior permitidos, la pantalla se encendió a la hora de inicio y la presentación apareció unos 2 minutos después de encender el dispositivo, sin necesidad de cambiar nada aquí

- En Android 5.0 y posteriores, mientras se usa el temporizador, aparece un icono de despertador en la barra de estado (la siguiente hora de inicio)
- El temporizador funciona con el reloj del dispositivo. Compruebe que la fecha, la hora y la zona horaria del dispositivo son correctas
- **La aplicación no apaga ni enciende el propio dispositivo** (las aplicaciones no pueden). El dispositivo puede quedarse enchufado mientras la presentación está detenida

### Eventos de hoy (Google Calendar)
{: id="eventos-de-hoy-google-calendar"}

**Los eventos, aniversarios y cumpleaños de hoy de Google Calendar se pueden mostrar en un recuadro semitransparente en la parte superior derecha de las fotos.** Por defecto no se muestran.

1. Toque «**Eventos: Desactivado**» en la pantalla de ajustes y elija «**Mostrar los eventos de hoy**»
2. En Android 6.0 y posteriores, se le pide permiso para leer el calendario. Toque «Permitir»
3. Aparece «**¿De qué cuenta de Google se muestran los eventos?**» con la lista de las cuentas de Google de este dispositivo. **Basta con tocar la cuenta con los eventos que quiere mostrar**
4. Para mostrar los eventos de una cuenta que no está en la lista, toque «**Añadir una cuenta de Google (iniciar sesión)**» al final de la lista. Se abre la pantalla «Añadir cuenta» de Android; inicie sesión en Google allí. Al volver a esta pantalla con «Atrás», la lista vuelve a aparecer

- Si no hay ninguna cuenta de Google en el dispositivo, aparece «No hay ninguna cuenta de Google que sincronice un calendario en este dispositivo. Inicie sesión con una cuenta de Google. Justo después de iniciar sesión, espere un poco a que se sincronice el calendario y vuelva a elegir». Toque «Añadir una cuenta de Google (iniciar sesión)» e inicie sesión
- **Justo después de iniciar sesión, los eventos pueden tardar unos minutos en llegar al dispositivo (sincronizarse).** Si la cuenta no aparece en la lista, espere un poco y luego toque «Eventos: Desactivado» y vuelva a elegir
- **En dispositivos con Android 4.3, es posible que no se pueda añadir una cuenta de Google nueva** (en el único dispositivo que probamos, no se pudo iniciar sesión en la pantalla de inicio de sesión de Android; 2026-12-10). Se pueden mostrar los eventos de una cuenta que ya esté en el dispositivo
- Se leen los eventos que llegaron al dispositivo mediante **la sincronización de la cuenta de Google del dispositivo**. Esta aplicación no va a Internet a leerlos. En «Ajustes» → «Cuentas» del dispositivo, compruebe que la sincronización de «Calendario» está activada para esa cuenta
- **Los eventos añadidos en Google Calendar pueden no llegar solos al dispositivo.** En tabletas antiguas, la sincronización automática puede estar desactivada o parada desde hace tiempo (en los dispositivos con Android 4.3 y 9 que probamos, los eventos no llegaron hasta sincronizar a mano). Abra «Ajustes» → «Cuentas» → «Google» → esa cuenta y toque «Sincronizar ahora» para recibirlos. Si coloca el dispositivo como marco de fotos, **active la sincronización automática** en «Ajustes» → «Cuentas»
- Solo se muestran los calendarios de la cuenta elegida que están configurados para «mostrarse» en la aplicación Google Calendar. Para ocultar un calendario, desactive su visualización en la aplicación de calendario

El recuadro de la parte superior derecha muestra elementos como estos.

| Lo que se muestra | Significado |
|---|---|
| Todo el día Cumpleaños | Un evento de todo el día (aniversarios, cumpleaños, etc.; también se muestran las repeticiones anuales). Va arriba del todo |
| 10:00 Dentista | Un evento que empieza hoy a las 10:00. Ordenados por hora de inicio. **Los eventos que han terminado desaparecen** |
| Hasta 6:00 Turno de noche | Un evento que sigue desde ayer y termina hoy a las 6:00 |
| (Sin título) | Un evento sin título |
| 2 más | Si hay muchos eventos, se muestran hasta 5 y el resto solo como número |
| No se pueden mostrar los eventos porque falta el permiso para leer el calendario | En Android 6.0 y posteriores, se rechazó el permiso o se retiró en los «Ajustes» del dispositivo. Vea el §6 |

- Solo se muestran **los eventos de hoy**. Cuando cambia el día (pasada la medianoche), se sustituyen por los del día siguiente. La aplicación los vuelve a leer cada minuto, así que los eventos añadidos al calendario se muestran en cuanto llegan al dispositivo por sincronización
- Si hoy no hay eventos, no se muestra el recuadro
- No se muestran mientras el temporizador tiene detenida la presentación (pantalla negra)
- **Cuando la presentación se muestra sobre la pantalla de bloqueo a la hora de inicio del temporizador («Temporizador» en el §5), los eventos de hoy también se muestran sobre la pantalla de bloqueo.** Aunque haya un PIN en la pantalla de bloqueo, cualquiera que esté delante del dispositivo puede ver los eventos de hoy. Si hay eventos que no quiere que se vean, oculte ese calendario en la aplicación Google Calendar o elija no mostrar los eventos
- En modelos sin el sistema de calendario (aplicaciones de Google) que no pueden abrir la pantalla «Añadir cuenta», aparece «Este dispositivo no puede abrir la pantalla para añadir una cuenta de Google»

## 6. Solución de problemas
{: id="6-solución-de-problemas"}

| Qué ha pasado | Qué hacer |
|---|---|
| Aparece «No se encontraron fotos ni vídeos. Vuelva a elegir las carpetas» | Compruebe que las carpetas marcadas contienen fotos y vídeos en un formato que se pueda mostrar (§1). Marque las carpetas que sí los contienen |
| Aparece «No se encontraron fotos ni vídeos» tras actualizar el dispositivo a Android 11 | La forma de elegir carpetas hasta Android 10 deja de funcionar desde la 11. Toque «Elegir carpetas de fotos y vídeos», vuelva a añadir las carpetas con «Añadir carpeta» y toque «Usar estas». Las carpetas elegidas hasta Android 10 desaparecen entonces de la lista |
| En la pantalla de ajustes o en la presentación aparece «No se pueden abrir las carpetas porque falta el permiso para leer fotos» (Android 6.0 a 10) | Se retiró el permiso «Almacenamiento» de esta aplicación en los «Ajustes» del dispositivo. Vuelva a permitirlo como en la fila siguiente |
| Aparece «No se pueden abrir las carpetas porque falta el permiso para leer fotos» o «Sin permiso para leer fotos, no se pueden leer las carpetas de este dispositivo. Aun así, puede añadir carpetas compartidas de un NAS» (Android 6.0 a 10) | Toque de nuevo «Elegir carpetas de fotos y vídeos» y luego «Permitir». Si había elegido «No volver a preguntar», permita «Almacenamiento» en «Ajustes» → «Aplicaciones» → «ReusePhotoFrame» → «Permisos» |
| El árbol muestra «No se encontró el almacenamiento del dispositivo» (Android 4.3 a 10) | No se puede leer el almacenamiento del dispositivo. Si el dispositivo está conectado a un ordenador como «almacenamiento USB», desconéctelo. Reinicie el dispositivo |
| No aparece la tarjeta SD (Android 4.3 a 10) | En algunos modelos no se encuentra la ubicación de la tarjeta SD. Por ahora no se puede elegir; indique al desarrollador el nombre del modelo |
| Al tocar el nombre de una carpeta solo desaparece «＋» y no aparece nada | Esa carpeta ya no tiene carpetas dentro (o las normas del dispositivo no permiten mirar dentro). Si tiene fotos, basta con marcar esa carpeta |
| Tras elegir Por fecha de captura, se queda mucho tiempo en «Leyendo fotos…» | Se abre cada foto para leer su fecha de captura. Con muchas fotos tarda en dispositivos antiguos. Espere, o elija el orden Aleatorio o Por nombre en la pantalla de ajustes |
| El recuento tarda mucho | Con muchas fotos tarda en dispositivos antiguos. Desmarcar las carpetas que no se muestran lo acelera (las carpetas sin marcar no se leen) |
| No se puede tocar «Iniciar presentación» | Espere a que termine el recuento de fotos. Si después sigue sin poder tocarse, no hay fotos ni vídeos en las ubicaciones |
| La presentación muestra «No hay fotos ni vídeos para mostrar. Toque la pantalla y vuelva a elegir las carpetas desde «Ajustes»» | Se eliminaron las fotos y vídeos, se sacó la tarjeta SD, o ninguno se puede leer o reproducir. Toque la pantalla, elija «Ajustes» en el menú y compruebe el número de fotos |
| La pantalla de ajustes muestra «No se puede contar porque el NAS no está accesible. Compruebe la alimentación del NAS y el Wi-Fi» | Las fotos y vídeos solo están en un NAS y no se puede acceder a él. Compruebe la alimentación del NAS y el Wi-Fi y vuelva a abrir la pantalla de ajustes para contar (no hace falta volver a elegir las ubicaciones) |
| Aparece «(no accesible)» después del nombre del NAS | El NAS está apagado, el dispositivo no está en el Wi-Fi de casa o se cambió la contraseña del NAS. Compruebe la alimentación y el Wi-Fi y toque el nombre (para volver a leerlo). Si cambió la contraseña, mantenga pulsado el nombre y elija «Cambiar nombre de usuario y contraseña» |
| La presentación muestra «No se puede acceder al NAS. Compruebe la alimentación del NAS y el Wi-Fi. Las fotos aparecerán en cuanto esté accesible» | El NAS está apagado o en reposo, o el dispositivo no está en el Wi-Fi de casa. Cuando la alimentación y el Wi-Fi estén bien, empieza en menos de un minuto. **Si aparece aunque la alimentación y el Wi-Fi estén bien**, se cambió el nombre de una carpeta de ubicación del NAS o se eliminó, o se cambió la contraseña del NAS. Toque la pantalla, elija «Ajustes» y vuelva a elegir las carpetas de fotos y vídeos en la pantalla del árbol (para la contraseña, mantenga pulsado el nombre del NAS y elija «Cambiar nombre de usuario y contraseña»; para una carpeta, toque «Quitar» en el NAS y vuelva a añadirlo) |
| Las fotos del NAS dejan de aparecer en la presentación (solo aparecen las del dispositivo) | No se puede acceder al NAS (igual que en la fila anterior). En cuanto esté accesible, sus fotos se muestran desde la siguiente vuelta |
| La pantalla se pone negra unos 20 segundos en un vídeo del NAS y luego pasa al siguiente | La lectura desde el NAS es demasiado lenta y la reproducción no empieza. En dispositivos antiguos por Wi-Fi, los vídeos grandes (4K, etc.) pueden no leerse a tiempo. Redúzcalos (mp4 H.264 en Full HD o menos) o quítelos de las ubicaciones. Si los vídeos del dispositivo se reproducen pero los del NAS no, compruebe también que se puede acceder al NAS (filas anteriores) |
| Algunas fotos no se muestran | Las fotos dañadas y las de otros formatos (§1) se omiten. Compruebe que se abren en un ordenador |
| La pantalla se pone negra unos 20 segundos en un vídeo y luego pasa al siguiente | Hay un vídeo que no empieza (o se congela). La aplicación espera 20 segundos y lo omite. Lo vuelve a intentar en cada vuelta, así que la pantalla se pone negra cada vez. Conviértalo a mp4 H.264 o quítelo de las ubicaciones (§1) |
| La pantalla no se apaga por la noche (tras la hora de fin del temporizador) | Compruebe si la pantalla está negra. Si lo está, el tiempo de espera de la pantalla del dispositivo está en «Nunca». Póngalo entre 1 y 30 minutos en «Ajustes» → «Pantalla» («Temporizador» en el §5). Si no está negra, compruebe en la pantalla del temporizador que «Usar el temporizador» y ese día están marcados, y que la hora del dispositivo es correcta |
| La presentación no aparece al encender el dispositivo aunque esté dentro de una franja de inicio | Espere unos 2 minutos. Si sigue sin aparecer, la función de ahorro de batería del dispositivo la está deteniendo (HUAWEI, etc.). Toque «Abrir ajustes de inicio automático» en la pantalla del temporizador, o permita el «Inicio automático» de esta aplicación en «Ajustes» → «Batería» → «Inicio de aplicaciones» o similar («Temporizador» en el §5). Hasta permitirlo, abra la aplicación una vez después de encender el dispositivo, y la pantalla se encenderá desde la siguiente hora de inicio |
| La presentación no aparece por la mañana (a la hora de inicio) | En Android 10 y posteriores, compruebe si la pantalla del temporizador muestra «Para encender la pantalla a la hora de inicio…» y, si es así, toque el botón para permitirlo. Compruebe también en la pantalla del temporizador que «Usar el temporizador» y ese día están marcados, y que la hora del dispositivo es correcta |
| Tras elegir «Mostrar los eventos de hoy», no aparece la lista de cuentas o los eventos | En «Ajustes» → «Cuentas» → «Google», compruebe que la sincronización de «Calendario» está activada para esa cuenta. Justo después de iniciar sesión, espere unos minutos y vuelva a elegir. Si los eventos de hoy tampoco aparecen en la aplicación de calendario, la sincronización del dispositivo está parada; abra esa cuenta y toque «Sincronizar ahora» («Eventos de hoy» en el §5). Si los eventos aparecen en la aplicación de calendario pero no aquí, compruebe que el calendario está configurado para «mostrarse» en la aplicación de calendario |
| Aparece «No se pueden mostrar los eventos porque falta el permiso para leer el calendario» (Android 6.0 y posteriores) | Toque de nuevo «Eventos: Desactivado», elija «Mostrar los eventos de hoy» y toque «Permitir». Si había elegido «No volver a preguntar», permita «Calendario» en «Ajustes» → «Aplicaciones» → «ReusePhotoFrame» → «Permisos» |
| Los eventos no aparecen en un dispositivo antiguo (Android 4.x) | La sincronización del calendario de la cuenta de Google funcionó incluso en un dispositivo con Android 4.3 (2026-12-08). Pero si la sincronización automática está desactivada, los eventos no llegan. Actívela en «Ajustes» → «Cuentas», o toque «Actualizar» en el menú de la aplicación de calendario. Compruebe que los eventos de hoy se ven en la aplicación de calendario. Si no puede añadir una cuenta nueva, elija una que ya esté en el dispositivo («Eventos de hoy» en el §5) |
| El manual de usuario o la política de privacidad de «Acerca de esta aplicación» no se abre y aparece «La conexión no es privada» o similar (dispositivos anteriores a Android 7.1) | Los dispositivos antiguos no pueden verificar el certificado del sitio que aloja las páginas (GitHub Pages) (comprobado con Chrome en un dispositivo con Android 4.3 el 2026-12-09. No es un fallo de la aplicación; vea el aviso que aparece antes de abrirla). Abra las mismas páginas ([Manual de usuario](https://publicappssuu.github.io/ReusePhotoFrame-Docs/es/manual/), [Política de privacidad](https://publicappssuu.github.io/ReusePhotoFrame-Docs/es/privacy-policy/)) en el navegador de un smartphone o un ordenador |
| Algunos vídeos no se muestran | Los vídeos que el dispositivo no puede reproducir se omiten (§1, §5). Los dispositivos antiguos pueden no reproducir vídeos de smartphones recientes (H.265, etc.). Conviértalos a mp4 H.264 en un ordenador, por ejemplo |

## 7. Fotos e información personal
{: id="7-fotos-e-información-personal"}

Para más detalles, vea la [Política de privacidad](https://publicappssuu.github.io/ReusePhotoFrame-Docs/es/privacy-policy/) (también se puede abrir desde «Acerca de esta aplicación» en la pantalla de ajustes).

- Esta aplicación **solo lee** las fotos y vídeos. Nunca los cambia ni los elimina
- Las fotos y vídeos no se envían fuera del dispositivo (a Internet)
- Los ajustes, como las ubicaciones elegidas, no se incluyen en las copias de seguridad de Android (en la nube o al traspasar a un dispositivo nuevo). Vuelva a elegirlos en un dispositivo nuevo
- El nombre de usuario y la contraseña del NAS se guardan dentro de esta aplicación (sin cifrar; §4). Si inicia sesión con **un usuario del NAS que solo pueda leer las fotos**, las fotos del NAS no se podrán eliminar ni cambiar aunque los datos de acceso se filtren desde el dispositivo
- La aplicación solo habla con el NAS dentro de la red local de casa. No se envía nada a Internet
- Los eventos de hoy **solo se leen** del calendario del dispositivo (nunca se añaden ni se eliminan eventos). Los eventos y los nombres de cuenta no se envían fuera del dispositivo. El inicio de sesión en Google se hace en las pantallas de Android, y esta aplicación nunca ve la contraseña
- Los vídeos del NAS se reproducen a través de un relé dentro de la aplicación. El relé **solo es accesible desde dentro de este dispositivo**, así que otras aplicaciones no pueden leer lo que hay en el NAS
