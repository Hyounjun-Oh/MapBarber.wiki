<p align="center"><img src="https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/logo-light.svg" alt="MapBarber" width="420"></p>

**MapBarber** 는 로봇 맵 편집기입니다. OctoMap 복셀 맵, 포인트 클라우드, ROS 2D 점유 격자를 다루고, 단일 클라우드·LiDAR 스캔 시퀀스·복셀 맵을 라벨링합니다. **MapBarber 2** 는 리눅스용으로 C++20·Qt 6 으로 새로 작성했고, **MCP** 를 통해 언어 모델이 스캔을 라벨링하는 동안 지켜보며 고칠 수 있습니다.

**[English wiki →](Home)**

> [!NOTE]
> 이 위키는 **MapBarber 2** (C++, 리눅스) 기준입니다. 도구·키·문구가 버전 1 과 같아서, 버전 1 로 녹화한 애니메이션도 그대로 맞습니다. 버전 1 (파이썬, Windows·macOS 도 지원)은 [`python-legacy`](https://github.com/Hyounjun-Oh/MapBarber/tree/python-legacy) 브랜치에 있습니다.

| [![MapBarber 2 — 영상](https://img.youtube.com/vi/LkjfswmHn80/hqdefault.jpg)](https://youtu.be/LkjfswmHn80) | [![MCP 오토 라벨링 — 영상](https://img.youtube.com/vi/CkgapMGQ6hI/hqdefault.jpg)](https://youtu.be/CkgapMGQ6hI) |
|:---:|:---:|
| **MapBarber 2** 한눈에 보기 | **MCP 오토 라벨링** — 언어 모델이 스캔을 라벨링 |

![복셀 편집기, 포인트 클라우드 편집기, 2D 격자 편집기, 포인트 클라우드 라벨링, 3D 물체 라벨링, 자동 3D 박스 라벨링](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/home_ko.webp)

<sub>LiDAR 데이터: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), 2011_09_26_0005 주행 (Geiger et al.), CC BY-NC-SA 3.0. 0번 프레임은 직접 라벨링한 GT.</sub>

## 처음이라면
1. [설치](Installation-ko) — 스크립트 하나가 어느 리눅스 PC 에서나 설치·빌드·실행까지
2. [시작하기](Getting-Started-ko) — 맵 열기, 탭, 저장, 데모 폴더

## 맵 편집
| 페이지 | 내용 |
|---|---|
| [복셀 편집기](Voxel-Editor-ko) | OctoMap `.bt` / `.ot`: 지우기, 추가, 고립 덩어리, 상자, 슬라이스, 자 |
| [포인트 클라우드 편집기](Point-Cloud-Editor-ko) | PCD, PLY, LAS/LAZ, 텍스트, `.bin`, `.npy`, `.npz`: 잡음 필터, 솎아내기, 필드별 색 |
| [2D 격자 편집기](Grid-Editor-ko) | ROS map_server 맵: 펜, 직선, 사각형, 채우기, 잡티, 테두리 자르기 |
| [변환](Conversion-ko) | 복셀 ↔ 클라우드 ↔ 2D 격자, 손실 없는 왕복 변환 |

## 라벨링
| 페이지 | 내용 |
|---|---|
| [라벨링](Labeling-ko) | 라벨링 모드, 클래스, 라벨 도구, 보호, 검수, 물체, 라벨 파일 |
| [스마트 선택](Smart-Pick-ko) | 클릭 한 번에 물체·면·평면 선택, 지면 필터 |
| [3D 박스](3D-Boxes-ko) | 라벨에서 자동으로 만드는 세워진 박스, 편집, 벗어난 점 |
| [자동 3D 박스 라벨링](Auto-3D-Box-Labeling-ko) | 시퀀스에서 박스와 포인트 라벨을 시간순·역순으로 이어 붙이기 |
| [MCP 오토 라벨링](Auto-Labeling-with-MCP-ko) | **2 신규:** Claude, ChatGPT (Codex), Gemini 가 창에서 스캔을 라벨링 — 연결, 권한, 작업 예, 문제 해결 |
| [벤치마크 데이터셋](Benchmark-Datasets-ko) | KITTI, SemanticKITTI, nuScenes, Argoverse 2 를 라벨·박스와 함께 열기, 수정 내용이 저장되는 곳 |
| [벤치마크 내보내기](Benchmark-Export-ko) | SemanticKITTI, KITTI object·tracking·tracklets, nuScenes, OpenPCDet: 폴더 구성, 클래스 이름, 제외되는 것 |
| [프레임 시퀀스](Frame-Sequences-ko) | 스캔 폴더, pose, 타임라인, 프레임 간 라벨 전달 |

## 참고
- [단축키](Keyboard-Shortcuts-ko) — 작업별로 묶은 모든 키
- [파일 형식](Files-and-Formats-ko) — 형식별로 유지되는 정보, 라벨·박스 저장 위치
- [명령행](Command-Line-ko) — 창 없이 일괄 정리·변환, 창 옵션
- [FAQ](FAQ-ko) — 문제 해결, 동작 원리, 언어, 라이선스와 인용
