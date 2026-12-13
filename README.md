# BrixKraft Download Manager

A download manager for Windows. It splits each file over up to 16 connections, takes over downloads from your browser, and picks up where it stopped when your internet drops.

[Try it free for 7 days](https://brixkraft.gumroad.com/l/download-manager-trial) | [See prices and the live demo](https://brixkraft.gumroad.com/l/download-manager)

![Main window with sample downloads](images/main-window.png)

This is the public home of the app: what it does, how to set it up, and where to report a problem. The app is paid software, so its source code is not in this repository.

## What it does

- Up to 16 connections per file, and 8 downloads at a time
- Pause and resume, when the server supports it
- Takes over downloads from Chrome with the included browser extension
- Scheduler: start a queue at a set time, and shut down the PC when it is done
- Speed cap
- Torrent files and magnet links
- Saves video and audio from web pages, for content you own or have permission to keep
- Trims clips, and converts to MP3 or MP4
- Takes links from your phone over your own Wi-Fi
- Unpacks finished zip files and sorts downloads into folders by type
- Updates itself, and does not restart during a download

More connections help most when a server limits the speed of each one. If one connection already fills your internet line, more cannot add speed. The trial is the best way to check.

| Choose the name and folder | Plan the night queue |
|---|---|
| ![Download file info window](images/download-file-info.png) | ![Scheduler window](images/scheduler.png) |

## Requirements

- 64-bit Windows
- Chrome for the browser extension. It is also made for Edge, Brave and Opera, which are not tested yet.
- Internet to activate a license, and at least once every 30 days after that

## Install

1. Get the installer from the [free trial page](https://brixkraft.gumroad.com/l/download-manager-trial) and run it. Choose **Only for me** for the smoothest updates.
2. Windows may say the publisher is unknown, because the installer does not have a paid signing certificate yet. If you got the file from our Gumroad page, click **More info**, then **Run anyway**.
3. In the app, open **Options**, then **Browser**, and press **Open folder**.
4. In Chrome, open `chrome://extensions`, turn on **Developer mode**, press **Load unpacked** and pick that folder.

The extension is not in the Chrome Web Store. Each Chrome profile needs its own copy.

## Trial, Free mode and license

| | Free mode | Trial and licensed |
|---|---|---|
| Connections per file | 2 | 16 |
| Downloads at the same time | 2 | 8 |
| Browser takeover | Yes | Yes |
| Scheduler, speed cap by time, torrents, video, convert, phone, auto unpack | No | Yes |

Every feature is on for 7 days. After that the app keeps working in Free mode until you add a license. Licenses are for one year or lifetime, and one seat is one PC. You can move a seat to another PC in **Options**, then **License**.

## What the app sends

- **License check:** your license key and a scrambled ID of your PC go to our license server, which confirms the key with Gumroad. The server stores both only as hashes, with the first and last check dates.
- **Updates:** the app asks our update server for the latest version. You can turn this off in Options. The video engine also updates itself from its own project.
- **Downloads:** go straight from the website to your PC, not through us.

Your download list and settings stay on your PC.

## Fair use

Save only content you own or have permission to keep, and follow the terms of each website. The app does not remove copy protection.

## Report a problem

Open an [issue](../../issues) with your Windows version, the app version shown next to the logo, and what happened. Do not post your license key.

## Credits

Made by BrixKraft. The app runs aria2, yt-dlp and FFmpeg as separate programs under their own licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Chrome, Edge, Brave, Opera and Windows are trademarks of their owners, who have no connection with this product.

Copyright 2026 BrixKraft. All rights reserved.
