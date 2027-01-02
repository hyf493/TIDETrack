# TIDETrack

**We will publicly release the HORGBS50 test set once our paper is accepted for publication.** We will post the download link here.

## HORGBS50

HORGBS50 is a test set for RGB–sonar single-object tracking in underwater environments. Each sequence follows one target across 400 paired RGB and sonar frames.

| Dataset property | Value |
| --- | --- |
| Sequences | 50 |
| Target types | 10 |
| Frame pairs | 20,000 |

## Files and annotations

The release will include all 50 sequences, with RGB images in `light/img/` and sonar images in `sonar/img/`. Images with the same frame number form a pair, from `1.jpg` through `400.jpg`.

Each sequence will include two ground-truth files, `light/groundtruth.txt` and `sonar/groundtruth.txt`. Line *n* gives the target box for frame *n* in the corresponding image’s pixel coordinates. Each row contains four comma-separated values `x,y,w,h`, where `(x,y)` is the top-left corner and `w` and `h` are the width and height. A row of `0,0,0,0` indicates that the frame has no valid bounding box for that modality.
