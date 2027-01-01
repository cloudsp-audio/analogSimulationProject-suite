<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/cloudsp-logo-reversed.svg">
    <img alt="ClouDSP" src="images/cloudsp-logo-color.svg" width="260">
  </picture>
</p>

<h1 align="center">Analog Simulation Project: the complete suite</h1>

<p align="center">
  Two equalizers, two compressors and a chorus, in the spirit of classic analog gear.<br>
  <b>Five free plugins in one download.</b> VST3 and CLAP. Open source.
</p>

![The five ASP plugins: Pullteq P-A1, Pullteq M-5E, LA-AA, 1976 and June-16th Chorus](images/asp-suite-banner.jpg)

## Download

Each pack holds all five plugins as VST3 and CLAP, with their PDF manuals and install steps.
There is no AU or AAX version, so they do not work in Logic Pro, GarageBand or Pro Tools.

| Your system | Download everything | Size |
|---|---|---|
| **Windows** 10 and 11, 64-bit | **[ASP-Suite-Windows-x64.zip](https://github.com/cloudsp-audio/analogSimulationProject-suite/releases/latest/download/ASP-Suite-Windows-x64.zip)** | 43 MB |
| **macOS** 12 or newer, Apple Silicon and Intel | **[ASP-Suite-macOS-universal.zip](https://github.com/cloudsp-audio/analogSimulationProject-suite/releases/latest/download/ASP-Suite-macOS-universal.zip)** | 109 MB |
| **Linux** Ubuntu 22.04 or similar and newer, 64-bit | **[ASP-Suite-Linux-x64.tar.gz](https://github.com/cloudsp-audio/analogSimulationProject-suite/releases/latest/download/ASP-Suite-Linux-x64.tar.gz)** | 68 MB |

No account, no licence key, no installer. Want only one plugin, or want to support the project? Get
them one by one, for 0 or any price you like, on [Gumroad](https://cloudsp.gumroad.com).

## Install

1. Unzip the pack and close your DAW.
2. Copy **everything inside** the pack's `VST3` or `CLAP` folder into the matching folder below. You
   need only one format. Not sure which? Take VST3, most DAWs support it.
3. Start the DAW and scan for new plugins.

| System | VST3 folder | CLAP folder |
|---|---|---|
| Windows | `C:\Program Files\Common Files\VST3` | `C:\Program Files\Common Files\CLAP` |
| macOS | `~/Library/Audio/Plug-Ins/VST3` | `~/Library/Audio/Plug-Ins/CLAP` |
| Linux | `~/.vst3` | `~/.clap` |

- **Windows:** click Continue when Windows asks for administrator permission.
- **macOS:** Finder hides the Library folder in your home folder. This Terminal line creates the plugin
  folders if needed and opens them:
  `mkdir -p ~/Library/Audio/Plug-Ins/VST3 ~/Library/Audio/Plug-Ins/CLAP && open ~/Library/Audio/Plug-Ins`
- **Linux:** the folders are hidden. Create them with `mkdir -p ~/.vst3 ~/.clap`, and press Ctrl+H in
  most file managers to see them.

**On a Mac, one more step.** The plugins are not signed with a paid Apple certificate, so macOS
blocks them at first. After copying, open Terminal, paste this line and press Enter. It changes
only the ASP plugins and shows no message when it works:

```sh
find ~/Library/Audio/Plug-Ins -maxdepth 2 -name "ASP*" -exec xattr -dr com.apple.quarantine {} +
```

**In FL Studio,** use the VST3 versions to see the presets in FL Studio's own preset menu.

## The plugins

| Plugin | Use it for | Inspired by |
|---|---|---|
| [Pullteq P-A1](#asp-pullteq-p-a1) | Weight in the lows, air in the highs | Pultec EQP-1A |
| [Pullteq M-5E](#asp-pullteq-m-5e) | Body and bite in the mids | Pultec MEQ-5 |
| [LA-AA](#asp-la-aa) | Smooth leveling of vocals and bass | Teletronix LA-2A |
| [1976](#asp-1976) | Fast, punchy compression for drums | UREI 1176 |
| [June-16th Chorus](#asp-june-16th-chorus) | Width and movement | The chorus of the Roland Juno-60 |

Every plugin also has factory presets, A/B compare, input and output trims, a dry/wet mix, and
optional 2x or 4x oversampling, set separately for playback and export.

**[Watch the 30-second tour of all five](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/asp-suite-tour.mp4)** (picture only, no sound). To hear
them, load a plugin on your own track and step through its presets.

### ASP Pullteq P-A1

**Inspired by the Pultec EQP-1A.** A passive tube equalizer for broad, musical moves. Boost and cut the same low frequency at once for a deep but tight low end, open up the top with a boost you can make narrow or wide, and soften harsh highs with a separate cut. 48 presets.

![ASP Pullteq P-A1 with its controls moving](images/pullteq-pa1-moving.webp)

<details>
<summary><b>More pictures and videos</b></summary>

The plain interface:

![ASP Pullteq P-A1 interface](images/pullteq-pa1-interface.png)

![ASP Pullteq P-A1 from the side](images/pullteq-pa1-hero.jpg)

![ASP Pullteq P-A1 from the front](images/pullteq-pa1-front.jpg)

Videos (no sound): [front](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/pullteq-pa1-front.mp4) · [side](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/pullteq-pa1-hero.mp4)

</details>

[Manual (PDF)](https://github.com/cloudsp-audio/asp-pullteq-pa1/releases/download/v1.1.0/ASP-Pullteq-P-A1-1.1.0-Manual.pdf) · [Source code](https://github.com/cloudsp-audio/asp-pullteq-pa1) · [Gumroad](https://cloudsp.gumroad.com/l/asp-pullteq-pa1)

### ASP Pullteq M-5E

**Inspired by the Pultec MEQ-5.** A passive tube equalizer made only for the midrange, where voices, guitars and snares have their body and their bite. A low peak, a dip and a high peak work at the same time and pull on each other. 46 presets.

![ASP Pullteq M-5E with its controls moving](images/pullteq-m5e-moving.webp)

<details>
<summary><b>More pictures and videos</b></summary>

The plain interface:

![ASP Pullteq M-5E interface](images/pullteq-m5e-interface.png)

![ASP Pullteq M-5E from the side](images/pullteq-m5e-hero.jpg)

![ASP Pullteq M-5E from the front](images/pullteq-m5e-front.jpg)

Videos (no sound): [front](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/pullteq-m5e-front.mp4) · [side](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/pullteq-m5e-hero.mp4)

</details>

[Manual (PDF)](https://github.com/cloudsp-audio/asp-pullteq-m5e/releases/download/v1.0.0/ASP-Pullteq-M-5E-1.0.0-Manual.pdf) · [Source code](https://github.com/cloudsp-audio/asp-pullteq-m5e) · [Gumroad](https://cloudsp.gumroad.com/l/asp-pullteq-m5e)

### ASP LA-AA

**Inspired by the Teletronix LA-2A.** A tube optical leveling amplifier with two main knobs. The release is quick at first and then slow, so it follows the music. Good for keeping vocals, bass and keys steady. 39 presets.

![ASP LA-AA with its controls moving](images/la-aa-moving.webp)

<details>
<summary><b>More pictures and videos</b></summary>

The plain interface:

![ASP LA-AA interface](images/la-aa-interface.png)

![ASP LA-AA from the side](images/la-aa-hero.jpg)

![ASP LA-AA from the front](images/la-aa-front.jpg)

Videos (no sound): [front](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/la-aa-front.mp4) · [side](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/la-aa-hero.mp4)

</details>

[Manual (PDF)](https://github.com/cloudsp-audio/asp-la-aa/releases/download/v1.1.0/ASP-LA-AA-1.1.0-Manual.pdf) · [Source code](https://github.com/cloudsp-audio/asp-la-aa) · [Gumroad](https://cloudsp.gumroad.com/l/asp-la-aa)

### ASP 1976

**Inspired by the UREI 1176.** A very fast FET compressor and limiter that can catch the start of a drum hit. Choose one of four ratios, or press all four buttons for a much more aggressive sound. 40 presets.

![ASP 1976 with its controls moving](images/1976-moving.webp)

<details>
<summary><b>More pictures and videos</b></summary>

The plain interface:

![ASP 1976 interface](images/1976-interface.png)

![ASP 1976 from the side](images/1976-hero.jpg)

![ASP 1976 from the front](images/1976-front.jpg)

Videos (no sound): [front](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/1976-front.mp4) · [side](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/1976-hero.mp4)

</details>

[Manual (PDF)](https://github.com/cloudsp-audio/asp-1976/releases/download/v1.0.1/ASP-1976-1.0.1-Manual.pdf) · [Source code](https://github.com/cloudsp-audio/asp-1976) · [Gumroad](https://cloudsp.gumroad.com/l/asp-1976)

### ASP June-16th Chorus

**Inspired by the chorus of the Roland Juno-60.** A stereo chorus with three types, from a slow, soft shimmer to a fast wobble. Set the width from mono to extra wide, and add the soft noise of the old circuit if you like it. 12 presets.

![ASP June-16th Chorus with its controls moving](images/june-16th-moving.webp)

<details>
<summary><b>More pictures and videos</b></summary>

The plain interface:

![ASP June-16th Chorus interface](images/june-16th-interface.png)

![ASP June-16th Chorus from the side](images/june-16th-hero.jpg)

![ASP June-16th Chorus from the front](images/june-16th-front.jpg)

Videos (no sound): [front](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/june-16th-front.mp4) · [side](https://cloudsp-audio.github.io/analogSimulationProject-suite/videos/june-16th-hero.mp4)

</details>

[Manual (PDF)](https://github.com/cloudsp-audio/asp-june-16th/releases/download/v1.0.0/ASP-June-16th-Chorus-1.0.0-Manual.pdf) · [Source code](https://github.com/cloudsp-audio/asp-june-16th) · [Gumroad](https://cloudsp.gumroad.com/l/asp-june-16th)

## What is the Analog Simulation Project?

ASP is a series of plugins by ClouDSP inspired by classic analog studio equipment. For each one we
collect what is published about the hardware: official documents, measurements and write-ups by audio
engineers. We also measure existing software. Then we write our own model, test it and draw our own
interface. The manuals show graphs of what each plugin does. We did not
measure hardware units ourselves, so we do not claim that any plugin matches or is identical to one.

## Source code

Everything is free software under the [AGPL-3.0](LICENSE). This page is only for downloads. The
source code of the exact versions in this suite is here:

| Plugin | Version | Source |
|---|---|---|
| ASP Pullteq P-A1 | 1.1.0 | [asp-pullteq-pa1](https://github.com/cloudsp-audio/asp-pullteq-pa1/tree/v1.1.0) |
| ASP Pullteq M-5E | 1.0.0 | [asp-pullteq-m5e](https://github.com/cloudsp-audio/asp-pullteq-m5e/tree/v1.0.0) |
| ASP LA-AA | 1.1.0 | [asp-la-aa](https://github.com/cloudsp-audio/asp-la-aa/tree/v1.1.0) |
| ASP 1976 | 1.0.1 | [asp-1976](https://github.com/cloudsp-audio/asp-1976/tree/v1.0.1) |
| ASP June-16th Chorus | 1.0.0 | [asp-june-16th](https://github.com/cloudsp-audio/asp-june-16th/tree/v1.0.0) |

They share one base, [asp-framework](https://github.com/cloudsp-audio/asp-framework). The licences of
the open-source libraries inside are in each pack, in the folder "Licences and changes".

## Help

Something does not work? [Open an issue](https://github.com/cloudsp-audio/analogSimulationProject-suite/issues)
and tell us your system, your DAW, the plugin and what happened.

## Independence and trademarks

The ASP plugins are independent works by ClouDSP. "Inspired by" means only this: we studied publicly
available information about how the original hardware works, measured the output of existing software,
and wrote our own models.

- They are not made, licensed, sponsored or endorsed by the makers of the original hardware or by any
  other company, and ClouDSP has no connection to them.
- They contain no code, artwork or other material from any hardware or plugin maker. The code, the
  graphics and the names are our own.
- They do not claim to be the original hardware or an official version of it.

Pultec, EQP-1A, MEQ-5, Teletronix, LA-2A, UREI, 1176, Roland and Juno-60 are trademarks of their owners, named here only to say which hardware inspired each plugin.
VST is a registered trademark of Steinberg Media Technologies GmbH.

© 2026–2027 ClouDSP.
