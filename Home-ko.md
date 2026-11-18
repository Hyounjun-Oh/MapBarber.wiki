<p align="center"><img src="https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/logo-light.svg" alt="MapBarber" width="420"></p>

**MapBarber** 는 로봇 맵 편집기입니다. OctoMap 복셀 맵, 포인트 클라우드, ROS 2D 점유 격자를 다루고, 1.1 버전부터는 단일 클라우드, LiDAR 스캔 시퀀스, 복셀 맵을 다루는 포인트 클라우드 라벨링 도구도 됩니다.

**[English wiki →](Home)**

![복셀 편집기, 포인트 클라우드 편집기, 2D 격자 편집기, 포인트 클라우드 라벨링, 3D 물체 라벨링, 자동 3D 박스 라벨링](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/home_ko.webp)

<sub>LiDAR 데이터: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), 2011_09_26_0005 주행 (Geiger et al.), CC BY-NC-SA 3.0. 0번 프레임은 직접 라벨링한 GT.</sub>

## 처음이라면
1. [설치](Installation-ko) — 소스로 실행하거나 pip 로 설치
2. [시작하기](Getting-Started-ko) — 맵 열기, 탭, 저장, 데모 폴더

## 맵 편집
| 페이지 | 내용 |
|---|---|
| [복셀 편집기](Voxel-Editor-ko) | OctoMap `.bt` / `.ot`: 지우기, 추가, 고립 덩어리, 상자, 슬라이스, 자 |
| [포인트 클라우드 편집기](Point-Cloud-Editor-ko) | PCD, PLY, LAS/LAZ, 텍스트, `.bin`: 잡음 필터, 솎아내기, 필드별 색 |
| [2D 격자 편집기](Grid-Editor-ko) | ROS map_server 맵: 펜, 직선, 사각형, 채우기, 잡티, 테두리 자르기 |
| [변환](Conversion-ko) | 복셀 ↔ 클라우드 ↔ 2D 격자, 손실 없는 왕복 변환 |

## 라벨링 (1.1 신규)
| 페이지 | 내용 |
|---|---|
| [라벨링](Labeling-ko) | 라벨링 모드, 클래스, 라벨 도구, 보호, 검수, 물체, 라벨 파일 |
| [스마트 선택](Smart-Pick-ko) | 클릭 한 번에 물체·면·평면 선택, 지면 필터 |
| [3D 박스](3D-Boxes-ko) | 라벨에서 자동으로 만드는 세워진 박스, 편집, 벗어난 점 |
| [자동 3D 박스 라벨링](Auto-3D-Box-Labeling-ko) | 시퀀스에서 박스와 포인트 라벨을 시간순·역순으로 이어 붙이기 |
| [벤치마크 데이터셋](Benchmark-Datasets-ko) | KITTI, SemanticKITTI, nuScenes, Argoverse 2 를 라벨·박스와 함께 열기, 수정 내용이 저장되는 곳 |
| [벤치마크 내보내기](Benchmark-Export-ko) | SemanticKITTI, KITTI object·tracking·tracklets, nuScenes, OpenPCDet: 폴더 구성, 클래스 이름, 제외되는 것 |
| [프레임 시퀀스](Frame-Sequences-ko) | 스캔 폴더, pose, 타임라인, 프레임 간 라벨 전달 |

## 참고
- [단축키](Keyboard-Shortcuts-ko) — 작업별로 묶은 모든 키
- [파일 형식](Files-and-Formats-ko) — 형식별로 유지되는 정보, 라벨·박스 저장 위치
- [명령행](Command-Line-ko) — 창 없이 일괄 정리·변환
- [FAQ](FAQ-ko) — 문제 해결, 동작 원리, 언어, 라이선스
