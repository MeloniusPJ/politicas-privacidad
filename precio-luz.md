---
title: Política de privacidad de Precio de la luz
permalink: /precio-luz/
---

# Política de privacidad de Precio de la luz

**Última actualización:** 27 de noviembre de 2026

Precio de la luz es una aplicación que muestra el precio de la luz de la
tarifa regulada (PVPC) por horas y, si lo activas, avisa de la hora más
barata. No tiene cuentas de usuario, anuncios ni analítica. Esta política
explica qué datos maneja.

## Datos que se envían por Internet

Para mostrar los precios, la app consulta la API pública de datos de Red
Eléctrica (`apidatos.ree.es`) mediante HTTPS. En cada consulta solo se pide
el precio de un día concreto: la app **no envía ningún dato personal ni
identificador del dispositivo**.

Como en cualquier conexión a Internet, el servidor de Red Eléctrica recibe la
dirección IP desde la que se hace la petición. Ese tratamiento corresponde a
Red Eléctrica y se rige por su propia política de privacidad. La app consulta
cada día una sola vez y guarda el resultado, por lo que las peticiones son
pocas.

La app no se conecta a ningún otro servidor: no hay servidor propio, ni
servicios de analítica, publicidad o informes de errores.

## Datos que se guardan en tu dispositivo

En el almacenamiento privado de la app se guardan únicamente:

- Los precios ya descargados, para no tener que pedirlos de nuevo.
- Tus ajustes de avisos: si están activados y qué días se ha enviado ya cada
  aviso, para no repetirlo.

Ninguno de estos datos es personal. Si tienes activada la copia de seguridad
de Android, el sistema puede incluirlos en la copia de tu cuenta de Google,
igual que los de otras apps. Al desinstalar la app se borran del dispositivo.

## Notificaciones y tareas en segundo plano

Los avisos de la hora más barata están desactivados por defecto. El permiso
de notificaciones (`POST_NOTIFICATIONS`) solo se pide cuando los activas. Si
lo deniegas, la app sigue funcionando sin avisos.

Para enviar los avisos, la app programa una comprobación en segundo plano con
el sistema Android, que vuelve a programarse al reiniciar el móvil
(`RECEIVE_BOOT_COMPLETED`). Esa comprobación solo descarga los precios de Red
Eléctrica y muestra la notificación en tu propio móvil.

## Permisos

- `INTERNET`: descargar los precios de Red Eléctrica.
- `POST_NOTIFICATIONS`: mostrar los avisos, solo si los activas.
- `RECEIVE_BOOT_COMPLETED`: mantener programados los avisos tras reiniciar.
- No se solicitan contactos, ubicación, fotos, micrófono, cámara,
  almacenamiento externo ni identificadores del dispositivo.

## Menores

La app no está dirigida a menores de 13 años y no recopila información
personal.

## Cambios

Si esta política cambia, se actualizará la fecha de arriba.

## Contacto

Para cualquier consulta sobre privacidad: meloniusdeveloper@gmail.com
