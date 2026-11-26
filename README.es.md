# DNS Resolver

[English](README.md) · Español

DNS Resolver es una aplicación de escritorio para Linux que permite consultar registros DNS. Elige el servidor, la interfaz de red y los tipos de registro, y realiza la consulta por UDP, TCP o DNS sobre HTTPS (DoH). Puedes revisar las respuestas en una tabla, copiar un bloque JSON con resaltado de sintaxis o pegar una tabla Markdown en un reporte.

![Respuestas DNS de drawcoders.com con el tema Midnight Orchid y los controles de red y tipos de registro a la derecha](caps/cap-theme-mindnight.png)

## Descargar y ejecutar

Este repositorio distribuye los binarios y recibe reportes de errores y propuestas de mejora. Descarga la versión para Linux x64 desde la sección **Assets** de una [publicación en GitHub Releases](../../releases).

Si descargas el paquete para Linux, descomprímelo completo. Mantén el ejecutable `dns_resolver` junto a las carpetas `lib/` y `data/`. Desde la carpeta del ejecutable, inicia la aplicación con:

```sh
./dns_resolver
```

## Realizar una consulta

1. Escribe un nombre de dominio, por ejemplo `example.org`.
2. Abre el menú **NS Server** para elegir un servidor o agregar uno propio en **Custom**. Revisa la interfaz de red de salida. Si usas un servidor de loopback como `127.0.0.53`, selecciona la interfaz de loopback.
3. Elige los tipos de registro y pulsa **Enter** o el botón de inicio. Durante la consulta, ese mismo botón permite detenerla.
4. Usa los iconos de la cabecera para alternar entre tabla, JSON y Markdown. En la vista Markdown puedes desplazarte horizontalmente para leer filas largas o seleccionar y copiar el reporte completo.

![Reporte Markdown con el tema Amber, las columnas alineadas y la lista de tipos de registro consultados](caps/cap-theme-amber.png)

## Temas visuales

Usa el icono de la paleta en la cabecera para cambiar entre diseños como Amber, Midnight Orchid y Purple.

![DNS Resolver con el tema Purple](caps/cap-theme-purple.png)

## Servidores DNS incluidos y personalizados

Abre **NS Server** para explorar los servidores DNS incluidos y elegir uno para la consulta. Para usar un servidor propio, pulsa **+** e introduce sus datos de conexión. La aplicación lo guarda en **Custom** para futuras consultas.

![Lista de servidores DNS incluidos y botón para añadir un servidor propio](caps/dns-servers.png)

## Reportar errores o proponer mejoras

Revisa primero los [issues existentes](../../issues). Para reportar un error, incluye la versión de la aplicación, tu distribución de Linux, los pasos para reproducirlo y el resultado esperado. Si el problema ocurre durante una consulta, indica también el protocolo y el tipo de registro cuando corresponda. Elige **Reportar un error** o **Propuesta de nuevas ideas** al [abrir un issue](../../issues/new/choose).
