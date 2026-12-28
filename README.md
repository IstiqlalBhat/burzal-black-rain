<p align="center">
  <img src="images/banner.jpg" alt="Burzal: an abandoned border checkpoint in a misty forest" width="100%">
</p>

<p align="center">
  <b>A forest at an abandoned border crossing. A stream down the middle.<br>You hold one bank. The infected hold the other.</b>
</p>

<p align="center">
  <a href="https://github.com/IstiqlalBhat/burzal-black-rain/releases/latest"><img src="https://img.shields.io/github/v/release/IstiqlalBhat/burzal-black-rain?style=for-the-badge&label=download&color=8a1c1c" alt="Download the latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2b3a35?style=for-the-badge" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-2b3a35?style=for-the-badge" alt="macOS on Apple Silicon">
  <img src="https://img.shields.io/badge/single%20player-offline-2b3a35?style=for-the-badge" alt="Single player, offline">
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#how-a-match-works">How it works</a> ·
  <a href="#the-infected">The infected</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#if-something-goes-wrong">Help</a> ·
  <a href="#credits">Credits</a>
</p>

<br>

<img src="images/surrounded.jpg" alt="Five of the infected at arm's length" width="100%">

<table>
  <tr>
    <td width="50%"><img src="images/far-bank.jpg" alt="The infected come out of the trees"></td>
    <td width="50%"><img src="images/road.jpg" alt="The forest road in the mist"></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/closing-in.jpg" alt="A wave closing in"></td>
    <td width="50%"><img src="images/brute.jpg" alt="The Brute"></td>
  </tr>
</table>

<p align="center"><sub>All pictures were taken in the game.</sub></p>

## Download

### Windows

Download **all three files into the same folder**, then open the first one.

1. [`Burzal-1.0.0-Windows-Setup.exe`](https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/Burzal-1.0.0-Windows-Setup.exe) (2 MB, open this one)
2. [`Burzal-1.0.0-Windows-Setup-1.bin`](https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/Burzal-1.0.0-Windows-Setup-1.bin) (1.9 GB)
3. [`Burzal-1.0.0-Windows-Setup-2.bin`](https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/Burzal-1.0.0-Windows-Setup-2.bin) (0.9 GB)

> [!NOTE]
> Windows may say it *protected your PC*, because the installer is not signed. Choose **More info**, then **Run anyway**. No administrator rights are needed, and the game uninstalls like any other app.

### Mac (M1 or newer)

1. Download **both** files into the same folder, and wait until both are finished:
   - [**Burzal-1.0.0-Mac-AppleSilicon.dmg**](https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/Burzal-1.0.0-Mac-AppleSilicon.dmg) (2.0 GB)
   - [**Burzal-1.0.0-Mac-AppleSilicon.002.dmgpart**](https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/Burzal-1.0.0-Mac-AppleSilicon.002.dmgpart) (1.4 GB)
2. Open the first one, the **.dmg**. It finds the second part by itself.
3. Drag **Burzal** onto **Applications** and open it there.

> [!NOTE]
> If macOS says it could not verify Burzal, choose **Done**, open **System Settings > Privacy & Security**, scroll down and choose **Open Anyway**. This is needed only once. The game is not registered with Apple, which is why the Mac asks.

<details>
<summary><b>Or let Terminal do it</b></summary>
<br>

This downloads both parts, checks them and opens the disk image:

```bash
cd ~/Downloads && F=Burzal-1.0.0-Mac-AppleSilicon
for f in $F.dmg $F.002.dmgpart; do curl -fL -C - -O "https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/$f"; done
curl -fsL "https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/SHA256SUMS.txt" | grep Mac | shasum -a 256 -c && open $F.dmg
```

</details>

### What you need

| | Windows | Mac |
|---|---|---|
| **System** | Windows 10 or 11, 64-bit | macOS 11 or newer, Apple Silicon |
| **Memory** | 16 GB | 16 GB |
| **Graphics** | 6 GB of video memory or more | built in |
| **Free disk space** | 10 GB while installing, 7 GB after | 14 GB while installing, 7 GB after |

The game picks a quality level for your computer on the first start. You can change it in **SETTINGS > GRAPHICS > QUALITY**. On a Mac, start with the level it picks: the Mac version is new and was tested by an automatic player on M1 Macs with macOS 15 and 26.

## How a match works

- **Clear the wave and you take the round.** If they kill you, they take it.
- **First to 6 rounds wins.**
- **After two minutes comes overtime.** Hold the bridge for three seconds to take the round. An infected standing on it blocks you.
- **The waves grow.** Three infected come in the first round, five in the second, and new kinds join as you go.
- **You carry two rifles:** an M4 for when they are close, and a bolt-action sniper rifle for the far bank.
- **They see and hear.** A shot carries through the forest. Stay quiet and you choose when it starts, but not for long: in the end they come anyway.

> [!TIP]
> Wear headphones and choose **SETTINGS > AUDIO > OUTPUT > HEADPHONES 3D**. You will hear where they are before you see them.

## The infected

| | From round | What to expect |
|---|:---:|---|
| **Runner** | 1 | Comes at a run, and you can't jog away from it. Light: one shot to the head. |
| **Drifter** | 1 | Walks at you and does not stop. Takes seven body shots, or one to the head. |
| **Medic** | 1 | Walks until about 7 metres away, then runs. |
| **Sillwalker** | 2 | Creeps low on its knuckles and claws. The head is hard to hit. |
| **Screamer** | 2 | Weak, but shoot it first. Its scream brings every infected within 60 metres. A hit cuts the scream short. |
| **Crawler** | 2 | Drags itself through the ferns, grabs your ankle and pulls your view down. |
| **Conscript** | 2 | Still wears his vest and helmet. One sniper round knocks the helmet off. |
| **Brute** | 3 | 2.1 metres tall, and shrugs off body shots. Its slam throws you back. |

## Controls

| | Keyboard and mouse | Gamepad |
|---|---|---|
| Move / look | <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> / mouse | left / right stick |
| Fire / aim | left / right mouse button | RT / LT or LB |
| Reload | <kbd>R</kbd> | X |
| Fire mode | <kbd>B</kbd> | D-pad up |
| Sprint, or hold your breath while scoped | <kbd>Shift</kbd> | L3 |
| Walk quietly | <kbd>Alt</kbd> | |
| Crouch / prone | <kbd>C</kbd> / <kbd>Z</kbd> | B / D-pad down |
| Jump, stand up | <kbd>Space</kbd> | A |
| Switch rifle | <kbd>1</kbd> <kbd>2</kbd> or the wheel | Y |
| Inspect the rifle | <kbd>I</kbd> | |
| Pause | <kbd>Esc</kbd> | Start |
| FPS counter | <kbd>F3</kbd> | |

## If something goes wrong

- **It isn't smooth.** Lower **SETTINGS > GRAPHICS > QUALITY**. The first few minutes can stutter while the game prepares its shaders.
- **The Windows installer asks for a disk or a file.** One of the two `.bin` files is missing, or isn't in the same folder as the `.exe`.
- **The Mac cannot open the disk image.** Both files must be in the same folder, with their names unchanged, and completely downloaded. Safari sometimes opens the first one before the second has arrived: close the message and open it again.
- **Something else?** [Open an issue](https://github.com/IstiqlalBhat/burzal-black-rain/issues) and say which computer you have. The game's log helps a lot:
  - Windows: `%USERPROFILE%\AppData\LocalLow\Burzal\Burzal\Player.log`
  - Mac: `~/Library/Logs/Burzal/Burzal/Player.log`

The game needs no account and plays without the internet. Unity, the engine it is made with, may send its standard hardware statistics when you start the game online.

To check your downloads, compare them with [`SHA256SUMS.txt`](https://github.com/IstiqlalBhat/burzal-black-rain/releases/download/v1.0.0/SHA256SUMS.txt).

## Credits

Burzal is made with Unity and uses Steam Audio for its 3D sound. Many people's work is in it: scanned plants and ground, motion capture, animations and sound recordings. They are all listed in the [credits](credits/CREDITS.md) and the [sound credits](credits/SOUND_CREDITS.md), and in the game under **CREDITS**.

The game is free to download and play. Its art and sound keep their own licences, so this repository is not open source.
