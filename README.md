# FocusCam for 3ds Max

Click a camera thumbnail to switch the active viewport and restore the render size saved with that camera. A wide shot, a square detail and a portrait close-up can all live in the same scene.

[Watch the camera walkthrough](https://www.youtube.com/watch?v=uFzU5ZPdgKk&t=67s) · [Get FocusCam_02.mzp](https://github.com/rmatveichuk/FocusCam/blob/main/FocusCam_02.mzp) · [Camera switching code](focus_manager.py)

[![FocusCam docked next to a 3ds Max viewport. Camera 001 shows the full furniture set at a render size of 1920 × 1080.](focuscam-preview.png)](camera-01.png)

## From a wide shot to a detail

Click the Camera 002 thumbnail. The viewport switches to the armchair and the output changes from **1920 × 1080** to **1200 × 1600**. Turn on the rule-of-thirds guide to check the portrait framing.

![Camera 002 with a portrait frame and the rule-of-thirds guide enabled.](camera-02-grid.png)

## Prepare a batch

Open **More Tools** and choose **Batch All** to send the camera settings to 3ds Max Batch Render. Use **+ Selected** for a single camera.

In a 3ds Max 2027 test, the first run added **seven Corona cameras in five frame sizes** to an empty queue. Running Batch All again left the same seven entries with the same sizes. The test covered queue setup and stopped before rendering.

![The Batch Render table shows one job per camera with its own output resolution.](batch-render.png)

## How it works

- [Camera settings](camera_utils.py) store the width and height on each camera node in the scene. Drag thumbnails to rearrange the list.
- [Viewport guides](overlay_utils.py) draw thirds, diagonals, the golden ratio or a Fibonacci spiral over the camera frame.
- [Batch Render](batch_utils.py) looks up the camera before adding a job. If the camera is already in the queue, FocusCam updates its settings, including the output path.

## Installation

1. Download [FocusCam_02.mzp](https://github.com/rmatveichuk/FocusCam/blob/main/FocusCam_02.mzp) using **Download raw file** on GitHub.
2. Drag the MZP file into a 3ds Max viewport and follow the installer prompts.
3. Open **Customize → Customize User Interface → Toolbars**. Choose **RM scripts** and drag **FocusCam** onto a toolbar.

## About the project

I work in architectural visualization. I designed the camera workflow, specified how switching views and updating a batch should behave, and checked the results in 3ds Max. I used AI assistants to write and revise the code.

**Roman Matveichuk** · Python · PySide6 · pymxs · MAXScript · [Support channel](https://t.me/refer_manage)
