# CardTube 1.4

## New
- Online downloads now fetch the matching audio too
- Seek back and forward 5 seconds
- Volume and brightness control during playback, saved between restarts
- On-screen progress bar with time and volume
- Each video resumes where you left off
- Lists wrap around from the last item to the first

## Improved
- Better audio and video sync, using a frame index
- Faster downloads with real speed display and auto resume
- WAV files are read from their header, so they no longer need to be 22050 Hz mono

## Fixed
- Half-downloaded videos no longer appear on the SD card tab
- Wi-Fi passwords can contain `;` `.` `[` `]`
- Long online lists are no longer cut off
- Exiting the download screen with `` ` `` now works

## Upgrading from 1.3
Delete any half-downloaded videos from your SD card and download them again. The first time you play a video, CardTube shows "Preparing..." while it builds the index.
