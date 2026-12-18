# 설치

## 필요 조건
- 리눅스(x86-64 에서 확인)와 OpenGL 3.3 그래픽 드라이버
- 데스크톱 환경: X11, 또는 XWayland 를 통한 Wayland (실행 스크립트가 자동 선택)

Windows·macOS 에서도 도는 버전 1 (파이썬)은 [`python-legacy`](https://github.com/Hyounjun-Oh/MapBarber/tree/python-legacy) 브랜치에 있습니다.

## 소스로 실행
```bash
git clone https://github.com/Hyounjun-Oh/MapBarber.git
cd MapBarber
./mapbarber.sh                                  # 빈 창 — 맵 파일을 끌어다 놓으세요
./mapbarber.sh map.bt scan.pcd drive/           # 또는 파일·프레임 폴더·데이터셋을 바로 열기 (하나마다 탭 하나)
./mapbarber.sh scan.pcd -o map.bt -r 0.1        # 또는 창 없이 작업 (명령행 참고)
```
처음 실행할 때 빠진 것을 시스템 패키지(apt, dnf, pacman, zypper — 관리자 암호를 물음)로 설치하고 `build/app` 에 1~4 분 동안 빌드합니다. 그다음부터는 바로 실행됩니다. 관리자 권한이 없거나 시스템 패키지가 너무 오래됐으면 컴파일러와 Qt 를 `build/tools` 에 내려받고, 컴퓨터의 다른 곳은 건드리지 않습니다. Ubuntu 20.04·22.04·24.04, Debian 12, Fedora, Arch, openSUSE Tumbleweed 에서 아무것도 없는 상태부터 확인했습니다.

| 설정 | 효과 |
|---|---|
| `MAPBARBER_TOOLS=private ./mapbarber.sh` | 시스템 패키지를 쓰지 않고 항상 `build/tools` 사용 |
| `MAPBARBER_TOOLS=system ./mapbarber.sh` | `build/tools` 에 아무것도 내려받지 않음 |

스크립트가 한 일은 `build/mapbarber.log` 에 남습니다. `build` 폴더를 지우면 스크립트가 만든 것이 모두 지워집니다(시스템 패키지는 제외). MapBarber 폴더에 쓸 수 없으면(모든 사용자용 설치) 사용자마다 `~/.cache/mapbarber-cpp` 에 빌드합니다.

빌드하면 `build/app/mapbarber-cli` (Qt 없는 명령행)와 `build/app/mapbarber-mcp` (MCP 서버, [MCP 오토 라벨링](Auto-Labeling-with-MCP-ko) 참고)도 함께 만들어집니다.

## 선택 사항
| 기능 | 필요한 것 |
|---|---|
| LAZ 파일 | LASzip (`liblaszip-dev`, `laszip-devel`, `laszip`) — 가능하면 스크립트가 설치합니다. 없으면 LAZ 만 이유와 함께 거부하고, LAS 와 나머지는 모두 됩니다 |

## 직접 빌드
```bash
cmake --preset release && cmake --build --preset release
```
g++ 11 이상(C++20), CMake 3.22 (프리셋은 3.25), Eigen, nlohmann-json, zlib, LZ4, zstd 가 필요하고, 창에는 Qt 6.2 와 OpenGL 3.3, 테스트에는 Catch2 3 과 liboctomap 이 필요합니다.

## 업데이트
`git pull` 후 `./mapbarber.sh` 로 다시 실행하세요. 소스가 바뀌었으면 다시 빌드합니다. 실행 중인 창은 시작할 때의 프로그램을 그대로 쓰므로 먼저 닫으세요. MCP 를 쓰면 새 도구 목록을 읽도록 도우미도 다시 시작하세요.
