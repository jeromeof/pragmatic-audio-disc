# Pragmatic Audio for the FiiO SNOWSKY Disc

<img src="docs/icon.png" width="96" align="right" alt="Pragmatic Audio logo">

A music player made for the Disc's round screen: **parametric EQ with headphone profiles, A/B and blind A/B tests, Plex, Radio Paradise,
cloud drives, network shares, local music, audiobooks, effects and visualisations**. English and Simplified Chinese (简体中文).

> **Early test release (v0.1.0).** It has been built and tried in a simulator, **not on many real Discs yet**. That is why it is here:
> please try it and [tell me what happens](../../issues/new). It runs from the microSD card on top of FiiO's firmware and writes
> nothing to the Disc's own storage, so it is easy to remove.

![Now Playing, rim arcs, gestures](docs/hero.jpg)

## Download

**[Releases → PragmaticAudio-Disc-v0.1.0.zip](https://github.com/jeromeof/pragmatic-audio-disc/releases)** (about 5 MB)

Needs the Disc's firmware **V2.73 or later** (the version with third-party apps) and a microSD card (FAT32 or exFAT).

## Install

1. Unzip the download. You get one folder, `PragmaticAudio`.
2. Copy that folder to the **top level of the Disc's microSD card** (use the Disc's USB storage mode, or a card reader).
3. Eject the card properly and put it back in the Disc.
4. On the Disc open the **file browser**, go **into** the `PragmaticAudio` folder and choose **Install**.
   *(This is an app, not a firmware update: it is not in the system update menu.)*
5. **Pragmatic Audio** appears on the home screen. Tap it.

Put your music on the same card (any folders), or add Plex, a network share or a cloud drive from **Sources**.

## Going back to FiiO's player

- Hold **Power**, or **Settings → About → Close and go back to FiiO's player**.
- Restarting the Disc always starts FiiO's own software.
- To remove the app: **Uninstall** in the file browser, or delete the folder from the card.
- If it ever hangs: hold Power; if that does nothing, take the card out and restart.

## Using it

| | |
|---|---|
| Swipe left / right on Now Playing | previous / next track |
| Swipe down from the top | quick settings: Wi-Fi, Bluetooth, PEQ, Preference, Effects, brightness |
| Swipe up from the bottom | Sources, PEQ editing, A/B testing, visualisations |
| Long-press the artwork | full-circle visualisation |
| Settings → Language | Automatic, English or 简体中文 |

![PEQ and A/B testing](docs/peq.jpg)

While the app runs FiiO's player is stopped, so Wi-Fi, Bluetooth and the DAC (filters, DRE, S/PDIF, Bluetooth codecs) are handled by
Pragmatic Audio; the networks and pairings you made in FiiO's player are reused. Charging and USB are left to FiiO's firmware: to
copy music over USB, leave the app first.

## Feedback wanted

Please [open an issue](../../issues/new) and tell me:

- the Disc's firmware version, and whether you could **Install** the app and start it;
- what you did and what happened (a photo of the screen helps);
- the log: **Settings → About → Copy the log to the SD card** writes `pragmatic-audio-log.txt` to the card. Attach it (it holds
  no passwords, but look it over: it can show your music folder names and server addresses).

Chinese translation corrections are welcome too: the texts are in `assets/lang/zh-CN.tsv` inside the app folder, one
`English<TAB>中文` per line.

## 中文说明

这是为 SNOWSKY Disc 圆形屏幕打造的音乐播放器：参数均衡器（PEQ）与耳机配置、A/B 与 A/B 盲测、Plex、Radio Paradise、云盘、网络共享、本地音乐、有声书、音效与可视化。支持简体中文，设置 → 语言 可选“自动 / English / 简体中文”（自动会跟随 Disc 自身的语言设置）。

**这是早期测试版**，主要在模拟器中验证，真机测试还不多，欢迎反馈。它是运行在 microSD 卡上的应用，不会写入 Disc 内部存储，也不是固件升级。

**安装**：解压后把 `PragmaticAudio` 文件夹复制到 microSD 卡根目录 → 放回 Disc → 在 Disc 的文件浏览器中进入该文件夹，选择“安装” → 在主屏幕点击 Pragmatic Audio。需要固件 V2.73 及以上。
**返回 FiiO 播放器**：长按电源键，或 设置 → 关于 → 关闭并返回 FiiO 播放器。

![设置（模拟器截图）](docs/zh-dac.png)

## Support the work

Pragmatic Audio is free. If it is useful to you, a coffee helps pay for the work: **<https://buymeacoffee.com/pragmaticaudio>**
(there is also a QR code in the app, under Settings → About).

<img src="docs/coffee-qr.png" width="160" alt="Buy me a coffee QR code">

## Terms

Copyright © 2026 Pragmatic Audio. All rights reserved. Free for your own personal use on your own Disc. Please do not redistribute, sell
or modify it, or host it elsewhere: link to this page instead. Provided "as is", without warranty; use it at your own risk.
This project is not made, approved or supported by FiiO or SNOWSKY. It is not open source and this repository holds only the
download and its documentation. Third-party components and their licences are listed in `LICENSES.txt` inside the download.
