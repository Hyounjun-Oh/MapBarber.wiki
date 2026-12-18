# FAQ

## 창이 열리지 않아요
- 데스크톱 환경과 OpenGL 3.3 그래픽 드라이버가 필요합니다. Wayland 에서는 실행 스크립트가 XWayland 를 씁니다.
- 빌드가 실패하면 `build/mapbarber.log` 에 이유가 있습니다. `build` 폴더를 지우면 다음 실행에서 처음부터 다시 합니다.

## `git pull` 뒤 패널이 이상해요
MapBarber 를 닫고 `./mapbarber.sh` 로 다시 실행하세요. 소스가 바뀌었으면 다시 빌드하며, 실행 중인 창은 시작할 때의 프로그램과 번역을 그대로 씁니다.

## 언어 모델이 MapBarber 에 연결되지 않아요
[MCP 오토 라벨링 › 잘 안 될 때](Auto-Labeling-with-MCP-ko#잘-안-될-때) 참고.

## KITTI raw 주행에서 pose 가 안 보여요
주행 폴더에 `oxts/data` 가 있어야 하고, `calib_imu_to_velo.txt` 가 한 단계 위 폴더에 있어야 합니다(KITTI 배포 구성 그대로).

## 자동 라벨링이 물체를 놓치거나 너무 많이 가져가요
[자동 3D 박스 라벨링](Auto-3D-Box-Labeling-ko) 참고: 빠른 물체는 *박스 주변 탐색* 을 키우고, `?` 프레임을 확인하고, 박스를 고친 뒤 *고친 박스부터 다시 자동 라벨링* 을 쓰세요. 확정 점수 미만인 프레임은 다음 프레임의 기준이 되지 않습니다.

## 동작 원리
MapBarber 는 공개된 파일 구조만 보고 독립적으로 작성했고, OctoMap·PCL·map_server 의 코드를 쓰거나 파생하지 않았습니다. 버전 2 는 C++20 으로 작성했습니다. 옥트리는 직접 읽고 쓰며 정렬된 압축 키로 메모리에 두고, 편집은 그 키의 집합 연산, 이웃 탐색은 프레임마다 KD-tree (nanoflann), 연결 성분은 union-find, 창은 Qt 6 과 자체 OpenGL 3.3 뷰입니다. 같은 순서로 작업하면 버전 1 과 같은 파일이 나오며 테스트가 이를 비교합니다. 자세한 내용은 [docs/DESIGN.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/DESIGN.md) (영어).

## 언어
English, 한국어, 日本語, 简体中文, Deutsch, Español. 추가하려면 `share/locales/en.json` 과 `share/locales/cpp.json` 의 `en` 부분을 복사해 번역하고, 파일을 `src/app/resources.qrc` 에, 언어를 `src/app/i18n.cpp` 의 `Translator::languages()` 에 넣은 뒤 테스트를 돌리세요. MCP 관련 문구는 모든 언어에서 영어로 둡니다.

## 라이선스와 인용
MapBarber 는 MIT 라이선스이며 © 2026 Hyounjun Oh 입니다. 복사본에는 저작권 표시를 남기고, MapBarber 를 쓴 결과물에는 다음과 같이 인용해야 합니다.

> H. Oh, *MapBarber*, v2.0.0, 2026. https://github.com/Hyounjun-Oh/MapBarber

BibTeX 와 서드파티 라이선스: [README › License and citation](https://github.com/Hyounjun-Oh/MapBarber#license-and-citation), [THIRD_PARTY_NOTICES.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/THIRD_PARTY_NOTICES.md).

라벨링 애니메이션은 KITTI 데이터를 씁니다: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), 2011_09_26_0005·2011_09_26_0057 주행 (Geiger et al.), CC BY-NC-SA 3.0. 0005 주행의 0번 프레임은 직접 라벨링한 GT.
