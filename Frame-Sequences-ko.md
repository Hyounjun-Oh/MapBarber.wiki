# 프레임 시퀀스

pose 가 있는 LiDAR 스캔 폴더는 하나의 시퀀스로 열립니다(`Ctrl+Shift+O`, 또는 시작 화면의 *프레임 폴더·데이터셋 열기…*). 라벨과 박스를 가진 벤치마크 데이터셋(KITTI object / tracking / raw, nuScenes, Argoverse 2)은 [벤치마크 데이터셋](Benchmark-Datasets-ko)을 보세요.

## 지원하는 폴더
| 구성 | 인식 기준 |
|---|---|
| KITTI odometry | `velodyne/*.bin` + `poses.txt` (+ `calib.txt` `Tr`) |
| KITTI raw | `velodyne_points/data` + `oxts/data` (+ 한 단계 위 폴더의 `calib_imu_to_velo.txt`) |
| 임의 폴더 | `.pcd`, `.ply`, `.las`, `.bin` 스캔 + pose 파일: 3×4·4×4 행렬, TUM, 머리줄 있는 CSV. 파일 이름에 시각이 있으면 시각으로 맞춤 |

*pose 파일 불러오기…*로 다른 pose 파일을 고르고, *pose 없이 보기*로 pose 를 뺍니다.

## 타임라인
![타임라인으로 프레임을 합치고, 구간을 넘기고, 스캔 하나씩 보는 장면](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/frames.gif)

| 동작 | 방법 |
|---|---|
| 화면에 둘 프레임 고르기 | 두 손잡이를 끌기, 가운데 띠를 끌면 구간 전체 이동 |
| 손잡이가 겹쳤을 때 | 끄는 방향으로 고름 (오른쪽: 끝 프레임, 왼쪽: 시작 프레임) |
| 이전 / 다음 프레임 | `,` / `.` 또는 화살표 버튼 |
| 구간 폭만큼 넘기기 | 띠를 클릭한 뒤 `←` / `→` (`Shift`: 한 프레임씩) |
| 시점 고정 | *월드*, *LiDAR*, 박스 목록에서 고른 *박스* |

화면의 프레임은 pose 로 합쳐 보여 주고, 라벨은 프레임마다 따로 저장됩니다. 구간이 크면 아주 많은 점을 불러오기 전에 물어봅니다.

## 프레임 사이 라벨 전달
- *라벨 적용 프레임*: 화면의 프레임 중 한 프레임에만 라벨을 붙입니다.
- *다른 프레임에 라벨 제안*: 정지한 클래스의 라벨을 다른 모든 프레임에 제안으로 전달합니다(*대응 거리* 이내).
- *프레임마다 다른 라벨 선택*: 다른 프레임의 가까운 점과 라벨이 다른 점을 찾습니다.
- 움직이는 물체는 [자동 3D 박스 라벨링](Auto-3D-Box-Labeling-ko)으로 라벨링합니다.

## 파일
라벨은 프레임마다 `labels/<frame>.label`(SemanticKITTI 구성), 박스는 `boxes/<frame>.json`, 클래스는 `labels.yaml` 에 저장됩니다.
