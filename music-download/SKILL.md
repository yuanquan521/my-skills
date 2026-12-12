---
name: music-download
description: 通过内网 234 自部署 musicdl 服务（http://192.168.2.234:5000）搜索音乐并下载入库至 /mnt/music。当用户要求下载歌曲/音乐、按歌名或歌手或曲风标签（如戏腔、国风、粤语老歌）搜歌选曲入库、或查询已下载音乐曲库时使用。
---

# Music Download Skill

调用本目录下的零依赖脚本 `scripts/music-download` 操作内网 `http://192.168.2.234:5000` 音乐服务，将音频直接下载入库到服务端 `/mnt/music`（不拉回本机，不额外下载 `.lrc` 歌词）。

脚本路径：`<本SKILL所在目录>/scripts/music-download`（所有子命令均支持 `--json` 输出结构化结果；服务端地址可通过 `--url` 或环境变量 `MUSICDL_URL` 覆盖）。

## 执行流程

先识别用户给出的检索条件类型，按以下分支执行：

### 1. 已明确「歌名 + 歌手」→ 无损优先自动下载

直接运行 `auto` 一步完成查重、选曲与服务端入库，无需先列候选询问：

```bash
<本SKILL所在目录>/scripts/music-download auto --song "<歌名>" --artist "<歌手>" --json
```

- **自动查重**：若 `/mnt/music` 已存在该曲目的无损版本（`flac`/`wav`/`ape`），脚本默认跳过并返回 `skipped_existing_lossless`；若曲库仅有 `mp3` 而本次搜到了无损，会自动下载无损版本入库；仅当用户明确要求重下覆盖时才传 `--overwrite`。
- **选曲优先级**：脚本已自动剔除平台私有加密格式（`mflac`/`mgg` 等）、`<65s` 或体积异常的 VIP 试听截断片段、伴奏（除非用户点名要伴奏），并按 **无损（FLAC > WAV > APE）> 有损（M4A/AAC/MP3/OGG）**、**录音室原版 > Live（除非用户点名要 Live）**、**高码率/大体积优先** 自动择优下载。
- **批量下载**：用户一次给出多首「歌名 + 歌手」时，逐首执行 `auto` 并汇总入库结果。

完成标准：返回 `action` 为 `downloaded`（含服务端落盘路径 `download.path`、大小、格式、音源）或 `skipped_existing_*`，向用户汇报入库文件名、格式音质、体积与音源。

### 2. 只提供了「歌名」（未指定歌手）→ 先搜未入库候选再让用户选

1. 按歌名过滤搜索并按「歌名版本 + 歌手」聚合去重（**默认自动排除 `/mnt/music` 曲库中已有的歌曲**，仅当用户明确要求查看含已有曲目或升级旧版音质时才加 `--include-existing`）：

   ```bash
   <本SKILL所在目录>/scripts/music-download search --song "<歌名>" --json
   ```

2. 根据返回的 `distinct_artist_count`、`candidates` 与 `excluded_existing` 判断：
   - **若 `candidates` 为空且 `excluded_existing_count > 0`**：说明搜到的版本均已在 `/mnt/music` 曲库中，直接把 `excluded_existing` 里已有的文件名告知用户并结束。
   - **存在多个未入库歌手版本（`distinct_artist_count > 1` 或 `candidate_count > 1`）**：向用户列出编号候选清单（歌名、歌手、音质格式与大小、时长、音源；若同时排除了已有版本可顺带说明已跳过哪些），等待用户指定编号或歌手，**不要自行替用户拍板下载**。
   - **仅剩唯一未入库歌手版本（`distinct_artist_count == 1` 且 `candidate_count == 1`）**：若 `excluded_existing_count == 0`，可直接进入下一步 `pick` 下载并告知所选歌手与音质；若之前已排除了其它歌手的入库版本，仍先询问用户是否还要下这另一个版本。
3. 用户选定某条候选后，使用该候选的 `token` 配合 `song`、`artist` 执行入库（`token` 有效期内直接秒下；若等待期间服务端内存 `token` 过期，脚本会自动按 `song + artist` 重新搜索并下载）：

   ```bash
   <本SKILL所在目录>/scripts/music-download pick \
     --token "<候选token>" \
     --song "<候选song_name>" \
     --artist "<候选singers>" \
     --json
   ```

完成标准：多歌手场景已展示清晰候选清单等待用户确认，或用户确认后返回 `downloaded` 及 `/mnt/music` 落盘路径。

### 3. 按「曲风 / 主题 / 歌手 / 歌词片段」模糊搜索（如“戏腔”、“粤语老歌”）

1. **使用位置参数自由搜索（切勿加 `--song`）**：加 `--song` 会强制要求歌名包含该词，从而漏掉歌名不含标签词的代表作（例如搜“戏腔”时的《赤伶》《牵丝戏》《琵琶行》）。
   - 按曲风 / 主题 / 歌词搜：
     ```bash
     <本SKILL所在目录>/scripts/music-download search "<曲风或关键词>" --limit 20 --json
     ```
   - 仅按某位歌手搜代表作：
     ```bash
     <本SKILL所在目录>/scripts/music-download search "<歌手>" --artist "<歌手>" --limit 20 --json
     ```
2. 脚本已默认剔除 `/mnt/music` 曲库中已有的歌曲，直接将未入库的新候选列表展示给用户挑选（支持单选或多选）；若抽象主题词直接检索命中偏少，可结合音乐常识补充该曲风代表作并调用 `search` 核实可下载音源后一并列出。
3. **选定后的无损升级下载**：
   - 若用户选中的候选本身已是无损（`lossless: true`），直接调 `pick --token "<token>" --song "<song_name>" --artist "<singers>" --json` 秒下；
   - 若宽泛关键词下该候选仅命中了有损格式（`lossless: false`，因单音源每次仅取前 8 条结果），改调 `auto --song "<song_name>" --artist "<singers>" --json` 针对该单曲专搜一次，优先挖掘其它音源的无损版本入库。

完成标准：展示去重后的曲风/歌手候选清单供用户选择，用户选定后完成无损优先入库。

### 4. 查询曲库与连通性自检

```bash
# 查看或按关键词检索 /mnt/music 已入库歌曲
<本SKILL所在目录>/scripts/music-download library "王菲" --json

# 检查 234 服务端连通性、当前入库目录与音源状态
<本SKILL所在目录>/scripts/music-download check --json
```

若报错无法连接 `http://192.168.2.234:5000`，直接提示用户确认当前网络是否可访问 `192.168.2.x` 内网，或检查 `234` 上的 `musicdl-web.service`。

## 音源策略与操作边界

- **默认音源（`--sources mainstream`）**：并发查询 **咪咕 (`migu`)、波点 (`bodian`)、酷我 (`kuwo`)、QQ音乐 (`qq`)、网易云 (`netease`)** 5 大主流源；默认排除经常卡满 35s 超时无结果的酷狗 (`kugou`) 与以网友翻唱/伴奏为主的 5SING (`fivesing`)。当默认 5 源未命中任何有效曲目时，脚本会自动补搜剩余音源。
- **按需切换音源**：仅通过命令行 `--sources` 参数单次指定（支持 `fast`、`all`、`server` 或逗号分隔别名如 `--sources migu,bodian,kuwo`）。
- **只增不改全局状态**：保持服务端 `/api/sources`（网页端默认音源偏好）、`/api/settings/download_dir`（`/mnt/music` 挂载路径）以及已入库文件不变；除非用户明确要求删除某首曲库文件，否则不调用任何删除接口。
