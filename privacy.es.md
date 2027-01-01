# Política de privacidad

**Fecha de entrada en vigor:** 1 de enero de 2027

Zeromade se llamaba Whittle antes de la versión 2.0.0.

*Esta es una traducción que se ofrece por comodidad. En caso de discrepancia con la [versión en inglés](privacy.html), prevalecerá la versión en inglés.*

Zeromade («la aplicación», «nosotros») se basa en un principio sencillo: **tu trabajo se queda en tu dispositivo, salvo que lo compartas.** No hay cuentas, ni sincronización en la nube, ni servidores nuestros que puedan leer las apps que creas.

Para que la aplicación funcione, sí recopilamos una pequeña cantidad de **datos anónimos de uso y de fallos**. Esta política explica exactamente qué son, qué no son y quién los recibe.

## En resumen

| | |
|---|---|
| **Tus apps, su código y sus datos** | Se quedan en tu dispositivo. Si compartes una app con un enlace, guardamos durante 7 días una copia cifrada que no podemos leer. |
| **Datos anónimos de uso y de fallos** | Se recopilan a través de Google Firebase para que podamos ver qué pantallas se usan y corregir fallos. |
| **Cuentas, nombres, correo electrónico, contactos, ubicación, publicidad** | No se recopilan. Sin publicidad, sin venta de datos y sin elaboración de perfiles de usuario. |
| **Cámara, micrófono, ubicación** | Solo para las apps que añades y solo después de que lo permitas para esa app. Zeromade nunca envía nada de ello ni a nosotros ni a ningún otro sitio. |

## Lo que se queda en tu dispositivo

Todo lo que creas en Zeromade —las apps que creas o importas, su código (HTML, CSS, JavaScript), los datos que guardan esas apps, tu biblioteca y tus ajustes— se almacena **localmente, en el almacenamiento privado de la aplicación**. Nunca lo vemos. Solo se sube, cifrada, una app que decidas compartir con un enlace (consulta [Enlaces compartidos](#shared-links)).

Como tu trabajo solo existe en tu dispositivo:

- Al eliminar la aplicación se eliminan tus apps y sus datos.
- No podemos recuperar tus datos, porque nunca los hemos tenido.
- Para trasladar tu trabajo a otro dispositivo, expórtalo o compártelo tú mismo.

Las apps que instalas se sirven al visor integrado de Zeromade mediante un **servidor de vista previa exclusivamente local que se ejecuta dentro de la aplicación** (`127.0.0.1`). No es accesible desde internet y no envía nada a ninguna parte.

## Cámara, micrófono y ubicación {#camera-microphone-location}

Zeromade nunca usa por sí mismo tu cámara, tu micrófono ni tu ubicación. **Las apps que añades** pueden pedirlos mediante las mismas funciones web estándar que usa cualquier sitio web, y Zeromade se interpone:

- **Tú decides, app por app.** La primera vez que una app lo pide, Zeromade te pregunta antes a ti, indicando qué app es y qué quiere. Tu respuesta se recuerda solo para esa app: permitírselo a una app nunca deja entrar a otra. Si lo permites, tu dispositivo puede preguntarte después, una sola vez, si Zeromade puede usarlo.
- **Solo mientras la app está abierta.** La ubicación es solo «mientras se usa la app», y Zeromade nunca pide a tu dispositivo acceso a la ubicación en segundo plano. Cuando una app sale de la pantalla, Zeromade también detiene su acceso a la cámara, el micrófono y la ubicación hasta que vuelvas a ella. Mientras una app usa alguno de ellos, aparece un pequeño indicador en la parte superior de la pantalla.
- **Cambia de opinión cuando quieras** en **Ajustes → Centro de permisos**, en la página de la propia app (mantén pulsada la app y toca **Permisos**) o desactivando el acceso para todo Zeromade en los ajustes de tu dispositivo.

**Zeromade nunca envía imágenes de la cámara, audio del micrófono ni tu ubicación a nosotros ni a nadie.** Solo los entrega a la app que los pidió, dentro del visor de Zeromade en tu dispositivo.

**Lo que Zeromade guarda, solo en tu dispositivo:** tu respuesta para cada app y permiso (permitido o no, y cuándo) y un breve registro de uso —cuándo empezó y terminó cada uso, conservando aproximadamente los últimos 50 por app y permiso—, que es lo que muestra el Centro de permisos. Ninguno de los dos se nos envía. Al eliminar una app se eliminan con ella sus respuestas y su registro; al desinstalar Zeromade se elimina todo.

**Lo que una app haga con el acceso que le concedes depende de esa app.** Las apps que añades son contenido de terceros —tanto si las escribiste tú como si lo hizo una IA o alguien te las envió— y no las revisamos. Como cualquier página web, una app a la que das acceso puede enviar lo que recibe por internet si su código lo hace. Da acceso solo a las apps en las que confíes.

## Lo que recopilamos

### Analítica de uso (Google Analytics for Firebase)

Zeromade utiliza Google Analytics for Firebase para comprender cómo se usa la aplicación de forma agregada: a qué pantallas llegan las personas y si una versión ha roto algo. Estos datos están vinculados a un **ID de instancia de la aplicación** generado aleatoriamente, no a ti.

Lo que se registra:

- **Vistas de pantalla**: el nombre de la pantalla a la que navegas (por ejemplo, «Biblioteca», «Crear», «Ajustes»). Solo nombres de pantalla; nunca el contenido de tus apps.
- **Eventos de notificación**: cuando se recibe o se abre una notificación de campaña nuestra, junto con el destino dentro de la aplicación al que apunta.
- **Eventos estándar de Firebase**: primera apertura, actualizaciones de la aplicación, inicios de sesión de uso y duración de dichas sesiones.
- **Contexto del dispositivo y de la aplicación** recopilado automáticamente por el SDK de Firebase: modelo del dispositivo, versión del sistema operativo, versión de la aplicación, idioma y un país o región aproximados obtenidos a partir de tu dirección IP.

**No** establecemos ninguna propiedad de usuario personalizada ni recopilamos ningún identificador publicitario. Zeromade no solicita el permiso de App Tracking Transparency en iOS, no te rastrea en otras aplicaciones ni sitios web y no muestra anuncios.

### Informes de fallos (Firebase Crashlytics)

Cuando Zeromade se bloquea o se produce un error interno, Crashlytics genera un informe para que podamos corregirlo. Un informe contiene el seguimiento de la pila (stack trace), la versión de la aplicación y del sistema operativo, el estado del dispositivo en el momento del fallo, un ID de instalación de Crashlytics generado aleatoriamente y, a modo de rastro de diagnóstico, las líneas recientes de advertencia y error del propio registro de Zeromade.

Ese rastro de diagnóstico está formado por mensajes escritos por Zeromade, no por tu contenido. No obstante, puede mencionar el identificador interno o la ruta de almacenamiento de una app que hayas instalado, o repetir un mensaje de error generado por el propio JavaScript de esa app. Los informes de fallos nunca incluyen el código de las apps que creas, los datos que almacenan ni las instrucciones (prompts) que escribes.

### Notificaciones push (Firebase Cloud Messaging)

Si permites las notificaciones, tu dispositivo se registra en Firebase Cloud Messaging y recibe de Google un **token de registro**, para que podamos enviarte de vez en cuando anuncios sobre la aplicación. El token identifica una instalación en un dispositivo, no a una persona; no lo subimos a ningún servidor nuestro ni creamos audiencias a partir de él. Las notificaciones de campaña se envían a todos los usuarios (o a un segmento amplio), nunca a una persona concreta.

Las notificaciones que programan **las apps que creas** son algo distinto: se trata de recordatorios locales que entrega el propio sistema operativo de tu dispositivo. No interviene ningún servidor y nada sale de tu dispositivo. Puedes revocar el permiso de notificaciones en cualquier momento en los ajustes del sistema.

### Cómo desactivarlo

Actualmente no existe ningún interruptor dentro de la aplicación para desactivar la analítica ni los informes de fallos. Al desinstalar Zeromade se detiene todo. Si deseas que se eliminen los datos asociados a tu instalación, [ponte en contacto con nosotros](#contact); consulta más abajo [Tus derechos](#your-rights) para saber qué podemos y qué no podemos hacer con los datos seudonimizados.

## Lo que nunca recopilamos

- Ningún nombre, dirección de correo electrónico, número de teléfono ni cuenta de ningún tipo: no hay registro.
- Ninguna ubicación precisa ni datos de contactos, fotos, calendario o micrófono.
- Ni imágenes de la cámara, ni audio del micrófono, ni ubicación de las apps que añades: solo van a la app a la que diste permiso (consulta [Cámara, micrófono y ubicación](#camera-microphone-location)).
- Ningún contenido de las apps que creas, de las instrucciones que escribes ni de los datos que almacenan tus apps. Una app que compartes con un enlace nos llega cifrada, así que no podemos leerla (consulta [Enlaces compartidos](#shared-links)).
- Ningún ID de publicidad, ningún rastreo entre aplicaciones o sitios web, ninguna red publicitaria.
- No vendemos ni compartimos información personal, y no utilizamos tus datos para entrenar modelos de IA.

## Otros servicios y cuándo se utilizan

### Asistentes de IA que tú eliges

Zeromade puede pasar una instrucción para crear una app a un asistente de chat de IA de terceros que ya tengas (por ejemplo, ChatGPT, Claude, Gemini, Perplexity, Copilot o Poe) y permitirte pegar después el resultado. Si utilizas este flujo, la instrucción y cualquier código que compartas se envían a ese servicio **por ti, a través de su aplicación**, y quedan sujetos a **sus** condiciones y a **su** política de privacidad. No operamos ni controlamos esos servicios, ni recibimos nada de ellos.

### Formulario de comentarios

«Enviar comentarios» abre un formulario de Google Forms en tu navegador. Todo lo que escribas en él —incluidos los datos de contacto que decidas facilitar— se nos envía a través de Google Forms y se rige por la política de privacidad de Google. Te rogamos que no incluyas contraseñas ni claves de API.

### Explorar

Cuando abres Explorar, Zeromade descarga la lista de apps listas para usar desde nuestro sitio web, **zerobeat.space**, como máximo una vez al día aproximadamente. Si ves una vista previa de una de esas apps o la añades, Zeromade también la descarga de ahí. Estas descargas no incluyen ningún identificador ni nada sobre ti o tus apps. Como en cualquier sitio web, nuestro proveedor de alojamiento, Cloudflare, recibe tu dirección IP para entregar los archivos.

### Enlaces compartidos {#shared-links}

Cuando compartes una app, eliges entre crear un enlace y enviar un archivo. Si envías un archivo, no se sube nada a nuestros servidores.

Si eliges **crear un enlace**, Zeromade cifra una copia de la app en tu dispositivo y la sube a nuestro almacenamiento en **zerobeat.space**, gestionado por Cloudflare:

- **Qué contiene:** el código, el nombre y el icono de la app. Los datos que guardaste en la app no se incluyen, pero sí todo lo que esté escrito en el propio código de la app.
- **Quién puede abrirla:** cualquiera que tenga el enlace. La clave que descifra la app forma parte del enlace y nunca se envía a nuestro servidor, así que no podemos leer el archivo.
- **Durante cuánto tiempo:** la copia se borra automáticamente a los 7 días. Si quieres que se borre antes, [escríbenos](#contact) con la parte del enlace anterior a **#**.
- **Qué más recibimos:** nada que te identifique. Cloudflare recibe tu dirección IP para transmitir el archivo, y la de quien abra el enlace. También puede usarse brevemente para limitar demasiadas subidas seguidas.

Si alguien nos denuncia una app compartida, su correo contiene el enlace completo, por lo que entonces podemos abrir esa app para revisarla.

### Apps que instalas

Una app que creas o importas se ejecuta en una vista web aislada (sandbox) y puede realizar sus propias solicitudes de red si su código lo hace. Zeromade no supervisa, no intermedia ni registra ese tráfico, pero tampoco puede responder de él. Revisa el código procedente de una IA o de un tercero antes de instalarlo. Si permites que una app use tu cámara, tu micrófono o tu ubicación, lo mismo se aplica a lo que haga con ellos: consulta [Cámara, micrófono y ubicación](#camera-microphone-location).

### Resumen

| Servicio | Cuándo se utiliza | Qué recibe |
|---|---|---|
| Google Analytics for Firebase | Siempre, mientras la aplicación está en uso | Eventos de uso anónimos, contexto del dispositivo y de la aplicación, región aproximada a partir de la IP |
| Firebase Crashlytics | Ante un fallo o un error interno | Seguimiento de la pila, estado del dispositivo, rastro del registro de la aplicación, ID de instalación |
| Firebase Cloud Messaging | Si permites las notificaciones | Un token de registro del dispositivo |
| zerobeat.space (alojado por Cloudflare) | Cuando abres Explorar, o ves o añades una app descargada | Tu dirección IP y qué archivo se solicita |
| Enlaces compartidos en zerobeat.space (alojado por Cloudflare) | Solo si creas un enlace para compartir una app o abres uno | La app cifrada y la dirección IP de quien crea o abre el enlace |
| Google Forms | Solo si envías comentarios | Lo que escribas en el formulario |
| Asistentes de IA externos | Solo si utilizas el flujo con IA | Lo que tú mismo compartas con ellos |
| Google Play / Apple App Store | Al instalar y actualizar la aplicación | Se rige por las políticas propias de Google y de Apple |

## Adónde van los datos y durante cuánto tiempo

Los datos de analítica y de fallos los trata **Google LLC** en calidad de proveedor de servicios nuestro, en la infraestructura de Google, que puede incluir servidores situados fuera de tu país. El tratamiento que realiza Google se describe en la [documentación de privacidad de Firebase](https://firebase.google.com/support/privacy) y en la [política de privacidad de Google](https://policies.google.com/privacy).

- Los datos de analítica se conservan durante el periodo configurado en nuestro proyecto de Firebase, de acuerdo con el plazo de conservación predeterminado de Google para los datos de instancias de aplicación.
- Crashlytics conserva los informes de fallos durante aproximadamente 90 días.
- Las apps compartidas con un enlace las almacena Cloudflare, posiblemente en servidores situados fuera de tu país, y se borran a los 7 días.
- Las estadísticas agregadas que no permiten identificar a nadie pueden conservarse durante más tiempo.

Si te encuentras en el EEE o en el Reino Unido, la base jurídica para recopilar datos anónimos de uso y de fallos es nuestro **interés legítimo** en mantener Zeromade estable y mejorarlo (art. 6.1.f) RGPD). Cuando creas un enlace, almacenamos la app cifrada para prestarte el servicio de compartir que has solicitado (art. 6.1.b) RGPD).

## Tus derechos {#your-rights}

En función de dónde residas, puedes tener derecho a acceder a tus datos personales, rectificarlos, suprimirlos u oponerte a su tratamiento, así como a presentar una reclamación ante tu autoridad de protección de datos.

Ten en cuenta que todo lo descrito anteriormente es **seudonimizado**: está vinculado a un identificador de instalación aleatorio y no tenemos forma de relacionarlo contigo como persona, por lo que normalmente no podemos localizar «tus» registros solo a partir de una dirección de correo electrónico. Si te pones en contacto con nosotros con los datos de tu instalación, haremos lo que esté en nuestra mano, y siempre puedes detener toda recopilación desinstalando la aplicación.

## Privacidad de los menores

Zeromade no está dirigida a menores de 13 años (o de la edad mínima equivalente en tu lugar de residencia) y no recopilamos a sabiendas datos personales de ellos. Si crees que un menor nos ha facilitado datos personales, ponte en contacto con nosotros y eliminaremos todo lo que podamos.

## Cambios en esta política

Si cambian las prácticas de Zeromade en materia de datos, actualizaremos esta política y su fecha de entrada en vigor antes de que se publique el cambio. Los cambios sustanciales también se indicarán en las notas de la versión de la aplicación.

## Contacto {#contact}

Para preguntas sobre esta política o solicitudes relativas a la privacidad: **1008hertz@gmail.com**, o a través de nuestra [página de soporte](support.es.html).
