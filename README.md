<p align="center">
  <img src="assets/hero.png" alt="Candil. Turn on the TV. Something's already on. A TV shows the home screen, with the channels you watch most and suggestions below them.">
</p>

<h3 align="center">More than 10,000 free live channels, on a home screen that learns what you watch</h3>

<p align="center">For Android TV, Google TV and Android projectors.<br>No account, no subscription, no ads of its own.</p>

<p align="center">
  <a href="https://github.com/cyqlelabs/candil-releases/releases/latest/download/candil.apk"><img src="assets/download.png" width="330" alt="Download Candil: candil.apk for Android 8 or newer"></a>
</p>

<p align="center">
  <a href="#install-it-on-your-tv">How to install</a> &nbsp;·&nbsp;
  <a href="#will-it-work-on-my-device">Compatible devices</a> &nbsp;·&nbsp;
  <a href="#en-español">En español</a>
</p>

---

A *candil* is an oil lamp, the kind you lit when you got home. This one lights up the TV. It opens on the channels you watch most, then suggests others based on the time of day, the shows you like and what's airing right now. Watch news at breakfast and films at night, and the suggestions follow.

## See what's on, and get a reminder before it starts

The guide lines up your channels hour by hour. Press OK on a show that hasn't started and Candil will remind you just before it does. You can also search by channel or by show.

<img src="assets/guide.png" alt="The guide: seven channels with their shows from 2 to 4 PM. A 2:30 show is selected, with the option to set a reminder.">

## Skip the dead channels

Free streams come and go. Candil keeps track of which ones work, shows it with signal bars, and hides the dead ones until they come back. If a channel cuts out while you're watching, it tries another source.

Narrow the list by country, region, category, spoken language or picture quality.

<img src="assets/filters.png" alt="40 general channels from Germany, each with its picture quality and signal bars. A note says 7 channels with no signal are hidden until they return.">

## Add your own without typing on the remote

Scan the code on the TV with your phone and paste a link there: an M3U playlist, a single stream or a YouTube live channel.

<img src="assets/phone.png" alt="The Add channels screen, with a QR code to scan from a phone on the same Wi-Fi.">

## The small things

| | What Candil does |
|:--|:--|
| **Slow connection** | Lowers the picture quality before the channel stops, then raises it again |
| **Adult channels** | Hides them all with one switch in Settings |
| **Subtitles** | Turns them on or off, when the channel has them |
| **Privacy** | Asks for no sign-up and doesn't send us what you watch |
| **14 languages** | Speaks English, Spanish, Portuguese, French, German, Italian, Russian, Turkish, Arabic, Hindi, Indonesian, Chinese, Japanese and Korean |

## Install it on your TV

You need about five minutes and the TV's remote.

1. On the TV, open the Play Store and install **Downloader by AFTVnews**. It's free.
2. Open Downloader, type this address, including `https://`, and select **Go**:

   ```
   https://github.com/cyqlelabs/candil-releases/releases/latest/download/candil.apk
   ```

3. When the download ends, select **Install**. The first time, the TV asks for permission: open **Settings**, allow Downloader, go back and select **Install** again.
4. Open Candil.

> [!TIP]
> The Google TV app on your phone has a remote with a keyboard, which makes step 2 much quicker.

<details>
<summary><b>The TV won't let me install it</b></summary>
<br>

Allow Downloader by hand. On most TVs the option is in **Settings → Apps → Security & restrictions → Unknown sources**. Some call it **Install unknown apps**. Then open Downloader again and repeat the download.

If you had an earlier test version of Candil, uninstall it first.

</details>

<details>
<summary><b>Install from a USB drive</b></summary>
<br>

1. [Download candil.apk](https://github.com/cyqlelabs/candil-releases/releases/latest/download/candil.apk) on a computer and copy it to the drive.
2. Plug the drive into the TV and open the file with a file manager. If the TV has none, the Play Store does.
3. Allow the file manager to install apps when the TV asks.

</details>

<details>
<summary><b>Install from a computer with adb</b></summary>
<br>

Turn on USB or network debugging on the TV, then:

```sh
adb connect <TV address>
adb install -r candil.apk
```

</details>

## Will it work on my device?

| Device | Does it work? |
|:--|:--|
| TVs and streaming sticks with Android TV or Google TV | Yes, with Android 8 or newer |
| Projectors and TV boxes with Android | Yes, with Android 8 or newer |
| Amazon Fire TV | Not tested yet |
| Samsung, LG, Roku and Apple TV | No, they don't run Android apps |

## Updates

When there's a new version, **Update Candil** appears at the top of the menu. Select it and follow the steps. Your favorites and history stay. The first time, your TV asks you to let Candil install apps.

Version 1.2 can't update itself. If you have it, install the new one by hand once, with the same address.

## En español

<details>
<summary><b>Qué es Candil y cómo instalarlo</b></summary>
<br>

**Prendés la tele y ya hay algo para ver.** Candil reúne más de 10.000 canales en vivo y gratuitos de todo el mundo. Aprende qué mirás y a qué hora, te avisa cuando empieza un programa y oculta los canales caídos. No pide cuenta ni tiene publicidad propia.

1. En el televisor, abrí Play Store e instalá **Downloader by AFTVnews**. Es gratis.
2. Abrí Downloader, escribí esta dirección, con el `https://`, y elegí **Go**:

   ```
   https://github.com/cyqlelabs/candil-releases/releases/latest/download/candil.apk
   ```

3. Cuando termine la descarga, elegí **Instalar**. La primera vez, el televisor pide permiso: entrá en **Configuración**, habilitá Downloader, volvé y elegí **Instalar** de nuevo.
4. Abrí Candil.

La app del celular Google TV tiene un control remoto con teclado, que ayuda mucho en el paso 2.

Funciona en televisores, proyectores y TV boxes con Android 8 o posterior. No funciona en Samsung, LG, Roku ni Apple TV.

Cuando hay una versión nueva, aparece **Actualizar Candil** arriba en el menú. Elegilo y seguí los pasos: tus favoritos y tu historial quedan. La primera vez, el televisor te pide que le permitas a Candil instalar apps. La versión 1.2 no se actualiza sola: si la tenés, instalá la nueva a mano una vez, con la misma dirección.

Candil no emite ni aloja canales. Muestra señales publicadas en internet por terceros; la disponibilidad depende de cada emisora y algunas solo se ven en su país.

</details>

---

<sub>Candil doesn't broadcast or host any channels. It plays streams that third parties publish on the internet. What's available depends on each broadcaster, and some channels only work in their own country. Channel names and logos belong to their owners.</sub>

<sub>This repository holds the app's releases, not its source code. Something not working? [Open an issue](https://github.com/cyqlelabs/candil-releases/issues).</sub>
