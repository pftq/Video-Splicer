# Video-Splicer
Trim or join MP4s without re-encoding, fast & lossless edits.*

*except crops which require re-encoding.

Download: https://github.com/pftq/Video-Splicer/releases/tag/20261105<br>
You may also find these useful (one-click to download all [here](https://drive.google.com/drive/folders/1nvQFC5uwsZlf-82LuskCP-qut9xHw-lt?usp=sharing)):\
• [Video Player](https://github.com/pftq/Video-Player) (extremely fast, no bloat, stripped-down from other tools)\
• [Video Compare](https://github.com/pftq/Video-Compare) (to check export errors, differences, etc)\
• [MP4 Audio Delay Fix](https://github.com/pftq/MP4-Audio-Delay-Fix) (20ms delay at start of file)\
• [Video Debanding](https://github.com/pftq/Video-Debanding) (fixes quality issues with repeat re-processing/compression)\
• [Video Frame Sync](https://github.com/pftq/Video-Frame-Sync) (syncing 2 files that drift out of sync)\
• [Video Color Match](https://github.com/pftq/VideoColorMatch) (correcting color grading drift)\
• [Video Mask](https://github.com/pftq/Video-Mask) (mask, sync, color-correct, and merge changes in one tool)\
• [Video To Selective Color](https://github.com/pftq/Video-To-Selective-Color) (selectively leave things in color on black-and-white video)\
• [Video Freckles Remover](https://github.com/pftq/Video-Freckles-Remover) (basic skin airbrushing/cleanup)\
• [Adobe CS5 MP4 Fix for Color Tint](https://github.com/pftq/Adobe-CS5-MP4-Fix-for-Color-Tint) (fixes the pink tint old Premiere adds to MP4s)\
• [Adobe Force Preview](https://github.com/pftq/Adobe-Force-Preview) (force preview rendering on timeline)\
• [Screencaps Generator](https://github.com/pftq/Screencaps-Generator) (smart screencaps selection + gallery grid sheet)

I remember other tools used to exist for this but for the life of me can't remember what they were, so this is more for my own sanity more than anything else - was easier just to quickly make this while I was already playing around a lot with FFMPEG.  It also works on audio files (MP3s).

<img width="1231" height="1277" alt="image" src="https://github.com/user-attachments/assets/f13ebb2d-f7bf-49b2-9efd-6fe99cac2a88" />


Credits:
- Python, application runtime
- Tcl/Tk, user interface
- Pillow, image previews
- PyAV / FFmpeg, media inspection, preview decoding, and lossless trimming/joining
- PyInstaller, Windows executable packaging
