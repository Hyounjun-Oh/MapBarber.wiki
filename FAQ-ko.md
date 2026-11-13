# FAQ

## 창이 열리지 않아요
- 데스크톱 환경이 필요합니다. Wayland 에서는 실행 스크립트가 XWayland 를 씁니다.
- `.venv/` 를 지우면 다음 실행에서 의존 라이브러리를 다시 설치합니다.

## `git pull` 뒤 패널이 이상해요
MapBarber 를 다시 실행하세요. 실행 중인 창은 시작할 때의 코드와 번역을 그대로 씁니다.

## KITTI raw 주행에서 pose 가 안 보여요
주행 폴더에 `oxts/data` 가 있어야 하고, `calib_imu_to_velo.txt` 가 한 단계 위 폴더에 있어야 합니다(KITTI 배포 구성 그대로).

## 자동 라벨링이 물체를 놓치거나 너무 많이 가져가요
[[자동 3D 박스 라벨링|Auto-3D-Box-Labelling-ko]] 참고: 빠른 물체는 *박스 주변 탐색* 을 키우고, `?` 프레임을 확인하고, 박스를 고친 뒤 *고친 박스부터 다시 자동 라벨링* 을 쓰세요. 확정 점수 미만인 프레임은 다음 프레임의 기준이 되지 않습니다.

## 동작 원리
MapBarber 는 공개된 파일 구조만 보고 독립적으로 작성했고, OctoMap·PCL·map_server 의 코드를 쓰거나 파생하지 않았습니다. 옥트리는 선형 옥트리(정렬된 Morton 코드)로 읽고 쓰며, 편집은 정렬된 칸 키의 집합 연산, 연결 성분과 이웃 탐색은 SciPy, 렌더링은 Qt 창 안의 VTK 입니다.

## 언어
English, 한국어, 日本語, 简体中文, Deutsch, Español. 추가하려면 `mapbarber/locales/en.json` 을 복사해 번역하고, `mapbarber/i18n.py` 의 `LANGUAGES` 에 코드를 넣은 뒤 테스트를 돌리세요.

## 라이선스와 데이터
MapBarber 는 MIT 라이선스입니다. 라벨링 애니메이션은 KITTI 데이터를 씁니다: LiDAR 데이터: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), 2011_09_26_0005 주행 (Geiger et al.), CC BY-NC-SA 3.0. 0번 프레임은 직접 라벨링한 GT.
