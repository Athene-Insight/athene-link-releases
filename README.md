<p align="center">
  <img src="assets/athene-link.png" width="104" alt="Pequén y sol, logotipo de Athene Link">
</p>

<h1 align="center">Athene Link</h1>

<p align="center"><strong>Un teclado y un mouse para todos tus equipos</strong></p>

<p align="center">
  Controla tus computadores Windows y Ubuntu desde el mismo escritorio.<br>
  Mueve el puntero al borde de una pantalla para seguir trabajando en la siguiente.
</p>

<p align="center">
  <a href="#descarga-e-instala"><img src="https://img.shields.io/badge/Descargar-Athene%20Link-D99A32?style=for-the-badge&labelColor=241C17" alt="Descargar Athene Link"></a>
  <a href="https://github.com/Athene-Insight/athene-link-releases/releases"><img src="https://img.shields.io/badge/Releases-Ver%20versiones-31576B?style=for-the-badge&labelColor=17191B" alt="Ver todas las versiones"></a>
</p>

<p align="center">
  <a href="#primeros-pasos">Primeros pasos</a> ·
  <a href="#opciones-y-capturas">Opciones y capturas</a> ·
  <a href="#actualizar-athene-link">Actualizar</a> ·
  <a href="#ayuda-y-comentarios">Ayuda</a>
</p>

<p align="center">
  <a href="assets/mapa-pantallas.png"><img src="assets/mapa-pantallas.png" width="920" alt="Mi espacio muestra un mapa con monitores de Windows y Ubuntu y un hilo que conecta dos pantallas separadas"></a><br>
  <sub>Coloca tus monitores como están en tu escritorio y elige por dónde pasa el puntero.</sub>
</p>

## Descarga e instala

La versión estable actual es la **1.0.1**. En **Assets** encontrarás el instalador para tu sistema. [Descargar 1.0.1 y leer las notas](https://github.com/Athene-Insight/athene-link-releases/releases/tag/v1.0.1)

| Sistema | Descarga e instalación |
| --- | --- |
| **Windows 11 x64** | Descarga el archivo que termina en `-windows-x64-setup.exe` y ábrelo. El instalador todavía carece de firma de editor. |
| **Ubuntu 24.04 amd64** | Descarga el archivo que termina en `_amd64.deb` y ábrelo con el gestor de aplicaciones. Para compartir el teclado y mouse, inicia sesión en **Ubuntu en Xorg**. |

Cada publicación incluye `SHA256SUMS.txt` para quienes quieran comprobar la integridad de los instaladores.

### Si tienes una beta instalada

- Antes de actualizar, elige **Salir** en la beta.
- **Windows:** la 1.0.1 se instala aparte. Antes, desactiva en la beta el inicio al abrir sesión. Instálala, comprueba que tus equipos aparecen y **desinstala la beta** desde Configuración → Aplicaciones. No las dejes abiertas a la vez.
- **Ubuntu:** el paquete nuevo reemplaza a la beta y conserva el inicio al abrir sesión si lo tenías activado. Abre Athene Link una vez después de actualizar.
- La 1.0.1 importa la identidad y los equipos vinculados de la beta. Instálala en todos tus computadores.

## Primeros pasos

1. **Instala la misma versión** en los computadores y conéctalos a la misma red local.
2. **Elige el principal.** En el computador con el teclado y mouse que quieres usar, abre **Mi espacio**, elige compartirlos y pulsa **Añadir equipo**.
3. **Vincula el otro computador.** Pulsa **Usar el teclado de…** cuando aparezca el nombre del principal y confirma que el código coincide en ambas pantallas. Puedes guardar el equipo para próximas sesiones.
4. **Ordena tus pantallas.** En el principal, abre **Organizar**, coloca los monitores y pulsa **Terminar de organizar**. Lleva el puntero hasta un borde conectado para pasar al otro equipo.

En Windows y Ubuntu X11, **Ctrl + Alt + Mayús + Espacio** pausa el control compartido. Abre **Ayuda** dentro de la aplicación para consultar el manual sin conexión a internet.

## Qué puedes hacer

- **Cruzar entre pantallas de hasta cinco equipos.** Los bordes cercanos se unen al soltar el monitor. Si dos pantallas están separadas, puedes crear un hilo entre sus bordes libres.
- **Copiar y pegar texto o imágenes entre computadores.** Puedes elegir qué equipos comparten texto y activar un historial temporal. Para transferir un archivo, envía una solicitud y deja que el destinatario elija dónde guardarlo.
- **Ver una pantalla remota en una ventana.** Comparte el monitor que elijas. Si el compañero lo autoriza, el equipo principal también puede controlarlo desde esa vista.
- **Recibir el audio de un compañero.** Escúchalo en el equipo principal y ajusta el volumen de cada compañero por separado.

Los equipos se conectan directamente y el tráfico va cifrado. La vinculación se confirma con un código y puedes empezar sin crear una cuenta.

## Opciones y capturas

| Opción | Qué puedes configurar |
| --- | --- |
| **Apariencia y accesibilidad** | Tema claro u oscuro, paneles translúcidos, fondos inspirados en paisajes chilenos, color de acento, tamaño del texto, vista compacta y reducción de movimiento. |
| **Efectos de borde** | Diez animaciones, entre ellas Aurora, Portal y Destellos, con ocho paletas. Puedes ver el efecto junto al cursor o a lo largo del borde. |
| **Equipos y perfiles** | Guarda los equipos y el mapa de pantallas para Casa u Oficina. Busca, ordena y marca favoritos en la lista de equipos vinculados. |
| **Inicio y bandeja** | Conecta automáticamente los equipos guardados. En Windows puedes dejar Athene Link junto al reloj al cerrar la ventana. |

| Mi espacio en tema oscuro | Efecto Aurora |
| :---: | :---: |
| <a href="assets/espacio-oscuro.png"><img src="assets/espacio-oscuro.png" width="440" alt="Mi espacio en tema oscuro con un fondo de paisaje"></a> | <a href="assets/efecto-aurora.png"><img src="assets/efecto-aurora.png" width="440" alt="Preferencias de Aurora con selector de colores, tamaño y vista previa"></a> |

| Ajustes con buscador | Ayuda integrada |
| :---: | :---: |
| <a href="assets/ajustes.png"><img src="assets/ajustes.png" width="440" alt="Ajustes de Athene Link con buscador y barra lateral"></a> | <a href="assets/ayuda.png"><img src="assets/ayuda.png" width="440" alt="Ayuda integrada con la guía para conectar equipos"></a> |

| Equipos cercanos | Equipos vinculados |
| :---: | :---: |
| <a href="assets/equipos-cercanos.png"><img src="assets/equipos-cercanos.png" width="440" alt="Athene Link encuentra un principal en la red y ofrece usar su teclado"></a> | <a href="assets/equipos-vinculados.png"><img src="assets/equipos-vinculados.png" width="440" alt="Lista de equipos vinculados con filtros y favoritos en Ajustes"></a> |

*Las capturas son de la versión 1.0.0 y muestran equipos de ejemplo. Pulsa cualquiera para verla a tamaño completo.*

## Actualizar Athene Link

Abre **Ajustes → Actualizaciones** y pulsa **Buscar actualizaciones**. La aplicación verifica la descarga antes de abrir el instalador. Se conservan tus equipos vinculados, el mapa y las preferencias. [Ver todas las publicaciones](https://github.com/Athene-Insight/athene-link-releases/releases)

## Ayuda y comentarios

Windows y Ubuntu X11 pueden actuar como equipo principal o compañero. Bluetooth entre computadores y el cliente para Android siguen en pruebas. Todavía no se puede compartir teclado y mouse en Wayland ni en macOS.

Si encuentras un problema, indica la versión de Athene Link, el sistema operativo y los pasos para reproducirlo. En Ubuntu, incluye el tipo de sesión gráfica. Si adjuntas una captura, oculta los datos personales y los códigos de vinculación. [Reportar un problema](https://github.com/Athene-Insight/athene-link-releases/issues/new)

Athene Link es un producto de [Athene Insight SpA](https://atheneinsight.cl/).
