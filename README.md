# pair finder — detector for 2 identical icons

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

English · [한국어](README.ko.md)

Captures a matching game screen in real time and marks the 2 identical icons with red rings.

## How it works

`watch()` receives frames and runs `find_pair()` only on frames where the screen has changed (the board is a still image until you click).

```mermaid
flowchart LR
    SRC["Frame input<br/>mss screen capture (ROI) or --video"] --> RS["Resize to 558 px width"]
    RS --> CHG{"64×64 gray absdiff mean &gt; 2<br/>Has the screen changed?"}
    CHG -->|Yes| HC["cv2.HoughCircles<br/>icon circle detection"]
    CHG -->|No| KEEP["Keep previous result"]
    HC --> CR["Large/small crop per circle<br/>(nothing shown if fewer than 20)"]
    CR --> TM["All pair combinations<br/>cv2.matchTemplate TM_CCOEFF_NORMED"]
    TM --> BEST{"Best similarity ≥ threshold<br/>(default 0.8)"}
    BEST -->|Yes| RING["Overlay 2 red rings<br/>cv2.imshow"]
    BEST -->|No| NONE["Nothing shown"]
    KEEP --> RING
```

## Folder structure

```
pair-finder/
├── find_pair.py        Entry point: capture · HoughCircles + matchTemplate detection · overlay · --selftest
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Running

1. Install Python
2. `pip install -r requirements.txt`
3. `python find_pair.py` → when the full screen appears, drag over the game board area with the mouse and press ENTER.
   The selected area is printed as `선택한 영역: --roi x,y,w,h`.
4. When 2 red rings appear in the detector window, click the same positions in the game window. Press `q` to quit.

## Options

| Option | Description |
|---|---|
| `--roi x,y,w,h` | Specifies the game area directly, skipping the drag selection. Use the value printed in step 3 as is. |
| `--threshold 0.8` | Minimum similarity to treat two icons as identical (default 0.8). Lowering it catches more but increases false detections. |
| `--video FILE` | Uses a recorded video as input instead of the screen |
| `--selftest` | Regression check against `video.mp4` |

```
python find_pair.py --roi 100,200,558,700 --threshold 0.75
```

## Testing

```
python find_pair.py --selftest          # regression check against video.mp4
python find_pair.py --video video.mp4   # check behavior with a recorded video
```

`video.mp4` is not included in the repository. The expected coordinates (`SELFTEST_EXPECTED`) are based on the original recording
(558 px wide), so without the video `--selftest` prints `영상을 열 수 없음: video.mp4` and exits.
