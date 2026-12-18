# 명령행

`--output` 이나 `--info` 가 없으면 편집기가 열립니다. 있으면 창 없이 터미널에서 작업하고, 출력 확장자가 출력 형식을 정합니다.

```bash
./mapbarber.sh room.bt --info
./mapbarber.sh room.bt --remove-islands 20 -o room_clean.bt
./mapbarber.sh room.bt --z-band 0.1 1.8 -o floor.yaml          # 옥트리 -> ROS 맵
./mapbarber.sh floor.yaml --clear-speckles 4 -o floor_clean.yaml
./mapbarber.sh floor.yaml --wall-height 2.0 -o walls.bt        # ROS 맵 -> 옥트리
./mapbarber.sh scan.pcd --remove-outliers 16 2.0 -o scan_clean.pcd
./mapbarber.sh scan.pcd -r 0.05 -o scan.bt                     # 클라우드 -> 옥트리
./mapbarber.sh path/to/drive --info                            # 프레임 폴더: 프레임, pose, 라벨
./mapbarber.sh /data/nuscenes::v1.0-mini/scene-0061 --info     # 데이터셋의 시퀀스 하나 (폴더::시퀀스)
```

출력 형식이 담지 못하는 정보가 있으면 stderr 에 출력합니다.

| 옵션 | 뜻 |
|---|---|
| `--info` | 요약을 출력하고 끝냄 |
| `-o`, `--output FILE` | 정리·변환한 맵을 쓰고 끝냄. 확장자가 형식을 정함 |
| `--remove-islands N` | 복셀 맵: N 복셀 이하의 덩어리 제거 |
| `--clear-speckles N` | 2D 격자: N 칸 이하의 점유 얼룩을 비움 |
| `--remove-outliers K RATIO` | 포인트 클라우드: 이웃 K 개로 통계적 이상점 제거 |
| `-r`, `--resolution M` | 포인트를 복셀로 바꿀 때 복셀 크기 [m] |
| `--z-band LOW HIGH` | 2D 격자를 만들 때 투영할 높이 범위 [m] |
| `--empty-free` | 3D 에서 2D 격자를 만들 때 장애물 없는 칸을 unknown 대신 free 로 |
| `--wall-height M` | 2D 격자를 3D 로 바꿀 때 벽 높이 [m] |
| `--version` | 버전 출력 |

`build/app/mapbarber-cli` 는 Qt 와 화면 없이 같은 옵션을 받습니다 — 서버, 컨테이너, 스크립트용입니다.

## 창 옵션
```bash
./mapbarber.sh drive/ --frames 0-49 --colour class --view top
./mapbarber.sh scan.pcd --screenshot scan.png --size 1600x900   # 창을 띄우지 않고 창 그림만 저장
```

| 옵션 | 뜻 |
|---|---|
| `--frames FIRST-LAST` | 보여 줄 프레임, 예: `0-49` |
| `--colour MODE` | `height`, `intensity`, `class`, `instance`, `rgb` |
| `--view NAME` | `iso`, `top`, `front`, `side` |
| `--zoom FACTOR` | 화면에 맞춘 뒤 확대 배율 |
| `--size WxH` | 창 크기 |
| `--language CODE` | `en`, `ko`, `ja`, `zh`, `de`, `es` |
| `--screenshot FILE.png` | 창을 보이지 않고 창 그림을 저장한 뒤 끝냄 |
| `--spin N` | 시점을 N 번 돌리며 그리는 시간을 보고 |

`--mcp…` 옵션은 언어 모델이 창에서 일하게 합니다: [MCP 오토 라벨링](Auto-Labeling-with-MCP-ko) 참고.
