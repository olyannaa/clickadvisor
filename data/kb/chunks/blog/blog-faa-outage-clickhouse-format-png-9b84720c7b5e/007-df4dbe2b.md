---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"The
topic: the-day-the-sky-emptied-rendering-the-faa-outage-with-clickhouse-format-png-clickhouse
ch_version_introduced: '39.9091'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 9
---

query produces about 130 million pixel rows: 117 million for the ghost, 9 million for the aircraft, and the rest for the timeline and the text. It writes all 288 frames in 31 seconds on a single machine.

A few things to note:

- **Pixel values are clamped, and floats are scaled.** An integer channel is clamped to `[0, 255]`, and a `Float` channel is clamped to `[0, 1]` and then multiplied by 255\. The color math here produces floats in `[0, 255]`, so the outer `SELECT` converts them with `toUInt8(round(...))`. Otherwise, every lit pixel would come out pure white.
- **Frames are independent.** Each frame starts from a black canvas, which is why the ghost has to be repeated in every frame and is not drawn just once. In return, `t` can arrive in any order. The rows of one frame only need to be ordered among themselves, by layer.
- **Memory versus streaming.** By default, the format keeps every frame in memory until the end of the query: 288 × 1456 × 930 × 3 bytes, about 1\.2 GB here. With `output_format_image_streaming_animation = 1`, it writes each frame as soon as `t` advances and keeps only one frame in memory. This requires `ORDER BY t, layer`. Also, the frame count in the header is then only an upper bound: browsers play such a file, but some decoders complain.

`FORMAT PNG` writes truecolor frames, and the 288 frames come to 150 MB. The picture is mostly black, so a single 256\-color palette, built from a few sample frames, loses very little. Converting to that palette brings the APNG down to 25 MB. The GIF and the MP4 come from the same file with `ffmpeg`:

```
1PALETTE="split[a][b];[a]palettegen=max_colors=256:stats_mode=full[p];[b][p]paletteuse=dither=none"
2ffmpeg -i faa-outage-2026-11-13.png -vf "$PALETTE" -loop 0 faa-outage-2026-11-13.gif
3ffmpeg -i faa-outage-2026-11-13.png -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p \
4    -profile:v high -level 4.1 -movflags +faststart faa-outage-2026-11-13.mp4
```
Copy command
The MP4 uses H.264 High profile in `yuv420p`, so it plays in QuickTime, the Windows players, VLC, browsers and messengers. It is the largest of the three, because thousands of thin, one\-pixel streaks are hard for video compression.

## A picture straight from the server \#
