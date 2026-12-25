# 4ndr0666 ENCODING GUIDE

The most compatible encoding workflow that produces video files that work across all broswers 95% of the time is as follows: 
- Container = **MP4**
- Codec = **H.264 video** 
- Audio = **AAC audio**
- Color = **8-bit 4:2:0**
- Profile = **faststart** * (*this puts the moov atom/index in front*)

```bash
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart output.mp4
```

---

### Table Of Contents

> 1. [Why Does The Video Break?](#why)
> 2. [FFMPEG Install](#install) 
> 3. [Probe The Video](#check) 
> 4. [Step 2a — 5-Second Fix (remux, no quality loss)](#remux) 
> 5. [Step 2b — Full Fix (re-encode)](#reencode) 
> 6. [Using HandBrake](#gui) 
> 7. [Fixing The Source](#sources) 
> 8. [Cheat-Sheet](#matrix)

<a id="why"></a>
## Why Does The Video Break?

“MP4” is only a box. What matters is what is _inside_ the box, and how the box is laid out. A file can be a perfectly valid MP4 that VLC plays happily and still be unplayable in a browser, because browsers ship a very small set of decoders and refuse everything else. This is not a FileDitch limitation — the same file will fail on any host that streams it to a `<video>` tag. The usual culprits, roughly in order of how often we see them:

- **HEVC / H.265 video.** iPhones (“High Efficiency” mode), newer Android phones, GoPros, drones and many screen recorders default to it. Safari plays it, Chrome and Firefox mostly don't. Symptom: sound but black picture, or no playback at all.
- **Index at the end of the file (no faststart).** MP4 stores a table of contents (the `moov` atom). Most encoders write it at the _end_. The browser then has to download the whole file before it can start, seeking breaks, and on large files playback silently fails. Symptom: endless spinner, works only after fully downloading.
- **10-bit or 4:2:2 / 4:4:4 colour.** “High 10”, “High 4:2:2” H.264 profiles from cameras, capture cards and editing exports. Hardware decoders in browsers only do 8-bit 4:2:0. Symptom: green/pink smear, or nothing.
- **Wrong audio codec.** AC-3 / E-AC-3 (Dolby), DTS, FLAC, PCM, ALAC or Opus inside an MP4. Symptom: video plays, audio silent.
- **Wrong container.** `.mov` from Apple apps, `.mkv` from OBS or rips, `.avi`, `.wmv`, `.flv`, `.ts`. Even when the codec inside is fine, browsers have partial or no support for the container.
- **Pro / intermediate codecs.** ProRes, DNxHD, MJPEG, Cineform, AV1 in an MP4 (Firefox and Safari lag on AV1). Symptom: nothing plays anywhere.
- **Truncated or corrupted file.** A recording that was interrupted, or an upload that was cut off. The index never got written. Symptom: plays in nothing, ffmpeg says `moov atom not found`. Only a re-encode with recovery tools can help, see the note under [re-encode](#reencode).

**Good news:** every one of these has the same fix. Convert to H.264 + AAC in an MP4 with faststart. That combination plays in Chrome, Firefox, Safari, Edge, on desktop, iOS and Android, in Discord and Telegram previews, and in every player ever made.

<a id="install"></a>
## FFMPEG Install

Grab the latest FFMPEG official release [HERE](https://ffmpeg.org) from the official website. FFMPEG is the free, open-source tool that every video app is secretly built on. It is a command-line program. Install it once, then you can fix any file in seconds.

- *Tip: to get a file's path into Terminal, type `ffmpeg -i` and then **drag the file from Finder into the Terminal window**. It pastes the full path, spaces escaped and all.*

<a id="check"></a>
## Probe The Video

Run `ffprobe` against the video to see if you can use the fast path FFMPEG offers. 

```bash
ffprobe -v error -show_entries stream=codec_type,codec_name,profile,pix_fmt -of default=nw=1 input.mp4
```

You are looking for exactly this:

```text
codec_name=h264
profile=High          ← Baseline, Main or High are all fine. “High 10” or “High 4:2:2” are NOT.
codec_type=video
pix_fmt=yuv420p       ← must be yuv420p. yuv420p10le, yuv422p, yuv444p = broken in browsers.
codec_name=aac
codec_type=audio
```

If you see `hevc`, `av1`, `prores`, `mjpeg`, `ac3`, `eac3`, `dts`, `flac`, `pcm_*`, `opus`, or a pix\_fmt that isn't `yuv420p`, skip to [step 2b](#reencode). If it all looks right, step 2a is enough.

To check whether the index is already at the front:

```bash
ffprobe -v trace -i input.mp4 2>&1 | grep -m2 -E "type:'(moov|mdat)'"
```

If `moov` is printed before `mdat`, you have faststart already. If `mdat` comes first (or moov is missing entirely), you don't.

<a id="remux"></a>
## Step 2a — 5-Second Fix (remux, no quality loss)

If the video is already H.264 yuv420p and the audio is AAC, the only problem is the layout or the container. A **remux** just rewrites the box without touching the picture: it takes seconds, even for a 20 GB file, and loses nothing.

```bash
ffmpeg -i input.mp4 -c copy -movflags +faststart output.mp4
```

The same command turns a `.mov` or `.mkv` into an MP4, provided the codecs inside are browser-friendly:

```bash
ffmpeg -i recording.mkv -c copy -movflags +faststart recording.mp4
ffmpeg -i clip.mov -c copy -movflags +faststart clip.mp4
```

If ffmpeg complains with something like `Could not find tag for codec` or the output still doesn't play, the codec is the problem, not the container. Go to 2b.

**Audio-only fix:** picture is H.264 but audio is AC-3/DTS/FLAC/Opus? Copy the video, convert only the audio:

```bash
ffmpeg -i input.mp4 -c:v copy -c:a aac -b:a 192k -movflags +faststart output.mp4
```

<a id="reencode"></a>
## Step 2b — Full Fix (re-encode)

This decodes the video and encodes it again as H.264. It takes a while (roughly real-time on a laptop for 1080p, faster with a decent CPU) but the result plays _everywhere_.

```bash
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -profile:v high -level 4.1 -c:a aac -b:a 192k -movflags +faststart output.mp4
```

What the knobs mean, so you can tweak them:

| flag | meaning |
| --- | --- |
| `-c:v libx264` | Encode video as H.264, the universally supported codec. |
| `-crf 20` | Quality. Lower = better and bigger. 18 is visually lossless, 23 is the default, 26 is “fine for a meme”. Try 18–24. |
| `-preset medium` | Speed vs. compression. `fast` / `veryfast` encode much quicker with slightly bigger files. `slow` squeezes it smaller. Quality at a given CRF is basically the same. |
| `-pix_fmt yuv420p` | 8-bit 4:2:0 colour. **The one people forget.** Without it a 10-bit source stays 10-bit and Chrome won't touch it. |
| `-profile:v high -level 4.1` | Keeps the H.264 features inside what every phone's hardware decoder can do. Use `-level 5.1` for 4K. |
| `-c:a aac -b:a 192k` | AAC audio at 192 kbps. Plenty for anything; 128k if you want it smaller. |
| `-movflags +faststart` | Put the index at the front so playback starts immediately and seeking works. |

### Useful variants

```bash
# Downscale 4K to 1080p (keeps aspect ratio) — much smaller, plays smoother on phones
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -vf "scale=-2:1080" -c:a aac -b:a 192k -movflags +faststart output.mp4

# Only the audio track is wrong (video is already H.264 8-bit): don't re-encode the picture
ffmpeg -i input.mp4 -c:v copy -c:a aac -b:a 192k -movflags +faststart output.mp4

# Variable-framerate screen recording that stutters / desyncs: force a constant framerate
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -r 60 -vsync cfr -c:a aac -b:a 192k -movflags +faststart output.mp4

# Use your GPU on macOS (Apple Silicon / Intel) — 5-10x faster, slightly larger file
ffmpeg -i input.mp4 -c:v h264_videotoolbox -b:v 8M -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart output.mp4

# Use your GPU on Windows/Linux with an NVIDIA card
ffmpeg -i input.mp4 -c:v h264_nvenc -preset p5 -cq 23 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart output.mp4

# Batch: every .mov in the current folder (macOS/Linux)
for f in *.mov; do ffmpeg -i "$f" -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a aac -movflags +faststart "${f%.mov}.mp4"; done

# Batch on Windows PowerShell
Get-ChildItem *.mov | ForEach-Object { ffmpeg -i $_.FullName -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a aac -movflags +faststart ($_.BaseName + ".mp4") }
```

**“moov atom not found”?** The recording was cut off before the index was written; the file is genuinely damaged and no player can open it. If it came from a phone/camera/OBS, the original app can sometimes recover it. Otherwise try [untrunc](https://github.com/anthwlock/untrunc) with a healthy reference file recorded on the same device, then re-encode the result with the command above.

**Don't** just rename `.mov` to `.mp4`, or use an online “converter” site that re-wraps the file. Renaming changes nothing inside, and many converter sites output HEVC or forget faststart, which leaves you exactly where you started, plus a watermark.

## Embedding videos on your site

Every `.mp4` uploaded here can play on your own website, in our player, with one line of HTML: the **Embed** box on its FileDitch page has the code, ready to copy. Your visitors see a play button and nothing heavy loads until they press it; then their browser passes a short automatic check (no captcha) and the video starts.

**No limits.** Embed as many videos as you like, on as many sites as you like: there is no cap on plays, viewers or bandwidth, and FileDitch handles any amount of traffic, from a small blog to a site with millions of visitors.

**Adult videos are allowed.** Porn and other adult videos can be embedded like any other video, as long as they are legal: everyone in them is 18 or older.

**At most one ad every 15 minutes.** A click in the player opens a popunder ad, at most once every 15 minutes per visitor. No banners over your video, no ads before it starts: that is what pays for unlimited embedding.

**Or no ad at all.** Videos of a premium account on the No ads or Hotlink plan play without the popunder.

### The embed code

The **Embed** box on the file's FileDitch page has this code, ready to copy. Or write it yourself: take the address of the file's FileDitch page (not a `theditch.st` short link) and put `embedditch.st` in place of its domain (`fileditchvids.st`, `itsfileditchfiles.st`, `fileditchfiles.st` or `fileditchfiles.me`):

```html
<iframe src="[https://embedditch.st/alpha27/a3f9c1b2d4e5f6071829/yourfile.mp4](https://embedditch.st/alpha27/a3f9c1b2d4e5f6071829/yourfile.mp4)" style="width:100%;aspect-ratio:16/9;border:0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen loading="lazy" title="FileDitch video"></iframe>
```

- `allow` and `allowfullscreen` make the fullscreen and picture-in-picture buttons work.
- `loading="lazy"` starts the player only when the visitor scrolls near it, so a page with many videos stays fast.
- `style` makes the player as wide as its column, at 16:9. For a vertical video, use `aspect-ratio:9/16` and add a `max-width`, for example `max-width:360px`.
- `title` is what screen readers announce: put the video's name in it.
- Do not add `sandbox`: the player cannot start in a sandboxed frame. And keep the default referrer policy (no `referrerpolicy="no-referrer"`): the player needs to know which site it is on.

`aspect-ratio` works in every browser from 2021 on. To support older ones too, put the player in a 16:9 box instead:

```html
<div style="position:relative;padding-top:56.25%"><iframe src="[https://embedditch.st/alpha27/a3f9c1b2d4e5f6071829/yourfile.mp4](https://embedditch.st/alpha27/a3f9c1b2d4e5f6071829/yourfile.mp4)" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen loading="lazy" title="FileDitch video"></iframe></div>
```

Opening an embed link on its own, in a browser tab, takes you to the file's FileDitch page.

### Before you upload: encode it properly

This is the part people skip, so we say it plainly. The player plays your file exactly as you uploaded it and cannot repair it: a video that stutters, seeks slowly or shows a black picture on an iPhone will do the same on your site, in front of your visitors. Fixing it later means a new upload, so a new link and a new embed code on every page that has the old one. Get the file right once, before you upload it:

1. **MP4 only.** The player takes `.mp4` files and nothing else: convert a MOV, MKV or WebM first (renaming the file does not count).
2. **H.264 video, High or Main profile, 8-bit 4:2:0 (`yuv420p`).** The one video format every browser and every phone plays. Not HEVC (H.265, x265), not AV1, not VP9, not 10-bit.
3. **AAC audio, stereo.** Plain AAC (AAC-LC) with two channels sounds the same everywhere; AC-3, DTS, Opus or FLAC inside an MP4 is silent in some browsers.
4. **Faststart.** The index (`moov`) at the front of the file, so playback starts at once instead of after a trip to the end of the file.
5. **A keyframe at least every 2 seconds.** A player can only start decoding at a keyframe, so every seek, and every resume, first loads everything from the keyframe before it. Encoders space them up to about 10 seconds apart by default.
6. **A capped bitrate.** About 6 Mbit/s at most for 1080p (8 at 50 or 60 fps). Your visitors watch on phones and busy Wi-Fi: a 30 Mbit/s export only buffers. No 4K: scale it down to 1080p.
7. **Constant frame rate.** Phone and screen recordings often have a variable frame rate, which makes browsers stutter and the sound drift.
8. **Even width and height.** H.264 needs both divisible by 2. Screen recordings are often odd (say 1365×767), and ffmpeg then stops with “width not divisible by 2”.
9. **No HDR.** HDR video (iPhones, newer Android phones) comes out pale or with wrong colours once it is converted for the web. Turn it off before you record: on an iPhone, Settings → Camera → Record Video → HDR Video.

### The embed-ready command

This one command covers the list, apart from HDR (fix that at the camera) and a variable frame rate (see below the command). It keeps your video's size if the shorter side is 1080 pixels or less (rounded to even numbers) and scales anything bigger down to 1080p, portrait videos included:

```bash
ffmpeg -i input.mp4 -vf "scale='if(gte(iw,ih),-2,min(1080,trunc(iw/2)*2))':'if(gte(iw,ih),min(1080,trunc(ih/2)*2),-2)'" -c:v libx264 -preset medium -crf 21 -maxrate 6M -bufsize 12M -pix_fmt yuv420p -profile:v high -force_key_frames "expr:gte(t,n_forced*2)" -c:a aac -b:a 160k -ac 2 -movflags +faststart output.mp4
```

At 50 or 60 fps, raise the cap with `-maxrate 8M -bufsize 16M`. For a recording with a variable frame rate, add `-fps_mode cfr -r 30` (or `-r 60`) just before `output.mp4`; ffmpeg older than 5.1 wants `-vsync cfr` instead of `-fps_mode cfr`.

Then check the result. This prints the time of every keyframe: they should be about 2 seconds apart or closer, not the 8 to 10 seconds of an encoder's default:

```bash
ffprobe -v error -select_streams v:0 -skip_frame nokey -show_entries frame=best_effort_timestamp_time -of default=nw=1:nk=1 output.mp4
```

The two checks of [step 1](#check) should show `h264`, `yuv420p` and `aac`, and `moov` before `mdat`.

One thing those checks miss is HDR, which the command above does not convert. This prints the video's colour transfer: `smpte2084` or `arib-std-b67` means the file is HDR, so record it again with HDR turned off; anything else (`bt709`, `unknown`) is fine:

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=color_transfer -of default=nw=1:nk=1 output.mp4
```

**The quick test:** if the video starts at once and seeks smoothly on its own FileDitch page, on a computer and on a phone, it will play embedded too. If it does not play there, embedding will not fix it.

### Already H.264 and AAC? Remux it instead

If step 1's checks show `h264` (High or Main), `yuv420p` and `aac`, and the keyframe check above, run on your own file, finds a keyframe at least every 2 seconds, the file needs no new encode: a remux copies the picture and the sound as they are into a new MP4 with the index at the front, in seconds and with no quality loss:

```bash
ffmpeg -i input.mp4 -c copy -movflags +faststart output.mp4
```

A remux only moves the index. Keyframes too far apart, a variable frame rate, a bitrate over the cap or a picture bigger than 1080p stay exactly as they were: for those, use the embed-ready command.

### With HandBrake

Follow the [HandBrake steps](#gui) below with the **Fast 1080p30** preset (not a 2160p one) and one audio track (AAC, stereo). Then, on the **Video** tab, set the quality to **RF 21** and the profile to **High** (or **Main**), and paste this line into its box for extra encoder options (**Advanced Options**, **Additional Options** or **Extra Options**, depending on the version): a keyframe every 2 seconds and the 6 Mbit/s cap.

```text
keyint=60:vbv-maxrate=6000:vbv-bufsize=12000
```

`keyint` counts frames, so it is twice the frame rate: 60 at 30 fps, 50 at 25 fps. At 50 or 60 fps make it 100 or 120, with `vbv-maxrate=8000` and `vbv-bufsize=16000` for the higher cap.

<a id="gui"></a>
## HandBrake

[HandBrake](https://handbrake.fr) is a free graphical front-end for the same encoder, on macOS, Windows and Linux.

1. Open the file (drag it onto the window).
2. In **Presets** pick **General → Fast 1080p30** (or **HQ 1080p30 Surround** for better quality; pick a 2160p preset for 4K).
3. **Summary** tab: Format **MP4**, tick **Web Optimized**. This is the faststart flag.
4. **Video** tab: Encoder **H.264 (x264)**, Framerate **Same as source**, **Constant Framerate**. Do _not_ pick H.265 or 10-bit variants.
5. **Audio** tab: Codec **AAC**. Delete any extra AC-3/DTS passthrough tracks.
6. Set the output filename and hit **Start**.

Shotcut, DaVinci Resolve, Premiere and Final Cut can all export the same thing: choose **H.264**, **MP4**, **8-bit / 4:2:0** (often labelled “Main” or “High” profile, never “High 10” or “4:2:2”), **AAC** audio, and tick anything called “Web optimized”, “Fast start” or “Progressive download”.

<a id="sources"></a>
## Fixing The Source

### iPhone / iPad

Settings → Camera → Formats → **Most Compatible**. That switches recording from HEVC to H.264. Also, when sharing from Photos, choose the option to keep the original rather than “Automatic”, or AirDrop/Files can transcode back to HEVC. Screen recordings are HEVC too and need re-encoding regardless.

### Android

Camera app → settings → look for **Advanced recording / Video codec / High efficiency video** and turn it **off** (choose H.264 / AVC). Samsung calls it “HEVC videos” under Advanced video options; Pixel calls it “Efficient” vs “Compatible” storage.

### OBS Studio

Settings → Output → Recording: Format **Hybrid MP4** (OBS 30+) or **MKV** then File → **Remux Recordings** afterwards. Never plain MP4 — a crash mid-recording leaves it unplayable. Video encoder **x264** or **NVENC H.264**, not HEVC/AV1. Audio track: AAC.

### Windows Game Bar / Xbox app, ShadowPlay, Medal, etc.

These usually produce fine H.264, but at variable framerate. If the result stutters in the browser, use the “constant framerate” command above. NVIDIA App / ShadowPlay: turn **HEVC** off in the recording settings.

### GoPro / DJI / action cams

Set the codec to **H.264** instead of HEVC in the camera menu. 4K60 and above may force HEVC; re-encode those with the downscale command.

### macOS QuickTime screen recording

Produces `.mov` with H.264 inside. The remux command in step 2a converts it losslessly in seconds. Newer macOS versions may record HEVC on Apple Silicon; if remux fails, re-encode.

<a id="matrix"></a>
## Cheat Sheet

| what | chrome / edge | firefox | safari / iOS | verdict |
| --- | --- | --- | --- | --- |
| MP4 · H.264 8-bit 4:2:0 · AAC | yes | yes | yes | use this |
| WebM · VP9 · Opus | yes | yes | recent only | ok-ish, MP4 is safer |
| MP4 · H.264 10-bit / 4:2:2 | no | no | partial | re-encode |
| MP4 · HEVC / H.265 | only with HW decoder | only with HW decoder | yes | re-encode |
| MP4 · AV1 | yes | yes | M3+ only | re-encode to be safe |
| MP4 · AC-3 / E-AC-3 / DTS audio | silent | silent | partial | convert audio to AAC |
| MOV · anything | sometimes | sometimes | usually | remux to MP4 |
| MKV · anything | sometimes | no | no | remux to MP4 |
| AVI / WMV / FLV / TS / ProRes | no | no | no | re-encode |
| Index at end (no faststart) | after full download | after full download | often fails | remux with +faststart |
