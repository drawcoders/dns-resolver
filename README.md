<h1 align="center">DNS Resolver</h1>
<p align="center"><strong>Consultas DNS, diagnóstico de red y reportes para Linux.</strong></p>

<p align="center">
  <a href="https://github.com/drawcoders/dns-resolver/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/drawcoders/dns-resolver?style=flat-square"></a>
  <img alt="Linux x86_64" src="https://img.shields.io/badge/Linux-x86__64-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="Flatpak" src="https://img.shields.io/badge/Flatpak-Available-4A90D9?style=flat-square&logo=flatpak&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white">
</p>

<p align="center"><a href="README.en.md">English</a> · Español · <a href="https://github.com/drawcoders/dns-resolver/releases/latest">Descargas</a> · <a href="https://drawcoders.com/">Drawcoders</a></p>

DNS Resolver es una aplicación de escritorio para Linux que permite consultar registros DNS. Elige el servidor, la interfaz de red y los tipos de registro, y realiza la consulta por UDP, TCP o DNS sobre HTTPS (DoH). Puedes revisar las respuestas en una tabla, copiar un bloque JSON con resaltado de sintaxis o pegar una tabla Markdown en un reporte.

![Respuestas DNS de drawcoders.com con el tema Midnight Orchid y los controles de red y tipos de registro a la derecha](caps/cap-theme-mindnight.png)

## Características

| Función | Descripción |
| --- | --- |
| Protocolos DNS | UDP, TCP y DNS sobre HTTPS (DoH). |
| Control de red | Selección de interfaz de salida y servidor DNS. |
| Registros DNS | Selección de los tipos de registro que se desean consultar. |
| Discover | Búsqueda de hosts y subdominios mediante AXFR, registros comunes y diccionarios. |
| Servidores personalizados | Configuración y almacenamiento de resolvers propios. |
| Reportes | Tabla interactiva, JSON con resaltado de sintaxis y Markdown. |
| Personalización | Temas Amber, Midnight Orchid y Purple. |

## Instalación

Disponible para **Linux x86_64 (64 bits)**. Elige uno de los siguientes métodos.

### Opción 1 — Flatpak (recomendada)

Instala desde el repositorio oficial de Drawcoders, con paquetes firmados mediante GPG y soporte de actualizaciones. Necesitas [Flatpak](https://flatpak.org/setup/) instalado.

Agrega Flathub para obtener las dependencias del runtime Freedesktop y registra el repositorio de Drawcoders:

```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --user --if-not-exists drawcoders https://packages.drawcoders.com/flatpak/drawcoders.flatpakrepo
```

Instala DNS Resolver:

```bash
flatpak install --user drawcoders com.drawcoders.DnsResolver
```

Abre la aplicación desde el menú de tu escritorio o ejecuta:

```bash
flatpak run com.drawcoders.DnsResolver
```

Para actualizar la aplicación:

```bash
flatpak update --user com.drawcoders.DnsResolver
```

Para desinstalarla:

```bash
flatpak uninstall --user com.drawcoders.DnsResolver
```

> El repositorio de Drawcoders distribuye la aplicación. Flathub proporciona las dependencias del runtime; DNS Resolver no necesita estar publicado allí.

### Opción 2 — Descarga directa (dist)

1. Abre [GitHub Releases](https://github.com/drawcoders/dns-resolver/releases/latest).
2. En **Assets**, descarga el archivo comprimido `dist` para Linux x64.
3. Descomprime el archivo completo y abre una terminal en la carpeta que contiene `dns_resolver`.
4. Ejecuta:

```bash
chmod +x dns_resolver
./dns_resolver
```

> Mantén el ejecutable y las carpetas `data/` y `lib/` juntos. Esta modalidad no requiere Flatpak; las actualizaciones se realizan descargando y extrayendo una nueva versión. Puede requerir bibliotecas compatibles con tu distribución Linux.

## Realizar una consulta

1. Escribe un nombre de dominio, por ejemplo `example.org`.
2. Abre el menú **NS Server** para elegir un servidor o agregar uno propio en **Custom**. Revisa la interfaz de red de salida. Si usas un servidor de loopback como `127.0.0.53`, selecciona la interfaz de loopback.
3. Elige los tipos de registro y pulsa **Enter** o el botón de inicio. Durante la consulta, ese mismo botón permite detenerla.
4. Usa los iconos de la cabecera para alternar entre tabla, JSON y Markdown. En la vista Markdown puedes desplazarte horizontalmente para leer filas largas o seleccionar y copiar el reporte completo.

![Reporte Markdown con el tema Amber, las columnas alineadas y la lista de tipos de registro consultados](caps/cap-theme-amber.png)

## Descubrir subdominios y direcciones

En la vista **Discover**, busca hosts y subdominios mediante transferencias AXFR, consultas de tipos de registro comunes y diccionarios de nombres frecuentes o etiquetas de cuatro caracteres. La aplicación conserva los resultados del dominio consultado y resuelve sus direcciones usando el servidor DNS y la interfaz de red seleccionados.

Sigue el avance de cada método en tiempo real, con el progreso, los hilos activos, el tiempo restante y la cantidad de resultados encontrados. Revisa los hosts descubiertos en la tabla, en formato JSON o Markdown, o como un diagrama de relaciones.

![Vista Discover con subdominios descubiertos, direcciones IP y el progreso del método activo](caps/dns-discover.png)
![Diagrama de Discover que relaciona el dominio, los hosts encontrados y sus direcciones IP](caps/dns-discover-diagram.png)

## Temas visuales

Usa el icono de la paleta en la cabecera para cambiar entre diseños como Amber, Midnight Orchid y Purple.

![DNS Resolver con el tema Purple](caps/cap-theme-purple.png)

## Servidores DNS incluidos y personalizados

Abre **NS Server** para explorar los servidores DNS incluidos y elegir uno para la consulta. Para usar un servidor propio, pulsa **+** e introduce sus datos de conexión. La aplicación lo guarda en **Custom** para futuras consultas.

![Lista de servidores DNS incluidos y botón para añadir un servidor propio](caps/dns-servers.png)

## Reportar errores o proponer mejoras

Revisa primero los [issues existentes](../../issues). Para reportar un error, incluye la versión de la aplicación, tu distribución de Linux, los pasos para reproducirlo y el resultado esperado. Si el problema ocurre durante una consulta, indica también el protocolo y el tipo de registro cuando corresponda. Elige **Reportar un error** o **Propuesta de nuevas ideas** al [abrir un issue](../../issues/new/choose).

---

<p align="center">Desarrollado y mantenido por <a href="https://drawcoders.com/">Drawcoders SpA</a>.</p>
