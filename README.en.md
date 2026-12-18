<p align="center">
  <a href="README.md">Español</a> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="susi-core.jpg" width="600" alt="Susi Core Community · Yosinmas Labs · 3.5″ USB · 480 × 320 · Windows">
</p>

<p align="center">
  <strong>Watch CPU and GPU temperatures on a 3.5″ USB screen while you play.</strong><br>
  Track load, RAM, disk usage and network speeds at a glance.
</p>

<p align="center">
  <a href="https://github.com/Yosinmas/susi-core/releases/download/v1.0.0-rc.4/SusiCore-Community-1.0-RC4.zip"><img src="download.svg" width="344" alt="Download the free Windows installer (ZIP)"></a><br>
  <strong>Windows 10 / 11 x64</strong> &nbsp;·&nbsp; <a href="https://github.com/Yosinmas/susi-core/releases/tag/v1.0.0-rc.4">1.0 RC4</a> &nbsp;·&nbsp; Free preview · Spanish interface<br>
  <a href="README.md">Guía en español</a> &nbsp;·&nbsp; <a href="https://github.com/Yosinmas/susi-core/releases/download/v1.0.0-rc.4/SusiCore-Community-1.0-RC4.zip">Direct ZIP download</a>
</p>

<p align="center">
  <img src="panel.gif" width="480" alt="Susi Core CPU, GPU and RAM gauges with nine animated backgrounds"><br>
  <em>45-second demo with sample readings · 480 × 320 landscape</em>
</p>

**[💙 Support Yosinmas Labs on Ko-fi](https://ko-fi.com/yosinmaslabs)** · Susi Core Community is free. Optional contributions help us test more USB displays.

## Will my screen work?

Check for **USB35INCHIPSV2** before installing. Some 3.5-inch displays sold as **Turing Smart Screen** or **TURZX** look identical but use different protocols.

| Requirement | Target configuration |
| --- | --- |
| Display | USB35INCHIPSV2 · Revision A · COM port · USB data cable |
| Hardware IDs | `VID_1A86` and `PID_5722` |
| System | Windows 10 or 11, 64-bit, with .NET Framework 4.8 |
| Permissions | A Windows account with administrator rights for setup |

Open **Device Manager → Ports (COM & LPT)** and select your display's port. Open **Properties → Details → Hardware Ids** and check both values.

## Install the preview

The app and installer are in Spanish. The instructions below use the exact labels you will see.

1. **[Download the RC4 ZIP](https://github.com/Yosinmas/susi-core/releases/download/v1.0.0-rc.4/SusiCore-Community-1.0-RC4.zip)** and extract all files to the same folder. On the [Releases page](https://github.com/Yosinmas/susi-core/releases), choose `SusiCore-Community-1.0-RC4.zip` under **Assets**. GitHub's *Source code* archives contain only the public documentation and graphics.
2. Quit any other app controlling the display. For an existing Susi Core installation, choose **Salir** (Exit) from its system tray menu. **Minimizar** (Minimize) keeps the USB port busy.
3. Double-click `Instalar-SusiCore.exe`. This preview installer is unsigned. Windows will ask for permission to install components and set up the temperature monitoring task.
4. If prompted, choose **Instalar todo** (Install all) to include the PawnIO driver or **Solo Susi Core** (Susi Core only) to skip it. Some readings, including CPU temperature, may be unavailable without the driver.
5. Double-click the tray icon next to the clock to open the panel. Use **Brillo** for brightness, **Giro** for orientation and **Fondo** for the animated background.

<details>
<summary>Verify the ZIP with SHA-256</summary>

Open PowerShell in your download folder and run `Get-FileHash .\SusiCore-Community-1.0-RC4.zip`. The published ZIP has this SHA-256 hash

```text
330acd73cfde7b68e5c809839d7a5d006315bfdfb474a00dce92d7a4bab8da42
```

</details>

## Choose an animation

Pick any of the **nine animated backgrounds** or select **Fondo → Modo carrusel**. Cycle every 30 seconds or every 1, 5 or 10 minutes. The app remembers your interval and keeps cycling in the tray. Choose **Desactivado** or select a specific background to stop.

- **Chispa** runs across a rotating planet, jumping over a house and a rocket, or rides a swing.
- **Susi IA** starts fanning herself when the CPU or GPU reaches 70 °C. **Cyber Fan** spins faster as CPU load rises. Neither animation changes your PC's fan settings.
- **Átomo de neón**, **Agujero negro**, **Retro Arcade**, **Calavera 3D** and **España · Brisa** round out the collection.

**Green ▲** shows upload speed and **red ▼** shows download speed. Three short dashes separate the readings. A single long dash indicates a missing reading.

## Troubleshooting and removal

- **Frozen image** — Click **Redibujar** to resend the image. Check the USB data cable, quit other display software and open **Ver registro** for the log.
- **Missing sensors** — Readings depend on the hardware. Integrated graphics may show the active GPU engine and shared memory.
- **Switch editions** — Community keeps the startup setting of another installed edition. Choose **Salir** to close the active panel, then open the other edition from the Start menu.
- **Uninstall** — Choose **Salir**, wait a few seconds and run `Quitar-SusiCore.cmd` from the extracted folder. PawnIO, settings and logs are retained.
- **[Report a problem](https://github.com/Yosinmas/susi-core/issues/new)** — Include your display model, Windows version and what happened. Hide usernames, serial numbers and personal file paths in screenshots.

## What's new in 1.0 RC4

Chispa now runs on a rotating planet with a diagonal road. Colored triangles distinguish upload and download speeds. Setup preserves the existing startup choice and avoids an unnecessary prompt once USB output is confirmed and the driver reports no warnings.

Susi Core Community is free to download. The application source code is private. See [third-party components and licenses](THIRD_PARTY.md) and the [original Spanish release notes](NOVEDADES.md).
