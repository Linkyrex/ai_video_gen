# ai_video_gen

Turns a `.txt` file into a narrated video. Each paragraph is read by AWS Polly and shown as white text on black (1920x1080), then the segments are joined into `final_video.mp4`.

This was an early experiment with several versions of the same pipeline. For a newer, packaged tool along the same lines see [json2video](https://github.com/Linkyrex/json2video).

## Files

| File | Notes |
|---|---|
| `finalcut-V8.py` | Latest version |
| `finalcut-V7.py` | Previous Python version |
| `finalcut_V6.sh` | Shell version with functions and logging |
| `finalcut_V5.sh` | First shell version |
| `win.txt` | Sample input |

## Requirements

- `awk`
- `ffmpeg` and `ffprobe`, with the `drawtext` filter (needs a build with libfreetype)
- AWS CLI, configured with access to Polly (calls can cost money)
- Python 3 for V7 and V8 (standard library only)

## Use

Run from a folder that holds your `.txt` files, ideally an empty working folder, then pick a file by number:

```bash
python3 /path/to/finalcut-V8.py
```

The scripts create and delete files in the current folder (`_0002.txt`, `.mp3`, temporary `.mp4`). File names are passed to shell commands in places, so avoid spaces and do not run it on files you do not trust.

## Status

Not actively developed. There is no licence file in this repository, so no rights are granted, although an earlier README mentioned MIT.
