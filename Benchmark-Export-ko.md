# 벤치마크 내보내기

*표준 형식으로 내보내기…*(라벨링 패널, **라벨** 묶음)는 라벨과 박스를 벤치마크와 학습 코드가 기대하는 위치와 형식으로 씁니다. 대화 상자에서 형식을 원하는 만큼 고르고 폴더를 고르세요.

| 옵션 | 쓰는 파일 |
|---|---|
| 포인트와 라벨: SemanticKITTI 시퀀스 | `velodyne/*.bin`, `labels/*.label`, `poses.txt`, `calib.txt`, `semantic-kitti.yaml` |
| 3D 박스: KITTI object | 모든 프레임의 `label_2/*.txt` 와 `calib/*.txt`, `velodyne/*.bin`, `ImageSets/train.txt` |
| 3D 박스: OpenPCDet 사용자 정의 데이터셋 | `openpcdet/points/*.npy`, `openpcdet/labels/*.txt`, `openpcdet/ImageSets/train.txt` |
| 번호가 붙은 3D 박스: KITTI tracking | `tracking/label_02/0000.txt`, `tracking/calib/0000.txt` (프레임 시퀀스만) |
| 번호가 붙은 3D 박스: KITTI raw tracklets | `tracklet_labels.xml` (프레임 시퀀스만, CVAT 에서 읽힘) |
| 포인트·라벨·박스: nuScenes | `nuscenes/<version>/*.json`, `nuscenes/samples/LIDAR_TOP/`, `nuscenes/lidarseg/`, `nuscenes/panoptic/` |
| 아직 확정하지 않은 제안('?')도 내보내기 | 기본은 꺼짐 — *제외되는 것* 참고 |

벤치마크에서 연 데이터([벤치마크 데이터셋](Benchmark-Datasets-ko))는 그 벤치마크의 값 그대로 돌아갑니다. 고치지 않은 박스는 읽은 그대로 씁니다.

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
├── tracking/
│   ├── label_02/0000.txt
│   └── calib/0000.txt
├── tracklet_labels.xml
└── nuscenes/
    ├── v1.0-mapbarber/*.json        (nuScenes 데이터는 원래 버전 이름)
    ├── samples/LIDAR_TOP/*.pcd.bin
    ├── lidarseg/v1.0-mapbarber/*_lidarseg.bin
    └── panoptic/v1.0-mapbarber/*_panoptic.npz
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
| `type` | 클래스의 KITTI 이름(`car` → `Car`, `person` → `Pedestrian`, `bicyclist` → `Cyclist`). KITTI 에 없는 클래스는 자기 이름(공백은 `_`) |
| `truncated occluded` | KITTI 에서 읽은 박스는 원래 값, 그 밖에는 `0 0` |
| `alpha` | 관측 각도 `rotation_y − atan2(x, z)` |
| `x1 y1 x2 y2` | 박스 꼭짓점을 `P2` 로 투영한 범위(`image_2/` 가 있으면 영상 안으로 자름). 카메라 캘리브레이션이 없으면 0 |
| `h w l` | 박스 높이, 너비, 길이 [m] |
| `x y z` | 정류(rectified) 카메라 좌표계에서 박스 바닥 중심 |
| `rotation_y` | 카메라 y 축 기준 회전 |

박스가 없는 프레임도 (빈) `label_2` 파일을 만들어, `ImageSets/train.txt` 의 모든 프레임에 라벨 파일이 있습니다. KITTI 에서 읽은 `DontCare` 줄은 박스 다음에 그대로 씁니다.

**캘리브레이션.** 카메라 좌표계는 `R0_rect · Tr_velo_to_cam` 입니다. KITTI raw 주행은 한 단계 위 폴더의 `calib_velo_to_cam.txt`, `calib_cam_to_cam.txt`, `calib_imu_to_velo.txt` 에서, KITTI odometry 는 `calib.txt` 에서 읽습니다. 각 `calib/*.txt` 에는 `P0`–`P3`, `R0_rect`, `Tr_velo_to_cam`(알면 `Tr_imu_to_velo` 도)이 들어갑니다. 캘리브레이션 파일이 없으면 일반적인 축 규약(카메라 x = −LiDAR y, y = −z, z = x)과 단위 투영 행렬을 씁니다.

## OpenPCDet 사용자 정의 데이터셋
- `points/<frame>.npy`: `float32` N × 4, x y z intensity (스캔에 intensity 가 없으면 0).
- `labels/<frame>.txt`: LiDAR 좌표계의 `x y z dx dy dz heading class` — 박스 중심, 크기, yaw.
- `ImageSets/train.txt` 에 모든 프레임이 들어갑니다. train / val 분할은 직접 하세요. 데이터셋 설정의 `CLASS_NAMES` 는 같은 클래스 이름을 써야 합니다.

## KITTI tracking
시퀀스마다 파일 하나: `frame track_id type truncated occluded alpha x1 y1 x2 y2 h w l x y z rotation_y`. `frame` 은 시퀀스 순서로 0 부터 세고, `track_id` 는 물체 번호 − 1(KITTI 는 0 부터 셈)이라서 한 물체는 라벨된 모든 프레임에서 같은 id 를 가집니다(물체 번호가 없는 박스와 `DontCare` 는 −1).

## KITTI raw tracklets
KITTI raw devkit 과 CVAT 가 읽는 `tracklet_labels.xml`: 물체마다, 연속된 프레임 구간마다 tracklet 하나이고, 크기는 하나(첫 박스의 크기), pose 는 프레임마다(`tx ty tz` 는 LiDAR 좌표계의 바닥 중심, `rz` 는 방향)입니다. 고치지 않은 tracklet 박스는 occlusion, truncation 필드를 유지합니다.

## nuScenes
열린 시퀀스의 LiDAR 키프레임을 공식 nuscenes-devkit 이 읽는 nuScenes 데이터셋의 장면 하나로 씁니다:
- 테이블 `scene`, `sample`, `sample_data`, `ego_pose`, `calibrated_sensor`, `sensor`, `log`, `map`, `category`, `attribute`, `visibility`, `instance`, `sample_annotation` 과 `lidarseg`, `panoptic`;
- 포인트는 `float32` x y z intensity ring, 박스는 전역 좌표계(중심, 크기 w l h, 회전 쿼터니언), `num_lidar_pts` 는 다시 셉니다;
- lidarseg 는 포인트마다 카테고리 index(`uint8`), panoptic 은 index × 1000 + 물체 번호(`uint16`, 물체 번호가 1000 미만인 프레임).

클래스는 같은 종류의 공식 카테고리가 됩니다(`car` → `vehicle.car`, `road` → `flat.driveable_surface`, `person` → `human.pedestrian.adult`). devkit 은 공식 32개 카테고리만 알기 때문에, 맞는 것이 없는 클래스는 `static.other` 로 쓰고 상태 표시줄에 그 이름을 알립니다.

nuScenes 에서 온 데이터는 버전 이름, token, ego pose, 시각, attribute, visibility 를 유지하고 지도 이미지를 함께 복사합니다. 다른 데이터는 새 token, 자기 pose(`ego_pose`), ego 원점의 LiDAR, 10 Hz 시각을 받습니다. 학습 프레임워크는 공식 split 목록으로 nuScenes 장면을 고르므로, 새 이름의 장면은 split 을 직접 만들어야 합니다.

## 제외되는 것
확정하지 않은 제안은 GT 가 아니므로 기본으로는:
- 옅은 색의 제안 포인트는 미라벨(클래스 0, 물체 0)로 씁니다.
- `?` 가 붙은 박스(자동 라벨링 점수가 확정 점수 미만)는 쓰지 않습니다.

직접 만들거나 고친 박스와 확정 점수 이상인 박스는 항상 씁니다. 몇 개를 뺐는지 상태 표시줄에 나옵니다. 먼저 확정하거나(검수의 *제안 모두 확정*, 또는 박스 수정) 마지막 옵션을 켜면 함께 내보냅니다.

## 검증
KITTI raw 2011_09_26_0005 주행(0번 프레임은 직접 라벨링, 나머지는 자동 라벨링)에서:
- SemanticKITTI: 154 프레임 모두 기록, 다시 읽은 클래스별 포인트 수가 앱의 수와 같음.
- KITTI object: `calib` 으로 다시 읽은 박스가 자기 물체의 포인트를 포함(중앙값 100 %, 최저 94 %).
- OpenPCDet 과 KITTI 박스가 2 cm 이내로 일치, tracking id 는 물체 번호를 따름(물체 번호 − 1).
- 기본 설정에서 제안 포인트 774개와 `?` 박스 5개가 제외됨.

그 밖의 검증(devkit 로딩, 왕복, Argoverse 2 포인트 수)은 [벤치마크 데이터셋](Benchmark-Datasets-ko#검증)에 있습니다.

## 지원하지 않는 형식
Waymo(protobuf 레코드), Argoverse 2(읽기만), PandaSet 은 쓰지 않습니다. SemanticKITTI·OpenPCDet 형식에서 각 프로젝트의 변환 도구로 바꿀 수 있습니다.
