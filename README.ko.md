# pair finder — 같은 아이콘 2개 검출기

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

[English](README.md) · 한국어

매칭 게임 화면을 실시간 캡처해서, 서로 같은 아이콘 2개를 빨간 링으로 표시합니다.

## How it works

`watch()` 가 프레임을 받아 화면이 바뀐 프레임에서만 `find_pair()` 를 실행합니다 (보드는 클릭 전까지 정지 화면).

```mermaid
flowchart LR
    SRC["프레임 입력<br/>mss 화면 캡처(ROI) 또는 --video"] --> RS["폭 558 px 로 리사이즈"]
    RS --> CHG{"64×64 그레이 absdiff 평균 &gt; 2<br/>화면이 바뀌었나?"}
    CHG -->|예| HC["cv2.HoughCircles<br/>아이콘 원 검출"]
    CHG -->|아니오| KEEP["이전 결과 유지"]
    HC --> CR["원마다 큰/작은 크롭<br/>(20개 미만이면 표시 안 함)"]
    CR --> TM["모든 쌍 조합<br/>cv2.matchTemplate TM_CCOEFF_NORMED"]
    TM --> BEST{"최고 유사도 ≥ threshold<br/>(기본 0.8)"}
    BEST -->|예| RING["빨간 링 2개 오버레이<br/>cv2.imshow"]
    BEST -->|아니오| NONE["표시 없음"]
    KEEP --> RING
```

## Folder structure

```
pair-finder/
├── find_pair.py        진입점: 캡처 · HoughCircles + matchTemplate 검출 · 오버레이 · --selftest
├── requirements.txt
├── LICENSE
└── .gitignore
```

## 실행

1. Python 설치
2. `pip install -r requirements.txt`
3. `python find_pair.py` → 전체 화면이 뜨면 게임 보드 영역을 마우스로 드래그하고 ENTER.
   선택한 영역이 `선택한 영역: --roi x,y,w,h` 로 출력됩니다.
4. 검출기 창에 빨간 링 2개가 뜨면 게임 창에서 같은 위치를 클릭. `q`로 종료.

## 옵션

| 옵션 | 설명 |
|---|---|
| `--roi x,y,w,h` | 게임 영역을 직접 지정해 드래그 선택을 생략. 3단계에서 출력된 값을 그대로 쓰면 됩니다. |
| `--threshold 0.8` | 같은 아이콘으로 볼 최소 유사도 (기본 0.8). 낮추면 더 잘 잡지만 오검출이 늘어납니다. |
| `--video 파일` | 화면 대신 녹화 영상을 입력으로 사용 |
| `--selftest` | `video.mp4` 기준 회귀 체크 |

```
python find_pair.py --roi 100,200,558,700 --threshold 0.75
```

## 테스트

```
python find_pair.py --selftest          # video.mp4 기준 회귀 체크
python find_pair.py --video video.mp4   # 녹화 영상으로 동작 확인
```

`video.mp4` 는 저장소에 포함되어 있지 않습니다. 정답 좌표(`SELFTEST_EXPECTED`)는 원본 녹화 영상
(폭 558 px) 기준이라, 영상이 없으면 `--selftest` 는 `영상을 열 수 없음: video.mp4` 를 출력하고 종료합니다.
