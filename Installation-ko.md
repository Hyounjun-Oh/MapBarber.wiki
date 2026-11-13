# 설치

## 필요 조건
- Python 3.10 이상
- 데스크톱 환경: X11, 또는 XWayland 를 통한 Wayland (실행 스크립트가 자동 선택)
- NumPy, SciPy, VTK, PySide6 용 약 500 MB

## 소스로 실행 (권장)
```bash
git clone https://github.com/Hyounjun-Oh/MapBarber.git
cd MapBarber
./mapbarber.sh                                   # 빈 창 — 맵 파일을 끌어다 놓으세요
./mapbarber.sh demo/office_octomap.bt            # 또는 파일을 바로 열기 (파일마다 탭 하나)
```
처음 실행할 때 `.venv/` 에 전용 가상환경을 만들고 의존 라이브러리를 설치합니다. 그다음부터는 바로 실행됩니다.

## pip 로 설치
```bash
pip install .                 # `mapbarber` 명령 설치
pip install ".[las]"          # LAS / LAZ 지원까지 (laspy + lazrs)
```

## 선택 사항
| 기능 | 필요한 것 |
|---|---|
| LAS / LAZ 파일 | `pip install "laspy[lazrs]"` (없으면 이 두 형식만 안내와 함께 거부) |
| 다른 Qt 바인딩 | `MAPBARBER_QT=PySide2` 또는 `MAPBARBER_QT=PyQt5` (PyQt5 는 GPL-3.0) |

## 업데이트
`git pull` 후 MapBarber 를 다시 실행하세요. 실행 중인 창은 시작할 때의 코드를 그대로 쓰므로, 새 버전을 쓰려면 창을 닫고 다시 여세요.
