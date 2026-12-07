Title: Inicio / Datos abiertos / API JSON /API JSON

URL Source: https://www.ine.es/dyngs/DAB/index.htm?cid=1099

Published Time: Wed, 02 Dec 2026 14:34:09 GMT

Markdown Content:
Aviso a los usuarios

[![Image 1: SIGLAS Instituto Nacional de Estadística](https://www.ine.es/menus/_b/img/LogoINE.svg)](https://www.ine.es/)

*   [English](https://www.ine.es/dyngs/DAB/en/index.htm?cid=1099 "English Page")

[Menú de navegación](https://www.ine.es/indiceweb.htm "Menú de navegación")![Image 2: Instituto Nacional de Estadí­stica](https://www.ine.es/menus/_b/img/LogoINESiglasMini.svg)

*   [Censo Electoral](https://www.ine.es/dyngs/CEL/index.htm?cid=41)
*   [Sede electrónica](https://sede.ine.gob.es/)
*   [Compartir](javascript:void(0))
    *   [X](https://www.ine.es/dyngs/DAB/index.htm?cid=1099#shareTwitter "Abre ventana nueva X")
    *   [Facebook](https://www.ine.es/dyngs/DAB/index.htm?cid=1099#shareFacebook "Abre ventana nueva Facebook")
    *   [Linkedin](https://www.ine.es/dyngs/DAB/index.htm?cid=1099#shareLinkedin "Abre ventana nueva Linkedin")
    *   [WhatsApp](https://www.ine.es/dyngs/DAB/index.htm?cid=1099#shareWhatsapp "Abre ventana nueva WhatsApp")
    *   [Correo Electrónico](https://www.ine.es/dyngs/DAB/index.htm?cid=1099#shareMail "Abre ventana nueva")
    *   [Copiar al portapapeles](https://www.ine.es/dyngs/DAB/index.htm?cid=1099#shareClipboard "Abre ventana nueva")

*   [Inicio](https://www.ine.es/ "Inicio")
*   [Datos abiertos](https://www.ine.es/dyngs/DAB/index.htm?cid=1722 "Datos abiertos")Botón para visualizar miga
*   [API JSON](https://www.ine.es/dyngs/DAB/index.htm?cid=1099 "API JSON")

*   [API JSON](https://www.ine.es/dyngs/DAB/index.htm?cid=1099)
*   [Referencia de la API](https://www.ine.es/dyngs/DAB/index.htm?cid=1100)
*   [Lista de funciones](https://www.ine.es/dyngs/DAB/index.htm?cid=1100#is1128)
*   [Obtener datos de una tabla](https://www.ine.es/dyngs/DAB/index.htm?cid=1102)
*   [Otros casos de uso](https://www.ine.es/dyngs/DAB/index.htm?cid=1103)
*   [Códigos identificadores de tablas y series](https://www.ine.es/dyngs/DAB/index.htm?cid=1104)
*   [Base de datos Tempus3](https://www.ine.es/dyngs/DAB/index.htm?cid=1105)
*   [Generador de gráficos](https://www.ine.es/dyngs/DAB/index.htm?cid=1348)

# API JSON

## Servicio web para la consulta de INEbase con salida en formato JSON

El servicio API JSON INE (Java Script Object Notation) que se describe en esta sección permite acceder mediante peticiones URL a toda la información disponible en INEbase, sistema que utiliza el Instituto Nacional de Estadística (INE) para la publicación de la información estadística.

La estructura de las peticiones a través de URL y la simplicidad del formato JSON permiten la explotación automática de la información estadística.

INEbase es el sistema que utiliza el INE para la publicación de la información estadística. La información que será accesible a través del servicio API JSON del INE proviene de tres fuentes distintas:

*   Base de datos [Tempus3](https://www.ine.es/dyngs/DAB/index.htm?cid=1105).
*   Repositorio de archivos PC-Axis.
*   Repositorio de archivos tpx.

Para saber si una tabla estadística está almacenada en Tempus3, en el repositorio de archivos PC-Axis o en el repositorio de archivos tpx, consultar [Códigos identificadores de tablas y series](https://www.ine.es/dyngs/DAB/index.htm?cid=1104).

Toda la información publicada por el INE, independientemente de la fuente, va a poder ser consultada a través de la API JSON.

## OpenAPI

La [documentación OpenAPI](https://www.ine.es/OpenAPI/index.html) (con Swagger UI) es la herramienta más intuitiva para el uso de la API JSON de INEbase. OpenAPI permite centralizar y estandarizar toda la especificación que define la API (endpoints, parámetros, formatos). Por su parte, Swagger UI transforma este documento en una interfaz de pruebas interactiva en el navegador, simplificando la consulta y validación de peticiones de datos.

[](https://www.ine.es/OpenAPI/index.html)

## Paquete de R

Se dispone del [paquete INEapir](https://github.com/es-ine/ineapir) para interactuar con la API JSON.

Para facilitar el acceso a la información que la API JSON proporciona se ha desarrollado un paquete de R que pone a disposición de los usuarios un conjunto de funciones para obtener datos y metadatos a través de llamadas a la propia API. El paquete INEapir incorpora todas las funcionalidades de ésta última y permite realizar las mismas consultas, desde las más generales a las más precisas, utilizando también los parámetros opcionales, pero con la ventaja de obtener la información directamente en los desarrollos realizados en R. Además, el paquete dispone de una página web con documentación y ejemplos de uso.

[![Image 3: INEapir](https://www.ine.es/GS_FILES/hex_logo_INEapir.png)](https://github.com/es-ine/ineapir)[![Image 4: Cheatsheet](https://www.ine.es/GS_FILES/ineapir_thumbnail_p.png)](https://raw.githubusercontent.com/es-ine/ineapir/main/man/figures/ineapir.pdf)

*   [**Contacto**](https://www.ine.es/infoine/)
*   [Mapa web](https://www.ine.es/indiceweb.htm)
*   [Aviso legal](https://www.ine.es/dyngs/AYU/index.htm?cid=125)
*   [Accesibilidad](https://www.ine.es/dyngs/AYU/index.htm?cid=127)
*   [Prensa](https://www.ine.es/dyngs/Prensa/index.htm?cid=1608)
*   [Clasificaciones y estándares](https://www.ine.es/dyngs/MYP/index.htm?cid=1)
*   [Nuevos proyectos](https://www.ine.es/dyngs/MYP/index.htm?cid=10)

*   [El INE](https://www.ine.es/dyngs/INE/index.htm?cid=498)
*   [Transparencia](https://www.ine.es/dyngs/INE/index.htm?cid=401)
*   [El Sistema Estadístico del Estado](https://www.ine.es/dyngs/INE/index.htm?cid=582)
*   [Calidad](https://www.ine.es/dyngs/MYP/es/index.htm?cid=35)
*   [Sistema Estadístico Europeo](https://www.ine.es/dyngs/INE/index.htm?cid=542)

*   [Formación y empleo](https://www.ine.es/dyngs/FYE/index.htm?cid=1791)
*   [Prácticas universitarias](https://www.ine.es/dyngs/FYE/es/index.htm?cid=1802)
*   [Becas](https://www.ine.es/dyngs/FYE/es/index.htm?cid=1802)
*   [Oposiciones](https://www.ine.es/dyngs/FYE/index.htm?cid=166)
*   [Explica](https://www.ine.es/dyngs/explica/index.htm?cid=1693)

*   [Atención al público](https://www.ine.es/dyngs/SER/index.htm?cid=1550)
*   [Datos abiertos](https://www.ine.es/dyngs/DAB/es/index.htm?cid=1722)
*   [Publicaciones](https://www.ine.es/dyngs/PUB/index.htm?cid=1440)
*   [Carta de servicios](https://www.ine.es/dyngs/SER/index.htm?cid=1391)

*   Síguenos
*   [X](https://twitter.com/es_ine "Abre ventana nueva")
*   [Youtube](https://www.youtube.com/INEDifusion "Abre ventana nueva")
*   [Instagram](https://www.instagram.com/es_ine_/ "Abre ventana nueva")
*   [LinkedIn](https://www.linkedin.com/company/ine-es "Abre ventana nueva")
*   [Canal RSS](https://www.ine.es/dyngs/AYU/index.htm?cid=1303 "Abre ventana nueva")
*   [GitHub](https://github.com/es-ine "Abre ventana nueva")

 © 2026 [INE. Instituto Nacional de Estadística](https://www.ine.es/)[Este sitio web y su contenido están bajo licencia CC BY-SA 4.0](https://creativecommons.org/licenses/by/4.0/?ref=chooser-v1)Avda. Manoteras, 52 - 28050 - Madrid - España[Tlf: (+34) 91 583 91 00](tel:+34915839100)

Volver arriba

Este sitio utiliza cookies para ofrecerle una mejor experiencia de navegación. Obtenga más información sobre [cómo utilizamos las cookies.](https://www.ine.es/dyngs/AYU/index.htm?cid=302)

[Aceptar todas](https://www.ine.es/dyngs/DAB/index.htm?cid=1099 "Esta opción implica aceptar todas las cookie")[Denegar](https://www.ine.es/dyngs/DAB/index.htm?cid=1099 "Esta opción implica denegar sólo las cookies no obligatorias")

![Image 5](https://www.ine.es/menus//_b/img/aviso.svg)

## Aviso a los usuarios

Por motivos de mantenimiento, este portal web permanecerá fuera de servicio desde el día 9 de diciembre a las 13:00 horas hasta la mañana del 10 de diciembre.

Lamentamos las molestias que esta interrupción pueda ocasionar.

- [x] No volver a mostrar
