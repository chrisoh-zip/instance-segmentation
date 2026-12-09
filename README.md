# Vehicle Instance Segmentation

Segment and track cars, buses, and trucks in your own videos using Python, OpenCV, and a pretrained YOLO11m segmentation model.

The application draws translucent masks and outlines around vehicles, with labels showing tracking ID, vehicle type, and detection confidence. Colors are selected from tracking IDs so they can stay consistent across frames. It uses pretrained weights—no training or labeled dataset is required.

## Requirements

- Python 3.12 recommended. Tested on macOS with Python 3.12.
- Your own local video file, such as an MP4 or MOV.
- Internet access to install dependencies and download model weights on the first run.
- A desktop environment for the preview window, or `--headless` to export without a window.

**Sample footage and model weights are not included in this repository.** Always pass your video with `--source`. The model weights download automatically if they are missing.

## Installation

Clone or download this repository, then open a terminal in its folder.

Create a virtual environment:

```sh
python3 -m venv .venv
```

Activate it on macOS or Linux:

```sh
source .venv/bin/activate
```

On Windows PowerShell, use:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```sh
python -m pip install -r requirements.txt
```

On Windows, use `python` instead of `python3` when creating the environment if needed. Windows and Linux have not been verified for this project.

## Run with your own video

Replace the example path with a real video file on your computer. Keep quotes around paths containing spaces.

```sh
python segmentation.py --source "/path/to/your/video.mp4"
```

For example, if you place `traffic.mp4` in the repository folder:

```sh
python segmentation.py --source "traffic.mp4"
```

The entire frame is processed by default. Optionally use `--road-top 0.375` to exclude the top 37.5% of the frame from inference while keeping it visible in the output.

The first run prepares a processed video before opening smooth playback. This can take longer than the video's duration, especially on CPU. Matching repeat runs reuse the cached result.

- Focus the video window and press **Q** or **Escape** to exit, or close the window.
- Press **Ctrl+C** in the terminal to stop the application.
- Interactive preview is silent; exported videos include audio when the source has it.

## Export a processed video

```sh
python segmentation.py --source "traffic.mp4" --headless --clean --output "exports/vehicles.mp4"
```

This writes an MP4 with colored vehicle masks, outlines, and source audio when available. `--clean` hides the title overlay. Existing output files are never overwritten: choose a different filename for another export.

The default output width is 1080 pixels, with the original aspect ratio. Add `--width 0` to retain the source resolution:

```sh
python segmentation.py --source "traffic.mp4" --headless --clean --width 0 --output "exports/vehicles_full_resolution.mp4"
```

Higher resolution increases processing time. Video is encoded as H.264, audio as AAC, and playback uses the source frame rate reported by the decoder. The input file is not modified.

## Useful options

| Option | Purpose |
| --- | --- |
| `--source "video.mp4"` | Required: select your local video file. |
| `--road-top 0` | Process the whole frame (the default). |
| `--output "result.mp4"` | Save a processed video. |
| `--headless` | Process without opening a window. |
| `--clean` | Hide the title overlay. |
| `--width 0` | Keep the input resolution; default width is 1080. |
| `--max-frames 30` | Process only the first 30 frames for a quick check. |
| `--imgsz 640` | Reduce model input size for faster inference; may miss smaller vehicles. |
| `--device mps` | Use Apple Silicon acceleration if supported by your PyTorch installation. |
| `--device 0` | Use the first CUDA GPU if your installed PyTorch supports CUDA. |
| `--decoder ffmpeg` | Force FFmpeg decoding instead of trying OpenCV first. |
| `--model "weights.pt"` | Use another compatible pretrained YOLO segmentation model. |

CPU is the default device. View all options with `python segmentation.py --help`.

## Troubleshooting

**Video not found:** Check the path passed to `--source`. `--source` is required; there is no bundled or machine-specific default video.

**Cannot decode video:** OpenCV automatically falls back to the bundled FFmpeg decoder. You can also select it explicitly:

```sh
python segmentation.py --source "traffic.mov" --decoder ffmpeg
```

**“Operation not permitted” on macOS:** Your terminal may not have access to the source folder. Try copying your video into this repository folder and using its relative filename.

**Processing is slow:** The default model prioritizes detailed masks. Try `--imgsz 640`, use supported GPU acceleration, or export headlessly and play the finished file. Cache preparation is slower than playback.

**No desktop or display available:** Use `--headless --output "exports/vehicles.mp4"` to render a file instead of opening the preview window.

## Project files

```text
segmentation.py     # Complete application
requirements.txt    # Python dependencies
README.md           # Setup and usage
.gitignore          # Excludes environments, caches, weights and exports
```

Model weights are downloaded when needed. If you already have `yolo11m-seg.pt`, you can place it in `models/` or pass its path with `--model`. Prepared previews are stored in `.cache/`; removing that folder forces them to be regenerated. Export files go to the path you specify with `--output`.

## Limitations

Small, obscured, or unusual vehicles can be missed or segmented imperfectly. Tracking IDs can change, and the six-color palette repeats, so colors are not globally unique vehicle identifiers. Tracking IDs appear in labels and determine mask colors; detections without an assigned tracking ID show only their vehicle type and confidence. This is a visualization demo, not a reliable vehicle-counting or traffic-safety system. License plates are not automatically blurred.
