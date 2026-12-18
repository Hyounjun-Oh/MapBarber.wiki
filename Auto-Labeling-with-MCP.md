# Auto-Labeling with MCP

**New in MapBarber 2.** `mapbarber-mcp` is an [MCP](https://modelcontextprotocol.io) server: a language model — Claude, ChatGPT (Codex) or Gemini — gets the editor as tools. It looks at the cloud from every side and at the photos taken with the scan, labels every point, makes a 3D box per object and checks its own work, in your window while you watch. Every step is drawn at once and is one `Ctrl+Z` away.

![Auto-labeling through MCP: a Claude session labels a KITTI scan in 298 tool calls, replayed step by step, then the result from every side](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/mcp_labeling.gif)

<sub>A real Claude session, replayed call by call. LiDAR scan and photo: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drive 2011_09_26_0057 (Geiger et al., CC BY-NC-SA 3.0). Video: [Auto-labeling with MCP](https://youtu.be/CkgapMGQ6hI).</sub>

All of it is off unless you register the server or start the window with an `--mcp` option.

## Two ways to work

```bash
# 1. In the window: the model works on what you see, and you see (and can undo) what it does
./mapbarber.sh --mcp                                  # it looks, selects and suggests labels for you to accept
./mapbarber.sh --mcp-full --mcp-root /data/lidar      # it operates the window: opens documents below that folder,
                                                      # labels, sets the rules, turns the view, saves after a confirmation
#    server to register:  /path/to/MapBarber/build/app/mapbarber-mcp --window

# 2. On its own, without a window, below the folders you allow (repeat --root for more)
#    server to register:  /path/to/MapBarber/build/app/mapbarber-mcp --root /data/lidar --allow-edits --allow-pictures
```

| Window option | Without a window | The model may also … |
|---|---|---|
| `--mcp` | *(none)* | look, select, and suggest labels that you accept or reject |
| `--mcp-edits` | `--allow-edits` | label directly, accept suggestions, make objects and 3D boxes |
| `--mcp-pictures` | `--allow-pictures` | see pictures of the cloud and the scan's photos (they are sent to the model's provider) |
| `--mcp-writes` | `--allow-writes` | save and export — each time after a dry run and a confirmation word |
| `--mcp-control` | — | open documents, change the protection rules, undo your steps, turn the view |
| `--mcp-full` | — | all four above |
| `--mcp-eval-dir DIR` | `--eval-dir DIR` | write snapshots of the labels and a log of every call, for measuring |

## Connect your assistant

Build first (`./mapbarber.sh` once), then register the server with your client. The examples use the window server; for the windowless one, replace `--window` with `--root /data/lidar --allow-edits --allow-pictures`.

**Claude Code**

```bash
claude mcp add mapbarber-window -- /path/to/MapBarber/build/app/mapbarber-mcp --window
```

**Claude Desktop** — `~/.config/Claude/claude_desktop_config.json` (Linux)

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

**ChatGPT — Codex CLI** (the ChatGPT desktop app and the Codex IDE extension read the same `~/.codex/config.toml`; MapBarber runs on Linux, so on Linux this is the Codex CLI)

```bash
codex mcp add mapbarber-window -- /path/to/MapBarber/build/app/mapbarber-mcp --window
```

or in `~/.codex/config.toml`:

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

or in `~/.gemini/settings.json`:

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

ChatGPT on the web and other clients that reach MCP servers only over the internet cannot be used: MapBarber opens no network port, by design. Labeling by sight needs a client that passes the images of tools to the model (Claude and Gemini CLI do); without pictures the model still has counts, extents and lists. After rebuilding MapBarber, restart the window and the client so that both run the new program.

To watch the work, register the window server (`--window`). A client given only the windowless server and asked to work "in the viewer" may try to operate the window with simulated mouse and keyboard input (this has happened with Codex): tell it to use the MapBarber tools only — the server and the labeling skill tell it too.

## Step by step

1. **Build once:** `./mapbarber.sh` (it installs what is missing and builds `build/app/mapbarber-mcp` with the window).
2. **Register the server** with your assistant, as above. This is done once.
3. **Start the window with MCP on** and open a scan in it, for example
   `./mapbarber.sh --mcp-full --mcp-root /data/lidar /data/lidar/drive_0005`. The status bar says *MCP on*.
4. **Start the assistant.** When it connects, the status bar says *MCP connected*. To check from the assistant's side:
   `/mcp` in Claude Code and Gemini CLI, `codex mcp list` for Codex.
5. **Ask** (see below). Each tool the model runs is named in the status bar; every change is drawn at once and is one
   Ctrl+Z away.
6. **Save.** When the model calls `save` or `export`, the first call only lists the files and gives a confirmation word;
   it asks you, and writes only when you agree.

With photos taken with the scan (colour pictures with camera poses, or camera 2 of a KITTI document), tell the model
where they are: with `--mcp-pictures` (part of `--mcp-full`) it uses them to tell objects apart — see
[Opening photos](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/MCP.md#opening-photos). With several MapBarber windows open, register `mapbarber-mcp --window PID`
with the process number of the window to work in.

## A session

Open a scan in the window, then ask, for example:

> *Label every point of the frames in front with the SemanticKITTI classes, make a 3D box for each car, pedestrian and cyclist, check your work with find_problems, and tell me what saving would write.*

The server tells the model how to work well: split the cloud into segments that stop at object borders, choose by pictures, lassos and photos, snap the choice to segments, paint each object as its own object, fill the gaps inside segments, and repeat until `find_problems` reports nothing. You see every step in the window and can take any of them back with Ctrl+Z. For measuring speed and accuracy without your hand, run the server on its own with `--allow-edits --allow-writes --eval-dir DIR`: every call is recorded and `snapshot` writes the labels into `DIR`.

The tools the model gets: `open`, `info`, `classes`, `rules`, `picture`, `photos`, `select`, `segments`, `label`, `suggestions`, `objects`, `boxes`, `find_problems`, `clip`, `points`, `history`, `save`, `export` and more — each described in [docs/MCP.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/MCP.md#tools).

## Measuring speed and accuracy

`--mcp-eval-dir DIR` for the window, `--eval-dir DIR` for the server on its own. Every call adds a line to `DIR/mcp_calls.jsonl` (time, tool, success, duration, arguments), and the tool `snapshot` writes the labels, boxes and classes into `DIR/<name>/` without asking — for scoring a session against ground truth afterwards.

## Labeling skill

[`skills/mapbarber-labeling`](https://github.com/Hyounjun-Oh/MapBarber/blob/main/skills/mapbarber-labeling/SKILL.md) teaches the model how to label well: read all 360° of the cloud, write a scene note, split it into clusters and segments, decide each cluster by size, shape, place, context and photo (an evidence vote when unsure), divide the ground into bands, box every object with sensible sizes and headings, and check every frame. It is an [Agent Skill](https://agentskills.io) — one `SKILL.md` that Claude, ChatGPT (Codex) and Gemini read alike:

```bash
# Claude Code
mkdir -p ~/.claude/skills && cp -r skills/mapbarber-labeling ~/.claude/skills/
# ChatGPT (Codex CLI) and Gemini CLI both read ~/.agents/skills
mkdir -p ~/.agents/skills && cp -r skills/mapbarber-labeling ~/.agents/skills/
# or, in Gemini CLI only
gemini skills install https://github.com/Hyounjun-Oh/MapBarber.git --path skills/mapbarber-labeling
```

Restart the client. The skill comes in by itself when you ask to label with MapBarber; to call it by name, use `/mapbarber-labeling` in Claude Code or `$mapbarber-labeling` in Codex (`/skills` lists the skills in Codex and Gemini CLI). Copying it into a project instead (`.claude/skills/`, `.agents/skills/`) keeps it to that project.

## When something does not work

| The model says | What to do |
|---|---|
| `no_window` | Start the window with an `--mcp` option (step 3); a window started without one has MCP off. |
| `no_document` | Open a scan in the window, or let the model open one (`--mcp-control` or `--mcp-full` with `--mcp-root`). |
| `not_allowed` | The path lies outside the allowed folders: start the window with `--mcp-root` above it, or the server with `--root`. |
| `busy` | You are painting or a dialog is open in the window; finish it and ask again. |
| a tool or argument it does not know | The client still holds the tool list of an older build: restart the window and the client (in Claude Code, `/mcp` → reconnect). `info` with `describe` gives the current description of a tool. |
| a timeout | Large clouds: raise the client's tool timeout (Codex `tool_timeout_sec`, Gemini `timeout`). |

## Safety

No network port is opened, files are opened below the folders you name only, nothing is written without a dry run and a confirmation, and no tool deletes files or runs code. Keep `save` and `export` out of your client's auto-approve list. Every tool, option and safety rule: [docs/MCP.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/MCP.md).
