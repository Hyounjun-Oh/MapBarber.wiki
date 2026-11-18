# 파일 형식

| 맵 종류 | 파일 | 편집기 |
|---|---|---|
| 복셀 맵 | OctoMap `.bt`, `.ot` (`OcTree`, `OcTreeStamped`, `ColorOcTree`), `.npz` | 복셀 |
| 포인트 클라우드 | `.pcd` (ascii, binary, 정렬형), `.ply`, `.xyz` / `.txt` / `.csv`, `.npy`, `.npz`, `.las` / `.laz`, `.bin` | 포인트 클라우드 |
| 프레임 시퀀스 | pose 가 있는 스캔 폴더 — [프레임 시퀀스](Frame-Sequences-ko) 참고 | 포인트 클라우드 (라벨링) |
| 벤치마크 데이터셋 | KITTI object / tracking / raw, SemanticKITTI, nuScenes, Argoverse 2 — [벤치마크 데이터셋](Benchmark-Datasets-ko) 참고 | 포인트 클라우드 (라벨링) |
| 2D 격자 | map_server `.yaml` + `.pgm` / `.png` / `.bmp`, 또는 이미지만 | 격자 |

## 유지되는 정보
- **옥트리:** `.bt` / `.ot` 의 빈 공간을 다시 기록하고, `.ot` 는 칸 값과 `ColorOcTree` 색을 유지합니다. 추가한 복셀은 log-odds 3.5 (p ≈ 0.97), 지운 복셀은 *미지* 가 됩니다.
- **PCD:** 포인트별 필드 전체, `VIEWPOINT`, 포인트를 지우지 않았다면 organized `WIDTH`/`HEIGHT`. 압축 바이너리 PCD 는 지원하지 않습니다.
- **PLY:** 모든 스칼라 필드. 벡터 필드, 64비트 정수, 정점 이외 요소는 알려 줍니다.
- **텍스트 / NPY:** 좌표(소수 6자리)와 RGB(있을 때) / 좌표만.
- **격자:** `trinary`, `scale`, `raw`, `negate` 와 임계값. 손대지 않은 칸은 원래 픽셀 값을 유지합니다.
- 선택한 형식이 담지 못하는 정보는 쓰기 전에 대화상자로 알려 줍니다.

## 라벨과 박스
| 데이터 | 위치 |
|---|---|
| 포인트 라벨 | PCD / PLY `label`, `instance` 필드 · LAS `classification` · 프레임별 `.label` · 그 외 `name.labels.npz` |
| 복셀 라벨 | 복셀 맵 옆 `name.labels.npz` |
| 클래스 | `labels.yaml` (SemanticKITTI 설정 형식도 읽음) |
| 박스 | `name.boxes.json` 또는 `boxes/<frame>.json` |
| 내보내기 | SemanticKITTI, KITTI object(`label_2` + `calib`), KITTI tracking, KITTI raw tracklets, nuScenes, OpenPCDet — [벤치마크 내보내기](Benchmark-Export-ko) |

## 안전
- 덮어쓸 때 백업 `name.bak_YYYYmmdd_HHMMSS` (파일 메뉴).
- 임시 파일로 쓴 뒤 교체 — 저장이 실패해도 기존 파일은 그대로.
- 잘리거나 형식이 틀린 입력은 오류 메시지로 끝나고, 축당 ±32768칸을 넘는 좌표는 거부됩니다.
