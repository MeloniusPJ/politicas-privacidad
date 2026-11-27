---
title: Política de privacidad de Gasolineras
permalink: /gasolineras/
---

# Política de privacidad de Gasolineras

**Última actualización:** 27 de noviembre de 2026

Gasolineras es una aplicación que muestra los precios de los carburantes de
las gasolineras de la zona que elijas y cuál es la más barata para cada
carburante. No tiene cuentas de usuario, anuncios ni analítica. Esta política
explica qué datos maneja.

## Datos que se envían por Internet

Para mostrar los precios, la app consulta mediante HTTPS el servicio público
de precios de carburantes del Ministerio para la Transición Ecológica y el
Reto Demográfico (`sedeaplicaciones.minetur.gob.es`). En cada consulta solo
se pide:

- La lista de gasolineras de la provincia o del municipio que has elegido en
  Ajustes, identificados por su código oficial.
- Al abrir los selectores de Ajustes, la lista de provincias o de municipios
  de una provincia.

La app **no usa tu ubicación** ni envía ningún dato personal ni
identificador del dispositivo. La zona es la que eliges a mano y no tiene por
qué ser donde estás.

Como en cualquier conexión a Internet, el servidor del Ministerio recibe la
dirección IP desde la que se hace la petición. Ese tratamiento corresponde al
Ministerio y se rige por su propia política de privacidad. La app descarga
los precios de tu zona como mucho una vez al día y guarda el resultado, por
lo que las peticiones son pocas.

La app no se conecta a ningún otro servidor: no hay servidor propio, ni
servicios de analítica, publicidad o informes de errores. «Cómo llegar» abre
la gasolinera en la app de mapas que elijas; lo que haga esa app se rige por
su propia política.

## Datos que se guardan en tu dispositivo

En el almacenamiento privado de la app se guardan únicamente:

- Los precios ya descargados de tu zona, para poder verlos sin conexión.
- Tus ajustes: la provincia y el municipio elegidos y los carburantes que
  has ocultado en el inicio.

Si tienes activada la copia de seguridad de Android, el sistema puede
incluirlos en la copia de tu cuenta de Google, igual que los de otras apps.
Al desinstalar la app se borran del dispositivo.

## Tareas en segundo plano

Para que los precios estén al día al abrir la app, se programa con el
sistema Android una descarga diaria que solo se ejecuta con conexión a
Internet y que vuelve a programarse al reiniciar el móvil
(`RECEIVE_BOOT_COMPLETED`). Esa tarea solo descarga los precios de tu zona
del servicio del Ministerio. La app no muestra notificaciones.

## Permisos

- `INTERNET` y `ACCESS_NETWORK_STATE`: descargar los precios y esperar a
  tener conexión para la descarga diaria.
- `WAKE_LOCK` y `RECEIVE_BOOT_COMPLETED`: completar la descarga diaria y
  mantenerla programada tras reiniciar.
- No se solicitan ubicación, contactos, fotos, micrófono, cámara,
  almacenamiento externo, notificaciones ni identificadores del dispositivo.

## Menores

La app no está dirigida a menores de 13 años y no recopila información
personal.

## Cambios

Si esta política cambia, se actualizará la fecha de arriba.

## Contacto

Para cualquier consulta sobre privacidad: meloniusdeveloper@gmail.com
