# Video ROI Cropping with OpenCV and FFmpeg

This repository contains a Jupyter notebook for interactively cropping videos
by selecting a region of interest (ROI) and applying the crop with FFmpeg.

The workflow is useful for behavioral videos, experiment recordings, or any
video dataset where only a fixed spatial region needs to be kept for later
analysis.

## Main File

- `cut_video.ipynb`: notebook for selecting a crop region and exporting a
  cropped video.

## Features

- Select an ROI from the first frame of a video.
- Compute a maximum-intensity projection across frames and select an ROI from
  the projection image.
- Manually specify crop coordinates when the ROI is already known.
- Use FFmpeg for fast video cropping while preserving audio streams when
  available.

## Requirements

Install the Python dependencies:

```bash
pip install opencv-python numpy tqdm
```

FFmpeg must also be installed and available from the command line:

```bash
ffmpeg -version
```

If this command does not work, install FFmpeg first and add it to your system
`PATH`.

## Usage

Open the notebook:

```bash
jupyter notebook cut_video.ipynb
```

Then choose one of the workflows:

1. Select ROI from the first video frame.
2. Select ROI from a maximum projection image.
3. Enter crop coordinates manually.

The crop region is defined by:

```text
x, y, w, h
```

where `x` and `y` are the upper-left corner of the crop box, and `w` and `h`
are the crop width and height.

The notebook then calls FFmpeg with a crop filter:

```bash
ffmpeg -i input_video.mp4 -filter:v crop=w:h:x:y -c:a copy output_cropped.mp4
```

## Notes

- Update `video_path` and `output_path` before running each cell.
- The OpenCV ROI selector opens an interactive window; run the notebook in an
  environment where GUI windows are supported.
- If the video has no audio stream, FFmpeg may print a warning when `-c:a copy`
  is used. The cropped video will still be generated if the video stream is
  valid.

## GitHub Description

Interactive Jupyter notebook for cropping videos with OpenCV ROI selection and
FFmpeg export.

