# BMFMO Online — releases

**Distribución oficial del lanzador *BMFMO Online* y canal de actualizaciones.**
*Official BMFMO Online launcher releases and update distribution.*

> Proyecto de aficionados **experimental, gratuito y NO oficial**. No está afiliado, patrocinado ni respaldado por
> los titulares de *Biker Mice from Mars* ni de sus editores. *Biker Mice from Mars* es marca de sus respectivos
> titulares.

## Qué es

BMFMO Online es un lanzador para Windows que permite jugar *Biker Mice from Mars* (SNES, 1994) por Internet entre
amigos, cada uno en su PC y con sus propios controles:

- **2 jugadores online**: el modo original del juego (RetroArch Netplay + Snes9x, red privada Tailscale).
- **3 jugadores online — vista previa experimental**: cada jugador ve su propia moto a pantalla completa, con selector
  y tienda individuales. Usa una copia del juego parcheada **en tu PC** a partir de **tu** copia.

## Lo que NO se distribuye aquí

- **No se distribuye el juego, ni ROMs, ni ROMs parcheadas, ni partidas guardadas.** Cada jugador necesita **su propia
  copia legítima** (*Biker Mice from Mars*, edición USA). El lanzador aplica el parche localmente y nunca modifica tu
  archivo original.
- Este repositorio no contiene el código de desarrollo del proyecto: solo instaladores, manifiestos firmados, sumas de
  comprobación, notas de versión, guías, licencias y las fuentes de terceros que sus licencias exigen.

## Instalar (primera vez)

1. Descarga `BMFMO-Online-Setup-v<versión>.exe` de la página de [**Releases**](../../releases).
2. Comprueba su SHA-256 con el archivo `SHA256SUMS-v<versión>.txt` de la misma release
   (PowerShell: `Get-FileHash .\BMFMO-Online-Setup-v<versión>.exe -Algorithm SHA256`).
3. Instálalo (por usuario, sin administrador). El instalador **no tiene firma Authenticode**: Windows SmartScreen puede
   avisar («Windows protegió tu PC»). Si el hash coincide: «Más información» → «Ejecutar de todas formas».
4. Abre BMFMO Online, selecciona tu copia del juego, instala [Tailscale](https://tailscale.com/download/windows) y
   únete a la red de quien crea la sala. Crea o únete a una sala y juega.

## Actualizar

No hace falta volver a descargar nada a mano: al abrir BMFMO Online (0.3.5 RC o posterior) el lanzador comprueba este
repositorio **sin cuenta de GitHub**. Si hay una versión nueva aparece **«Nueva versión disponible»** →
**Actualizar ahora**. El lanzador descarga el instalador, verifica la **firma Ed25519 del manifiesto**, el tamaño y el
**SHA-256**, se cierra, actualiza y se vuelve a abrir. Tu configuración, controles y copia del juego se conservan. No se
actualiza durante una sala o una carrera.

Cómo funciona el canal: [`channel/bmfmo-update-manifest.json`](channel/) (+ `.sig`) lista las versiones disponibles,
firmadas por el propietario. Si ese archivo no estuviera disponible, el lanzador consulta el listado de releases (cada
release lleva su propio manifiesto firmado). Nunca se ofrece una versión igual o inferior a la instalada.

## Versiones experimentales

Las versiones `-rc` (p. ej. `0.3.5-rc`) son **candidatas experimentales** y se publican como *pre-release*. Pueden
contener errores. **El modo de 3 jugadores aún no se ha validado por completo entre tres computadores.** 4–6 jugadores
no existe todavía.

## Licencias y atribuciones

Ver [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) y [`licenses/`](licenses/). Resumen:

- **RetroArch 1.22.2** (libretro) — GPLv3, sin modificar. Fuente correspondiente adjunta en cada release
  (`RetroArch-1.22.2-source.tar.gz`) y en <https://github.com/libretro/RetroArch/tree/v1.22.2>.
- **Snes9x** (núcleo libretro) — licencia de Snes9x: uso y distribución **solo no comerciales y sin cobro**. El núcleo
  modificado `snes9x_bmfmo4` incluye sus parches de fuente (dentro del instalador y en
  `BMFMO-Online-Licencias-y-Fuentes-v<versión>.zip`).
- **Python / PyInstaller** (PSF; GPL con excepción del bootloader), **Qt 6 / PySide6** (LGPLv3, enlazado
  dinámicamente), **Pillow** (MIT-CMU), fuente **Orbitron** (SIL OFL 1.1), **Inno Setup**.
- Emblema, iconos e interfaz *BMFMO ONLINE*: arte original del proyecto.

Para pedir una copia de las fuentes de terceros, abre una incidencia en este repositorio.
