<p align="center">
  <img src="assets/athene-link.png" alt="Pequén y sol, logotipo de Athene Link" width="92">
</p>

<h1 align="center">Athene Link</h1>

<p align="center"><strong>Un teclado. Todo tu espacio.</strong></p>
<p align="center">Mueve el puntero al borde de una pantalla y sigue trabajando en el otro equipo con el mismo teclado y mouse.</p>
<p align="center">
  <strong>Alfa pública</strong> · Windows 11 y Ubuntu 24.04
  <br>
  <a href="https://github.com/Athene-Insight/athene-link-releases/releases"><strong>Descargar Athene Link</strong></a>
  · <a href="#primeros-pasos">Primeros pasos</a>
  · <a href="#comentarios-y-problemas">Enviar comentarios</a>
</p>

<p align="center">
  <a href="assets/mapa-pantallas.png"><img src="assets/mapa-pantallas.png" width="820" alt="Mapa de Athene Link con cinco pantallas de Ubuntu y Windows alineadas y conectadas por hilos"></a>
  <br>
  <em>Organiza las pantallas como están en tu escritorio y une los bordes por los que quieras cruzar.</em>
</p>

## Qué puedes hacer

- **Compartir teclado y mouse** entre hasta cinco equipos, incluido el principal.
- **Organizar tus monitores** por separado y crear pasos entre bordes libres, incluso entre pantallas que no se tocan.
- **Compartir texto copiado** con los equipos que autorices y guardar distintos mapas con perfiles como Casa y Oficina.

Los equipos se vinculan con un código y se comunican directamente en la red local. Puedes usarlos sin crear una cuenta.

## Descargar la alfa

Abre **Releases** y busca estos archivos en la publicación más reciente. [Ver publicaciones](https://github.com/Athene-Insight/athene-link-releases/releases)

| Sistema | Archivo | Instalación |
| --- | --- | --- |
| Windows 11 x64 | Instalador que termina en `-windows-x64-setup.exe` | Ejecuta el asistente para instalar en tu cuenta de Windows. |
| Ubuntu 24.04 amd64 | Paquete que termina en `_amd64.deb` | Ábrelo con el gestor de aplicaciones o instálalo con `sudo apt install ./nombre-del-paquete.deb`. Inicia sesión en **Ubuntu en Xorg**. |

Cada publicación incluye `SHA256SUMS.txt` para comprobar la integridad de las descargas. El instalador de Windows aún carece de firma de editor.

> **Estado alfa.** La aplicación sigue en pruebas. El soporte de Wayland como equipo principal y el soporte de macOS están pendientes. Bluetooth y el modo receptor en Hyprland son experimentales.

## Primeros pasos

1. Instala la misma versión en los equipos que quieras conectar y ponlos en la misma red local.
2. En el equipo que tiene el teclado y el mouse, elige **Compartir este teclado y mouse** y pulsa **Añadir equipo**.
3. En el otro equipo, elige **Usar el teclado de otro equipo** y pulsa **Vincular con el principal**. Confirma que el código coincida en ambas pantallas.
4. Abre el espacio, ajusta la posición de los monitores en **Organizar** y pulsa **Listo**. Encontrarás más detalles en **Ayuda** dentro de la aplicación.

| Mi espacio en modo oscuro | Ayuda integrada |
| :---: | :---: |
| <a href="assets/espacio-oscuro.png"><img src="assets/espacio-oscuro.png" width="440" alt="Mi espacio con dos equipos y el tema oscuro con fondo nocturno"></a> | <a href="assets/ayuda.png"><img src="assets/ayuda.png" width="440" alt="Manual integrado de Athene Link abierto en Conectar tus equipos"></a> |

*Capturas de la interfaz de alpha.45 con equipos de ejemplo.*

## Actualizar Athene Link

Desde **alpha.45**, abre **Ajustes → Actualizaciones → Buscar actualizaciones**. Mantén activada la opción **Incluir versiones alfa y de prueba** para recibir las entregas preliminares. La aplicación verifica la descarga y te pide confirmar antes de abrir el instalador.

Si tienes **alpha.44 o anterior**, instala primero una versión de este repositorio sobre la instalación existente para adoptar el nuevo canal.

## Comentarios y problemas

Si tienes un problema, indica la versión de Athene Link, tu sistema operativo y los pasos para reproducirlo. Si usas Ubuntu, incluye el tipo de sesión gráfica. Comparte capturas sin datos personales, direcciones de red o códigos de vinculación. [Abrir un reporte en GitHub](https://github.com/Athene-Insight/athene-link-releases/issues/new)

Athene Link es un producto de [Athene Insight SpA](https://atheneinsight.cl/).
