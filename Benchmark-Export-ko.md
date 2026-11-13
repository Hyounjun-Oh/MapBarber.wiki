# 벤치마크 내보내기

*표준 형식으로 내보내기…*(라벨링 패널, **라벨** 묶음)는 라벨과 박스를 벤치마크와 학습 코드가 기대하는 위치와 형식으로 씁니다. 대화 상자에서 형식을 원하는 만큼 고르고 폴더를 고르세요.

| 옵션 | 쓰는 파일 |
|---|---|
| 포인트와 라벨: SemanticKITTI 시퀀스 | `velodyne/*.bin`, `labels/*.label`, `poses.txt`, `calib.txt`, `semantic-kitti.yaml` |
| 3D 박스: KITTI object | 모든 프레임의 `label_2/*.txt` 와 `calib/*.txt`, `velodyne/*.bin`, `ImageSets/train.txt` |
| 3D 박스: OpenPCDet 사용자 정의 데이터셋 | `openpcdet/points/*.npy`, `openpcdet/labels/*.txt`, `openpcdet/ImageSets/train.txt` |
| 번호가 붙은 3D 박스: KITTI tracking | `tracking/label_02/0000.txt`, `tracking/calib/0000.txt` (프레임 시퀀스만) |
| 아직 확정하지 않은 제안('?')도 내보내기 | 기본은 꺼짐 — *제외되는 것* 참고 |

```
export/
├── velodyne/000000.bin …        float32 x y z intensity
├── labels/000000.label …        SemanticKITTI
├── poses.txt  calib.txt  semantic-kitti.yaml
├── label_2/000000.txt …         KITTI object
├── calib/000000.txt …
├── ImageSets/train.txt
├── openpcdet/
│   ├── points/000000.npy …
│   ├── labels/000000.txt …
│   └── ImageSets/train.txt
└── tracking/
    ├── label_02/0000.txt
    └── calib/0000.txt
```

파일 이름은 시퀀스의 프레임 이름입니다(단일 클라우드는 `000000`).

## SemanticKITTI
- `.label`: 포인트마다 `uint32` 하나 — 하위 16비트는 클래스 번호, 상위 16비트는 물체 번호.
- `semantic-kitti.yaml`: `labels`, `color_map`(BGR), `content`(클래스별 포인트 비율), `learning_map` / `learning_map_inv` / `learning_ignore`. 라벨 파일에는 원래 클래스 번호가 그대로 들어가고, `learning_map` 이 0..N 으로 줄여 줍니다. 미라벨 포인트와 *무시* 클래스는 0 이 됩니다.
- `poses.txt` 는 프레임 pose(3 × 4 행), `calib.txt` 는 `P0`–`P3`, `Tr` 줄입니다.

## KITTI object
박스마다 한 줄: `type truncated occluded alpha x1 y1 x2 y2 h w l x y z rotation_y`.

| 필드 | 값 |
|---|---|
| `type` | 클래스 이름 (공백은 `_`) |
| `h w l` | 박스 높이, 너비, 길이 [m] |
| `x y z` | 정류(rectified) 카메라 좌표계에서 박스 바닥 중심 |
| `rotation_y` | 카메라 y 축 기준 회전 |
| `truncated occluded alpha x1 y1 x2 y2` | `0 0 -10` 과 빈 이미지 박스 — 카메라 영상이 있어야 정할 수 있는 값 |

박스가 없는 프레임도 (빈) `label_2` 파일을 만들어, `ImageSets/train.txt` 의 모든 프레임에 라벨 파일이 있습니다.

**캘리브레이션.** 카메라 좌표계는 `R0_rect · Tr_velo_to_cam` 입니다. KITTI raw 주행은 한 단계 위 폴더의 `calib_velo_to_cam.txt`, `calib_cam_to_cam.txt`, `calib_imu_to_velo.txt` 에서, KITTI odometry 는 `calib.txt` 에서 읽습니다. 각 `calib/*.txt` 에는 `P0`–`P3`, `R0_rect`, `Tr_velo_to_cam`(알면 `Tr_imu_to_velo` 도)이 들어갑니다. 캘리브레이션 파일이 없으면 일반적인 축 규약(카메라 x = −LiDAR y, y = −z, z = x)과 단위 투영 행렬을 씁니다.

## OpenPCDet 사용자 정의 데이터셋
- `points/<frame>.npy`: `float32` N × 4, x y z intensity (스캔에 intensity 가 없으면 0).
- `labels/<frame>.txt`: LiDAR 좌표계의 `x y z dx dy dz heading class` — 박스 중심, 크기, yaw.
- `ImageSets/train.txt` 에 모든 프레임이 들어갑니다. train / val 분할은 직접 하세요. 데이터셋 설정의 `CLASS_NAMES` 는 같은 클래스 이름을 써야 합니다.

## KITTI tracking
시퀀스마다 파일 하나: `frame track_id type truncated occluded alpha x1 y1 x2 y2 h w l x y z rotation_y`. `frame` 은 시퀀스 순서로 0 부터 세고, `track_id` 는 물체 번호라서 한 물체는 라벨된 모든 프레임에서 같은 id 를 가집니다(물체 번호가 없는 박스는 −1).

## 제외되는 것
확정하지 않은 제안은 GT 가 아니므로 기본으로는:
- 옅은 색의 제안 포인트는 미라벨(클래스 0, 물체 0)로 씁니다.
- `?` 가 붙은 박스(자동 라벨링 점수가 확정 점수 미만)는 쓰지 않습니다.

직접 만들거나 고친 박스와 확정 점수 이상인 박스는 항상 씁니다. 몇 개를 뺐는지 상태 표시줄에 나옵니다. 먼저 확정하거나(검수의 *제안 모두 확정*, 또는 박스 수정) 마지막 옵션을 켜면 함께 내보냅니다.

## KITTI 평가용 클래스 이름
`type` 은 클래스 이름 그대로입니다. KITTI devkit 과 OpenPCDet 의 KITTI 데이터셋은 `Car`, `Pedestrian`, `Cyclist` 를 기대하므로, 그대로 쓰려면 클래스 목록에서 이름을 그렇게 정하세요.

## 검증
KITTI raw 2011_09_26_0005 주행(0번 프레임은 직접 라벨링, 나머지는 자동 라벨링)에서:
- SemanticKITTI: 154 프레임 모두 기록, 다시 읽은 클래스별 포인트 수가 앱의 수와 같음.
- KITTI object: `calib` 으로 다시 읽은 박스가 자기 물체의 포인트를 포함(중앙값 100 %, 최저 94 %).
- OpenPCDet 과 KITTI 박스가 2 cm 이내로 일치, tracking id 는 물체 번호와 같음.
- 기본 설정에서 제안 포인트 774개와 `?` 박스 5개가 제외됨.

## 지원하지 않는 형식
nuScenes, Waymo, Argoverse 는 자체 데이터베이스(scene / sample token, protobuf 레코드)가 필요해 쓰지 않습니다. SemanticKITTI·OpenPCDet 형식에서 각 프로젝트의 변환 도구로 바꿀 수 있습니다.
