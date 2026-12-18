# MCP 오토 라벨링

**MapBarber 2 의 새 기능.** `mapbarber-mcp` 는 [MCP](https://modelcontextprotocol.io) 서버입니다. 언어 모델(Claude, ChatGPT (Codex), Gemini)이 편집기를 도구로 받아, 클라우드를 여러 방향에서 보고 스캔 때 찍은 사진도 보면서 모든 점에 라벨을 붙이고, 물체마다 3D 박스를 만들고, 자기 작업을 점검합니다. 이 모든 일이 사용자가 보는 창에서 일어나며, 단계마다 바로 그려지고 `Ctrl+Z` 한 번으로 되돌아갑니다.

![MCP 오토 라벨링: Claude 세션이 도구 호출 298 번으로 KITTI 스캔을 라벨링하는 과정과 그 결과를 여러 방향에서 본 장면](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/mcp_labeling.gif)

<sub>실제 Claude 세션을 호출 단위로 다시 재생한 장면. LiDAR 스캔과 사진: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), 2011_09_26_0057 주행 (Geiger et al., CC BY-NC-SA 3.0). 영상: [Auto-labeling with MCP](https://youtu.be/CkgapMGQ6hI).</sub>

서버를 등록하거나 창을 `--mcp` 옵션으로 띄우기 전에는 전부 꺼져 있습니다. 모델에게 주는 명령과 예시는 영어로 적었습니다(서버의 도구 설명과 답도 영어입니다).

## 쓰는 방법 두 가지

```bash
# 1. In the window: the model works on what you see, and you see (and can undo) what it does
./mapbarber.sh --mcp                                  # it looks, selects and suggests labels for you to accept
./mapbarber.sh --mcp-full --mcp-root /data/lidar      # it operates the window: opens documents below that folder,
                                                      # labels, sets the rules, turns the view, saves after a confirmation
#    server to register:  /path/to/MapBarber/build/app/mapbarber-mcp --window

# 2. On its own, without a window, below the folders you allow (repeat --root for more)
#    server to register:  /path/to/MapBarber/build/app/mapbarber-mcp --root /data/lidar --allow-edits --allow-pictures
```

| 창 옵션 | 창 없이 | 모델이 더 할 수 있는 일 |
|---|---|---|
| `--mcp` | *(없음)* | 보기, 선택, 라벨 제안(사용자가 수락·거절) |
| `--mcp-edits` | `--allow-edits` | 라벨 직접 붙이기, 제안 수락, 객체·3D 박스 만들기 |
| `--mcp-pictures` | `--allow-pictures` | 클라우드 그림과 스캔 사진 보기(그림은 모델 제공자에게 전송됩니다) |
| `--mcp-writes` | `--allow-writes` | 저장·내보내기 — 매번 미리보기와 확인 낱말을 거쳐서 |
| `--mcp-control` | — | 문서 열기, 보호 규칙 바꾸기, 사용자 단계 되돌리기, 시점 돌리기 |
| `--mcp-full` | — | 위 네 가지 전부 |
| `--mcp-eval-dir DIR` | `--eval-dir DIR` | 측정용: 라벨 스냅숏과 모든 호출 기록 |

## 도우미에 연결하기

먼저 `./mapbarber.sh` 로 한 번 빌드하고, 쓰는 클라이언트에 서버를 등록합니다. 아래는 창 방식 서버이고, 창 없이 쓰려면 `--window` 대신 `--root /data/lidar --allow-edits --allow-pictures` 를 줍니다.

**Claude Code**

```bash
claude mcp add mapbarber-window -- /path/to/MapBarber/build/app/mapbarber-mcp --window
```

**Claude Desktop** — `~/.config/Claude/claude_desktop_config.json` (리눅스)

```json
{
  "mcpServers": {
    "mapbarber-window": {
      "command": "/path/to/MapBarber/build/app/mapbarber-mcp",
      "args": ["--window"]
    }
  }
}
```

**ChatGPT — Codex CLI** (ChatGPT 데스크톱 앱과 Codex IDE 확장도 같은 `~/.codex/config.toml` 을 읽습니다. MapBarber 는 리눅스에서 돌아가므로 리눅스에서는 Codex CLI 로 씁니다)

```bash
codex mcp add mapbarber-window -- /path/to/MapBarber/build/app/mapbarber-mcp --window
```

또는 `~/.codex/config.toml` 에:

```toml
[mcp_servers.mapbarber-window]
command = "/path/to/MapBarber/build/app/mapbarber-mcp"
args = ["--window"]
tool_timeout_sec = 600      # large clouds: some tools take longer than the default 60 s
```

**Gemini CLI**

```bash
gemini mcp add -s user mapbarber-window /path/to/MapBarber/build/app/mapbarber-mcp -- --window
```

또는 `~/.gemini/settings.json` 에:

```json
{
  "mcpServers": {
    "mapbarber-window": {
      "command": "/path/to/MapBarber/build/app/mapbarber-mcp",
      "args": ["--window"],
      "timeout": 600000
    }
  }
}
```

웹의 ChatGPT 처럼 인터넷 너머의 MCP 서버에만 붙는 클라이언트는 쓸 수 없습니다. MapBarber 는 일부러 네트워크 포트를 열지 않습니다. 눈으로 보고 라벨링하려면 도구가 돌려주는 그림을 모델에게 넘기는 클라이언트가 필요합니다(Claude, Gemini CLI 는 넘깁니다). 그림이 없어도 점 수·범위·목록은 씁니다. MapBarber 를 새로 빌드한 뒤에는 창과 클라이언트를 다시 시작해야 새 프로그램이 돕니다.

작업을 지켜보려면 창 서버(`--window`)를 등록하세요. 창 없는 서버만 등록한 클라이언트에게 "뷰어에서" 작업하라고 하면, 가짜 마우스·키보드 입력으로 창을 조작하려 할 수 있습니다(Codex 에서 실제로 있었습니다). MapBarber 도구만 쓰라고 말해 주세요 — 서버 안내문과 라벨링 skill 도 같은 것을 알려 줍니다.

## 순서대로

1. **한 번 빌드:** `./mapbarber.sh` (없는 것을 설치하고 창과 함께 `build/app/mapbarber-mcp` 를 만듭니다).
2. **서버 등록:** 위처럼 도우미에 한 번만 등록합니다.
3. **MCP 를 켜고 창 실행:** 스캔을 함께 엽니다. 예:
   `./mapbarber.sh --mcp-full --mcp-root /data/lidar /data/lidar/drive_0005`. 상태 표시줄에 *MCP on* 이 뜹니다.
4. **도우미 실행:** 연결되면 상태 표시줄이 *MCP connected* 가 됩니다. 도우미 쪽에서 확인하려면 Claude Code·Gemini CLI 는
   `/mcp`, Codex 는 `codex mcp list`.
5. **부탁하기**(아래 예). 모델이 돌린 도구 이름이 상태 표시줄에 뜨고, 모든 변경이 바로 그려지며 Ctrl+Z 한 번으로 되돌아갑니다.
6. **저장:** 모델이 `save`·`export` 를 부르면 첫 호출은 쓸 파일과 확인 낱말만 줍니다. 모델이 묻고, 동의해야 씁니다.

스캔 때 찍은 사진(카메라 자세가 있는 컬러 사진, 또는 KITTI 문서의 카메라 2)이 있으면 위치를 알려 주세요. `--mcp-pictures`
(`--mcp-full` 에 포함)가 켜져 있으면 물체를 구분하는 데 씁니다 — [사진 열기](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/MCP.md#opening-photos). MapBarber 창이 여러 개면
일할 창의 프로세스 번호를 붙여 `mapbarber-mcp --window PID` 로 등록합니다.

## 이렇게 맡깁니다

창에서 스캔을 열고, 예를 들어 이렇게 부탁합니다(명령은 영어로).

> *Label every point of the frames in front with the SemanticKITTI classes, make a 3D box for each car, pedestrian and cyclist, check your work with find_problems, and tell me what saving would write.*

서버가 모델에게 잘 칠하는 법을 알려 줍니다: 클라우드를 물체 경계에서 끊기는 세그먼트로 나누고, 그림·올가미·사진으로 고르되 세그먼트 단위로 맞추고, 물체마다 따로 칠하고, 세그먼트 안에서만 빈 곳을 채우고, `find_problems` 가 아무것도 찾지 못할 때까지 되풀이합니다. 모든 단계가 창에 보이고 Ctrl+Z 로 되돌릴 수 있습니다. 사람 손 없이 속도·정확도를 재려면 서버를 창 없이 `--allow-edits --allow-writes --eval-dir DIR` 로 띄웁니다: 모든 호출이 기록되고 `snapshot` 이 라벨을 `DIR` 에 씁니다.

모델이 받는 도구: `open`, `info`, `classes`, `rules`, `picture`, `photos`, `select`, `segments`, `label`, `suggestions`, `objects`, `boxes`, `find_problems`, `clip`, `points`, `history`, `save`, `export` 등 — 하나하나의 설명은 [docs/MCP.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/MCP.md#tools) (영어)에 있습니다.

## 속도·정확도 측정

창은 `--mcp-eval-dir DIR`, 창 없는 서버는 `--eval-dir DIR`. 모든 호출이 `DIR/mcp_calls.jsonl` 에 한 줄씩(시각, 도구, 성공 여부, 걸린 시간, 인자) 남고, `snapshot` 도구가 라벨·박스·클래스를 묻지 않고 `DIR/<이름>/` 에 씁니다 — 나중에 정답과 비교해 채점할 때 씁니다.

## 라벨링 skill

[`skills/mapbarber-labeling`](https://github.com/Hyounjun-Oh/MapBarber/blob/main/skills/mapbarber-labeling/SKILL.md) 은 모델에게 잘 라벨링하는 법을 알려 줍니다: 클라우드 360° 전체를 읽고 장면 메모를 쓰고, 덩어리와 세그먼트로 나누고, 덩어리마다 크기·모양·위치·맥락·사진으로 판단하고(애매하면 증거 투표), 지면을 띠로 나누고, 물체마다 알맞은 크기와 방향으로 박스를 만들고, 프레임마다 점검합니다. [Agent Skill](https://agentskills.io) 형식이라 `SKILL.md` 하나를 Claude, ChatGPT (Codex), Gemini 가 똑같이 읽습니다.

```bash
# Claude Code
mkdir -p ~/.claude/skills && cp -r skills/mapbarber-labeling ~/.claude/skills/
# ChatGPT (Codex CLI) and Gemini CLI both read ~/.agents/skills
mkdir -p ~/.agents/skills && cp -r skills/mapbarber-labeling ~/.agents/skills/
# or, in Gemini CLI only
gemini skills install https://github.com/Hyounjun-Oh/MapBarber.git --path skills/mapbarber-labeling
```

클라이언트를 다시 시작하세요. MapBarber 로 라벨링해 달라고 하면 skill 이 스스로 불려 옵니다. 이름으로 부르려면 Claude Code 는 `/mapbarber-labeling`, Codex 는 `$mapbarber-labeling` 입니다(Codex 와 Gemini CLI 는 `/skills` 로 목록을 봅니다). 프로젝트 폴더(`.claude/skills/`, `.agents/skills/`)에 복사하면 그 프로젝트에서만 씁니다.

## 잘 안 될 때

| 모델이 받은 답 | 할 일 |
|---|---|
| `no_window` | 창을 `--mcp` 옵션으로 띄웁니다(3단계). 옵션 없이 띄운 창은 MCP 가 꺼져 있습니다. |
| `no_document` | 창에서 스캔을 열거나, 모델이 열 수 있게 합니다(`--mcp-control` 또는 `--mcp-full` 과 `--mcp-root`). |
| `not_allowed` | 허용 폴더 밖의 경로입니다. 창은 `--mcp-root`, 창 없는 서버는 `--root` 로 그 위 폴더를 줍니다. |
| `busy` | 창에서 붓질 중이거나 대화 상자가 떠 있습니다. 끝내고 다시 부탁합니다. |
| 모르는 도구·인자 | 클라이언트가 예전 빌드의 도구 목록을 들고 있습니다. 창과 클라이언트를 다시 시작합니다(Claude Code 는 `/mcp` → 다시 연결). `info` 의 `describe` 로 지금 설명을 봅니다. |
| 시간 초과 | 큰 클라우드: 클라이언트의 도구 시간 제한을 늘립니다(Codex `tool_timeout_sec`, Gemini `timeout`). |

## 안전

네트워크 포트를 열지 않고, 지정한 폴더 아래의 파일만 열며, 미리보기와 확인 없이는 아무것도 쓰지 않고, 파일을 지우거나 코드를 실행하는 도구가 없습니다. `save`·`export` 는 클라이언트의 자동 허용 목록에 넣지 마세요. 모든 도구·옵션·안전 규칙: [docs/MCP.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/MCP.md).
