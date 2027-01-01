<div align="center">

<img src="img/logo.png" alt="Tijereta" width="140">

# Tijereta

**Sacá clips de películas, series y videos, cortados en el cuadro exacto. Para Windows, Linux y Android**

**[⬇ Windows y Linux](../../releases/latest)** · **[⬇ Android](../../releases/download/android-v1.0.2/Tijereta-Android.apk)**

[Español](#español) · [English](#english)

</div>

![Tijereta con un clip marcado y un área vertical para recortar](img/captura.png)

## Español

Arrastrás un video, marcás inicio y fin, y exportás. Una sola ventana, sin mil opciones.

### Qué hace

- **Corte exacto:** lo que ves al marcar es el primer y el último cuadro del clip.
- **Tres formas de marcar:** con botones, arrastrando las manijas o escribiendo el tiempo (`1:23.5`).
- **Duración a medida:** ves cuánto dura lo que marcaste, y si escribís cuánto querés, en segundos o minutos, el fin se acomoda solo.
- **Recortar un área:** marcás con el mouse una parte de la imagen y sale solo eso. La medida es libre, o fija en 9:16, 4:5, 1:1, 4:3 o 16:9. Para clips verticales, GIF y avatares.
- **Cuadrada o redonda:** desde las esquinas se agranda sin perder la proporción y desde los bordes se estira para donde quieras. Lo que queda afuera de la redonda es transparente en GIF, PNG y stickers.
- **Ver solo lo marcado:** un botón repite la parte elegida antes de exportar.
- **Audio y subtítulos:** si el video trae varios, elegís el idioma del sonido y qué subtítulos quedan pegados en el clip, o los ocultás.
- **Peso máximo:** escribís el límite del sitio y la calidad se acomoda para entrar.
- **Aviso para 4chan:** te dice hasta cuántos segundos se ve bien el clip con el límite de cada tablón.
- **Casi cualquier video:** MKV, MP4, WebM, AVI, MOV, TS, VOB y más. No hace falta K-Lite. También GIF y WebP animados, y si el fondo es transparente lo conserva al exportar un GIF.

| Formato | Para qué |
|---|---|
| WebM | Usa AV1: rápido y liviano |
| WebM VP9 | Sitios que no aceptan AV1; más lento |
| MP4 H.264 | Se abre en cualquier lado |
| MP4 H.265 | Pesa menos, pero no todos los sitios y equipos lo abren |
| GIF | Sin sonido |
| Imagen PNG | Para fotos e imágenes: recortadas o con texto |
| Sticker de Telegram, sticker de WhatsApp | Del tamaño y peso que pide cada uno, con transparencia |
| Corte directo | No recodifica la imagen. Empieza un poco antes de la marca |
| TikTok | 1080p, hasta 30 fps |
| TikTok 60 fps | 1080p, hasta 60 fps. No inventa cuadros: si el video tiene menos, quedan los que tiene |
| 4chan: /gif/, /wsg/, /r/ y /wsr/, /b/ y /bant/, otros | WebM VP9 que entra en el peso de cada tablón, sin sonido donde lo rechazan |
| X, Reddit, Instagram, WhatsApp · Telegram, Discord | MP4 pensado para cada red |

Las redes recomprimen lo que subís y eso no se puede evitar: esos modos les dan un archivo con calidad de sobra para que se note lo menos posible.

### También: texto en tus GIF y videos

Si querés, antes de exportar podés escribir algo sobre la imagen. Tocás **Poner texto**, elegís una fuente de tu compu y el color, y lo movés o agrandás con el mouse. Podés poner más de uno, y sale igual que como lo ves.

![Un GIF con dos textos en Tijereta](img/texto.png)

### También: stickers

Abrís un video, un GIF o una imagen (PNG, JPG, WebP), recortás lo que quieras, cuadrado o redondo, y elegís **Sticker de Telegram** o **Sticker de WhatsApp**. Si el fondo es transparente, el sticker también.

- **Telegram:** mandale el archivo a @Stickers con `/newvideo`, o con `/newpack` si es una imagen quieta. Los animados duran hasta 3 segundos.
- **WhatsApp:** en WhatsApp Web, entrá a Stickers, tocá **Crear** y elegí el archivo. En el celular, usá [Tijereta para Android](#tijereta-para-android), que los agrega directo. Los animados duran hasta 10 segundos.

Para mandar un GIF transparente como GIF común, elegí un color en **Fondo**: esas aplicaciones no aceptan GIF transparentes.

![Un pájaro con recorte redondo, por salir como sticker, en Tijereta](img/sticker-es.png)

### Tijereta para Android

Todo lo de la compu, en el celular: cortes en el cuadro exacto, los mismos formatos, peso máximo, recorte cuadrado o redondo y textos.

- **Stickers directos:** armás el paquete y se agrega solo a WhatsApp, y los animados pueden llevar sonido. También van a Telegram.
- **Desde cualquier app:** abrís el video de la galería o lo mandás con **Compartir**.

<img src="img/android-es.png" alt="Tijereta en un celular" width="280">

1. En el celular, bajá **[`Tijereta-Android.apk`](../../releases/download/android-v1.0.2/Tijereta-Android.apk)** y abrilo.
2. Si te lo pide, aceptá instalar aplicaciones de esa fuente.

Anda en Android 7 o más nuevo. Tiene sus propias versiones, aparte de las de la compu, y avisa cuando sale una.

### Instalar en la compu

**En Windows**

1. Bajá **`Tijereta-Setup.exe`** desde [Releases](../../releases/latest) y abrilo.
2. Elegí cómo instalarlo:
   - **Normal:** para tu usuario de Windows, con desinstalador y menú Inicio.
   - **Portable:** el programa y tus ajustes en una sola carpeta, por ejemplo en otro disco o un pendrive.

No pide permisos de administrador.

> Windows puede mostrar «Windows protegió su PC» porque el programa no tiene firma digital. Tocá **Más información** y después **Ejecutar de todas formas**.

**En Linux** (64 bits, Ubuntu 22.04, Debian 12, Fedora 36 o más nuevas)

1. Bajá **`Tijereta-x86_64.AppImage`** desde [Releases](../../releases/latest).
2. Clic derecho, Propiedades, y permití ejecutarlo como programa (o `chmod +x Tijereta-x86_64.AppImage`).
3. Doble clic. No instala nada; los ajustes quedan en `~/.config/Tijereta`.

### Actualizar

Cuando hay una versión nueva aparece el botón **Actualizar** arriba a la derecha. Se instala sola y conserva tus ajustes.

### Atajos

| Tecla | Qué hace |
|---|---|
| `Espacio` | Reproducir o pausar |
| `I` / `O` | Marcar inicio / fin |
| `←` `→` | Un cuadro (con `Shift`, un segundo) |
| `V` | Reproducir solo lo marcado |
| `A` | Recortar un área |
| `T` | Poner texto |
| `+` / `-` o rueda | Acercar o alejar la línea de tiempo |
| `Ctrl+O` / `Ctrl+W` / `Ctrl+E` | Abrir / cerrar / exportar |

### Requisitos y privacidad

Windows 10 u 11 de 64 bits, Linux de 64 bits, o Android 7 o más nuevo. Tus videos no salen de tu compu ni de tu celular: Tijereta solo se conecta a GitHub para buscar actualizaciones.

## English

![Tijereta in English](img/screenshot.png)

Drop a video, set start and end, export. One window, no clutter. The *tijereta* is a South American bird with a scissor-shaped tail.

- **Exact cuts:** what you see when you set a mark is the first and last frame of the clip.
- **Set the length:** see how long your selection is, or type how long you want it, in seconds or minutes, and the end moves by itself.
- **Crop an area:** drag over part of the picture and export just that. Any size you like, or locked to 9:16, 4:5, 1:1, 4:3 or 16:9. For vertical clips, GIFs and avatars.
- **Square or round:** drag a corner to resize it without losing its proportions, or a side to stretch it that way. Outside the round one it's transparent in GIFs, PNGs and stickers.
- **Play just the selection:** one button loops the marked part before you export.
- **Audio and subtitles:** pick the audio language, and which subtitles get drawn on the clip, or hide them.
- **Max size:** type the site's limit and the quality adjusts to fit.
- **4chan hint:** it tells you how long the clip can be and still look good within each board's limit.
- **Opens almost anything:** MKV, MP4, WebM, AVI, MOV, TS, VOB and more, plus animated GIF and WebP. Transparent backgrounds are kept when you export a GIF.
- **Formats:** WebM (AV1 or VP9), MP4 (H.264 or H.265), GIF, PNG for pictures, Telegram and WhatsApp stickers, a direct cut with no re-encoding, and modes for TikTok (30 or 60 fps, no made-up frames), 4chan (fits each board's limit), Reddit, X, Instagram, WhatsApp · Telegram and Discord.
- **Linux:** download **`Tijereta-x86_64.AppImage`** from [Releases](../../releases/latest), allow it to run as a program (`chmod +x`) and double-click it. Ubuntu 22.04, Debian 12, Fedora 36 or newer.
- **Install on Windows:** download **`Tijereta-Setup.exe`** from [Releases](../../releases/latest). Pick *Normal* (Start menu and uninstaller) or *Portable* (app and settings in one folder). No admin rights needed.
- **SmartScreen:** the app isn't signed, so Windows may warn you. Click **More info**, then **Run anyway**.
- **Updates:** an **Update** button shows up when a new version is out. It installs by itself and keeps your settings.
- **Requirements:** Windows 10 or 11, or Linux, 64-bit. Android 7 or newer.
- **Privacy:** your videos never leave your computer or phone. Tijereta only contacts GitHub to check for updates.

### Also: text on your GIFs and videos

If you like, you can write something on the picture before exporting. Click **Add text**, pick a font from your computer and a color, and move or resize it with the mouse. You can add more than one, and it comes out just as you see it.

![A GIF with two texts in Tijereta](img/text.png)

### Also: stickers

Open a video, a GIF or a picture (PNG, JPG, WebP), crop what you want, square or round, and pick **Telegram sticker** or **WhatsApp sticker**. If the background is transparent, so is the sticker.

- **Telegram:** send the file to @Stickers using `/newvideo`, or `/newpack` for a still picture. Animated ones last up to 3 seconds.
- **WhatsApp:** on WhatsApp Web, go to Stickers, click **Create** and pick the file. On your phone, use [Tijereta for Android](#tijereta-for-android), which adds them directly. Animated ones last up to 10 seconds.

To send a transparent GIF as a regular GIF, pick a color under **Background**: those apps don't support transparent GIFs.

![A bird with a round crop, about to become a sticker, in Tijereta](img/sticker-en.png)

### Tijereta for Android

Everything from the desktop app, on your phone: frame-exact cuts, the same formats, max size, square or round crops and text.

- **Direct stickers:** build a pack and it goes straight into WhatsApp, and animated ones can have sound. Telegram works too.
- **From any app:** open a video from the gallery or send it with **Share**.

<img src="img/android-en.png" alt="Tijereta on a phone" width="280">

On your phone, download **[`Tijereta-Android.apk`](../../releases/download/android-v1.0.2/Tijereta-Android.apk)** and open it. If asked, allow installing apps from that source. Needs Android 7 or newer. It has its own versions, separate from the desktop ones, and tells you when a new one is out.

---

© 2026 Gotten Kimihiro. Todos los derechos reservados · All rights reserved.

Incluye [FFmpeg](https://ffmpeg.org) (GPL, compilado por [BtbN](https://github.com/BtbN/FFmpeg-Builds)), [Qt](https://www.qt.io) (LGPL) y [Python](https://www.python.org) (PSF).
