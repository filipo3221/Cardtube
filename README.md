# CardTube

A video player for the M5Stack Cardputer ADV. Download videos over Wi-Fi or add your own, then watch them with sound from the SD card.

![output](https://github.com/user-attachments/assets/7f8f8ea5-b21c-4171-a995-a934dd9eebc2)

## What's new in 3.0
Audio downloads, seeking, volume control, resume, a progress bar and better sync. See [the full update notes](UPDATE_3.0.md).

## Features
- MJPEG video with synced WAV audio
- Downloads with progress, speed, pause, cancel and auto resume
- Seeking, volume control and progress bar
- Remembers where you stopped in each video
- No PSRAM needed

## What you need
- Cardputer ADV (V1.1 does not work yet; testers are welcome)
- SD card formatted as FAT32

## Install
1. Download the latest `.bin` file from this repository.
2. Copy it to your SD card and start it from Launcher.

## Download videos
1. In **SETTINGS**, pick your Wi-Fi network, enter the password and press **CONNECT**.
2. Open **ONLINE**, choose a video and press **Enter**.
3. When it finishes, play it from **SD CARD**. No internet needed.

A `*` next to a video means it has audio.

## Add your own videos
<img width="480" height="270" alt="output" src="https://github.com/user-attachments/assets/bfdf3163-9816-40f7-ba04-2ed59a349d85" />

Convert your video with [ffmpeg](https://ffmpeg.org):

```bash
ffmpeg -i input.mp4 -vf "scale=240:135:force_original_aspect_ratio=decrease,pad=240:135:(ow-iw)/2:(oh-ih)/2,fps=15" -q:v 8 -an -f mjpeg myvideo.mjpeg
ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 -c:a pcm_s16le myvideo.wav
```

Copy the files to the SD card using the same name:

```
/Cardtube/Videos/myvideo.mjpeg
/Cardtube/Audios/myvideo.wav
```

The first playback shows "Preparing..." while CardTube builds an index.

## Controls
| Where | Key | Action |
|---|---|---|
| Menus | `Tab` | Next tab |
| Lists and settings | `;` / `.` | Up / down |
| Online | `R` | Reload list |
| Settings | `[` / `]` | Brightness |
| Download | `Space` / `Del` / `` ` `` | Pause / cancel / back |
| Player | `Space` | Pause |
| Player | `A` / `D` | Back / forward 5 s |
| Player | `O` / `P` | Volume down / up |
| Player | `[` / `]` | Brightness down / up |
| Player | `` ` `` | Exit |

## Planned
- Thumbnails
- Streaming without downloading

## About me
I am a **solo** developer experimenting with electronic devices. I don't work on this project 24/7. I update it whenever I have free time between school and daily chores.

I **value** your **privacy**. Unlike big companies, I have no interest in your data. I'm just a human building cool things!

## Copyright & Disclaimer
* **CardTube** is an unofficial, community-driven project and is **not affiliated with, authorized, maintained, sponsored, or endorsed by YouTube or Google.**
* All trademarks, logos, and brand names are the property of their respective owners.
* This tool is intended for **educational and testing purposes only**. 
* The developer is not responsible for any misuse of this software or for the content downloaded by the users. Please respect the copyright of content creators.
