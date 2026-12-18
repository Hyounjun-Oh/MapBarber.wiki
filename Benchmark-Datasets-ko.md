# 벤치마크 데이터셋

*프레임 폴더·데이터셋 열기…*(`Ctrl+Shift+O`)로 열거나 폴더를 창에 끌어다 놓으면 벤치마크 데이터셋이 열립니다. 포인트 라벨과 3D 박스가 편집기에 나타나고, 고친 뒤 [벤치마크 내보내기](Benchmark-Export-ko)로 원하는 형식으로 씁니다.

| 데이터셋 | 열 폴더 | 읽는 것 |
|---|---|---|
| KITTI 3D object | `training/` 또는 `testing/` (`velodyne/`, `calib/`, `label_2/`) | 박스와 `DontCare` 줄, 프레임마다의 캘리브레이션 |
| KITTI tracking | `training/` (`velodyne/NNNN/`, `label_02/`, `calib/`, `oxts/`) 또는 `velodyne/NNNN/` 하나 | track id 가 있는 박스, `oxts` 의 pose, 캘리브레이션 |
| KITTI raw | `tracklet_labels.xml` 이 있는 주행 폴더 `…_sync/` | tracklet 박스, `oxts` 의 pose, 한 단계 위 폴더의 캘리브레이션 |
| SemanticKITTI, KITTI odometry | `sequences/NN/` | 포인트 라벨(클래스와 물체), pose |
| nuScenes (v1.0-mini, trainval) | `v1.0-*/` 와 `samples/` 가 있는 dataroot | 한 장면의 `LIDAR_TOP` 키프레임, 박스, lidarseg, panoptic, ego pose |
| Argoverse 2 Sensor | 로그 폴더 하나, 또는 로그들이 든 split 폴더 | 스윕, cuboid, city pose (MapBarber 자체 feather 리더로 읽음) |

일반 스캔 폴더는 예전과 같이 열립니다 — [프레임 시퀀스](Frame-Sequences-ko) 참고.

## 시퀀스 고르기
시퀀스가 여러 개인 폴더(KITTI tracking 시퀀스, nuScenes 장면, Argoverse 2 로그)는 무엇을 열지 묻고, 탭 이름은 그 시퀀스 이름이 됩니다(*KITTI tracking 0003*, *nuScenes scene-0061*). 명령행에서는 `폴더::시퀀스` 로 씁니다:

```bash
./mapbarber.sh /data/kitti/tracking/training::0003
./mapbarber.sh /data/nuscenes::v1.0-mini/scene-0061 --info
```

## 수정 내용이 저장되는 곳
데이터셋의 원본 파일은 쓰지 않습니다. 고친 내용은 작업 폴더에 저장됩니다:

| 데이터셋 | 작업 폴더 |
|---|---|
| KITTI object | `training/labels/`, `training/boxes/`, `training/labels.yaml` |
| KITTI tracking | `training/mapbarber/NNNN/` |
| nuScenes | `<dataroot>/mapbarber/<version>/<scene>/` |
| Argoverse 2 | `<log>/mapbarber/` |

다시 열면 저장한 작업이 보이고, 저장한 박스가 없는 프레임은 데이터셋의 박스가 보입니다.

**SemanticKITTI 와 KITTI raw 는 예전처럼 제자리에서 작업합니다.** 포인트 라벨이 시퀀스 자신의 `labels/*.label` 파일이라 저장하면 그 파일을 다시 씁니다. 원래 라벨을 남기려면 먼저 시퀀스를 복사하세요.

## 클래스
데이터셋마다 자기 클래스 목록으로 열립니다: KITTI 의 8개 type, 번호가 lidarseg index 인 nuScenes 의 32개 카테고리, Argoverse 2 의 30개 카테고리. 작업 폴더에 `labels.yaml` 이 있으면 그것을 쓰고, 거기에 없는 데이터셋 이름은 뜻으로 맞추거나(KITTI *Pedestrian* → SemanticKITTI *person*, *Van* → *car*) 새 클래스로 더합니다.

## 그대로 돌아오는 것
데이터셋에서 읽은 박스는 직접 만든 박스로 취급되고(자동 라벨링이 여기서 시작하며 덮어쓰지 않음), 데이터셋이 가진 값을 기억합니다:
- 같은 형식으로 내보내면 고치지 않은 박스는 원래대로 다시 씁니다. KITTI 줄은 한 글자도 다르지 않게(truncation, occlusion, 2D 박스 포함) 쓰고, `DontCare` 줄도 그대로 둡니다. nuScenes 주석은 token, attribute, visibility, 레이더 점 수를 유지합니다.
- 고친 박스는 새 형상을 쓰고 나머지 필드는 유지합니다. KITTI 의 `alpha` 와 2D 박스는 캘리브레이션(`P2`)으로 다시 계산합니다.

## 박스 규약

| 출처 | 좌표계 | 기준점 | 크기 | 방향 |
|---|---|---|---|---|
| KITTI object / tracking | 정류 카메라 | 바닥 중심 | h w l | 카메라 y 축 기준 `rotation_y` |
| KITTI raw tracklets | LiDAR | 바닥 중심 | tracklet 마다 h w l | `rz` |
| nuScenes | 전역 | 중심 | w l h | 쿼터니언 |
| Argoverse 2 | ego (포인트와 같은 좌표계) | 중심 | l w h | 쿼터니언 |
| MapBarber | LiDAR / 센서 | 중심 | l w h | z 축 기준 yaw |

## 검증
- **KITTI:** 카메라 ↔ LiDAR 변환이 OpenPCDet 의 변환과 일치합니다(위치는 정확히, 기울어진 캘리브레이션에서 방향은 1.5° 이내). 고치지 않은 라벨 파일은 똑같이 다시 쓰이고, 고친 박스를 다시 읽으면 놓은 자리에 있습니다.
- **nuScenes:** MapBarber 가 읽는 폴더와 쓰는 폴더를 공식 nuscenes-devkit 으로 열었습니다. LiDAR 좌표계의 박스 위치는 10⁻¹³ m 이내로 같고, lidarseg 이름과 instance 도 맞습니다.
- **Argoverse 2:** 공식 스윕에서 cuboid 81개 안의 포인트 수가 데이터셋의 `num_interior_pts` 와 정확히 같습니다(9,399점).

이 검증은 직접 만든 폴더와 공식 예제 파일로 했고, 각 데이터셋 전체를 받아서 한 것은 아닙니다. 검증은 버전 1 로 했고, 버전 2 는 같은 파일을 쓰는지 테스트로 확인합니다.

## 제한
- nuScenes: `LIDAR_TOP` 키프레임만 읽습니다(스윕, 카메라, 레이더 제외). trainval 테이블이 커서 열 때 시간이 걸리고 메모리를 몇 GB 씁니다.
- KITTI object 프레임은 서로 다른 장면이고 pose 가 없습니다. 한 프레임씩 보세요.
- Argoverse 2 는 읽기만 됩니다: 그 형식으로 내보내지는 않습니다.
- 지원하지 않음: Waymo Open Dataset(TensorFlow / protobuf 필요), PandaSet(pickle 된 pandas 테이블).
