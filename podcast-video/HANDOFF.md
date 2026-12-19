# 停損王 podcast 字幕影片：交接文件

給接手的 Claude。照這份做，產出會跟 EP176、EP177 完全一致。所有數值都直接來自 `podcast_to_video.py`；成品規格是用 ffprobe 量 EP177 成品得到的。

---

## 0. 一句話流程

使用者給 **Vocaroo 音檔連結＋校正版 SRT** → 下載 mp3 → 用本資料夾的 `podcast_to_video.py`、`assets/cover.png`、思源宋體 Bold 轉檔 → 產出 `out/停損王_EP{集數}.mp4` → 抽一格畫面檢查 → 用 SendUserFile 傳給使用者。

```bash
# 0) 準備（字型只要抓一次）
mkdir -p ~/pv && cd ~/pv
curl -sSL -o NotoSerifTC-Bold.otf https://cdn.jsdelivr.net/gh/notofonts/noto-cjk@Serif2.003/Serif/SubsetOTF/TC/NotoSerifTC-Bold.otf
```

```bash
# 1) 下載音檔：voca.ro/<ID> 的實際 mp3 在 media1.vocaroo.com/mp3/<ID>
ID=13PT2HLTpBE0
curl -sSL -A "Mozilla/5.0" -e "https://vocaroo.com/" -o ep.mp3 "https://media1.vocaroo.com/mp3/$ID"
file ep.mp3        # 要看到 "MPEG ADTS, layer III"，不是 HTML
```

```bash
# 2) 先試 5～20 秒看版面
cd /home/user/yt-to-md/podcast-video
python3 podcast_to_video.py ~/pv/ep.srt ~/pv/ep.mp3 assets/cover.png ~/pv/NotoSerifTC-Bold.otf ~/pv/test.mp4 --ep "第 178 集" --start 120 --dur 20
```

```bash
# 3) 整集（跑在背景，約 25 分鐘/小時音檔）
python3 podcast_to_video.py ~/pv/ep.srt ~/pv/ep.mp3 assets/cover.png ~/pv/NotoSerifTC-Bold.otf out/停損王_EP178.mp4 --ep "第 178 集"
```

```bash
# 4) 驗收：長度要等於音檔；抽 25:00 一格看
ffprobe -v error -show_entries format=duration -of csv=p=0 out/停損王_EP178.mp4
ffmpeg -v error -y -ss 1500 -i out/停損王_EP178.mp4 -frames:v 1 ~/pv/frame.png
```

---

## 1. 影片規格

| 項目 | 數值 |
|---|---|
| 解析度 | 1920×1080 |
| fps | 30（固定，`--fps` 可改） |
| 容器 | MP4，`-movflags +faststart`（YouTube 可邊傳邊處理） |
| 視訊 | H.264 High profile，`libx264 -preset veryfast -crf 20`，`yuv420p` |
| 視訊實際位元率 | 約 **300 kbps**（畫面大部分靜止，CRF 自動壓很低；EP177 實測 298 kbps） |
| 音訊 | AAC-LC，**192 kbps**，取樣率沿用來源（Vocaroo 是 48 kHz 立體聲） |
| 總位元率 | 約 500 kbps；1 小時 ≈ 225 MB（EP176 59 分 = 218 MB，EP177 64 分 = 239 MB） |
| 長度 | 等於音檔長度（`-shortest`） |
| 檔名 | `停損王_EP{集數}.mp4`，例：`停損王_EP177.mp4` |

畫面是用 Python 逐格算出 RGB24，再從 stdin pipe 給 ffmpeg 編碼。完整指令見腳本的 `ff = subprocess.Popen(...)`。

---

## 2. 版面（座標原點在左上，單位 px）

**樣式是「卷軸式逐字稿」，不是單句字幕。** 畫面一次露出 5～6 句，換句時整段往上捲。

```
y=60   ┌封面┐ 停損王          ← 封面高 130，左緣 x=230
       │130 │ 第 177 集
y=190  └────┘
y=250  ─── 文字可見區上緣（上方 90px 淡入漸層）
y=400  ← 「目前這句」的頂端固定停在這裡
       ……後面幾句（淡灰）……
y=985  ─── 文字可見區下緣（往上 160px 淡出漸層）
y=1022            ▬▬▬▬▬▬▬▬▬ 0:25:00 / 1:03:46   ← 右緣 x=1690
```

| 項目 | 數值 |
|---|---|
| 背景 | 純色 `#F4EFE4`（RGB 244,239,228，米白紙色），沒有背景圖 |
| 文字左緣 `X0` | 230 |
| 文字寬 `TEXT_W` | 1460（右緣 1690）→ 左右邊距 230 |
| 每行字數 | 64px 字級下，中文字寬 64px → **每行最多 22 個中文字**；英文按實際字寬算（`font.getlength`），換行只看寬度 |
| 行高 `LH` | 94px |
| 句距 `GAP` | 30px（同一句換行用 94，句與句之間再多 30） |
| 目前句錨點 `ANCHOR` | y=400 |
| 可見區 `TOP`/`BOT` | 250～985 |
| 漸層 | 上緣 250→340 從 0 漸變到不透明；下緣 825→985 淡出到 0 |
| 捲動動畫 | 新句開始時花 **0.45 秒**捲到位，ease-out cubic：`1-(1-p)^3` |

**封面**：`assets/cover.png`（858×1072，RGBA，白底黑字書法「損王」，帶黑框），等比縮到**高 130px**（寬約 104px），貼在 (230, 60)。

---

## 3. 字型與顏色

| 項目 | 數值 |
|---|---|
| 字型 | **思源宋體繁中 Bold**（Noto Serif TC Bold），檔案 `NotoSerifTC-Bold.otf`，約 8.2 MB |
| 下載 | https://cdn.jsdelivr.net/gh/notofonts/noto-cjk@Serif2.003/Serif/SubsetOTF/TC/NotoSerifTC-Bold.otf |
| sha256 | `3ca2b3294ec84b795d0a45695e78e3612a44dce50f9fc776cd40206340a5768d` |
| 逐字稿字級 | 64px |
| 已講過＋正在講的句子 | 墨黑 `#1C1C1C`（28,28,28） |
| 還沒講到的句子 | 淡灰 `#A0998C`（160,153,140） |
| 描邊／陰影 | **沒有**，純色平塗，靠背景與漸層做層次 |
| 節目名「停損王」 | 46px，`#1C1C1C`，位置 (封面右緣+32, 82) |
| 集數「第 N 集」 | 32px，暗紅 `#A02828`（160,40,40），位置 (封面右緣+32, 145) |
| 時間文字 | 28px，`#787267`（120,114,103） |

**目前那句怎麼標示**：沒有另外加底色或放大。標示方式是「位置＋顏色」：目前這句的頂端固定在 y=400，它和它之前的句子都是墨黑，之後的句子是淡灰。黑灰分界就是目前講到的地方。

> 早期版本「講過的句子也變灰」，使用者要求改成講過的保持墨黑、只有還沒講的是灰（commit 74e94d1）。**不要改回去。**

---

## 4. 字幕來源與處理

**來源**：使用者自己用語音辨識產生、再人工校正的 SRT，檔名像 `Ep177_對不起想不到標題_校正版.srt`。**專有名詞、錯字使用者都已經校過，腳本一律原樣顯示，不要自行改字。**

**SRT 格式要求**
- 標準 SRT：序號、`HH:MM:SS,mmm --> HH:MM:SS,mmm`、文字，區塊之間空一行
- UTF-8（有沒有 BOM 都可以，用 `utf-8-sig` 讀）；CRLF 也可以，會先去掉 `\r`
- 一個 cue 有多行文字時，**直接黏在一起、中間不加空格**（例：`Claude` 換行 `Code` 會變成 `ClaudeCode`）。目前使用者的 SRT 每個 cue 都是單行，所以沒出過問題
- 原稿沒有標點，句子都很短（多半 1～4 秒）

**腳本裡的斷句／合併規則**（`units` 那段）
1. 連續兩個 cue 文字**完全相同**時，併成一個（語音辨識常重複），時間延長到後一個的結尾
2. 短句合併：同時滿足以下三個條件，就用全形逗號「，」接到前一句：
   - 前一句長度 < 16 字
   - 這句開始時間距離前一句結束 < 0.6 秒
   - 合併後總長 ≤ 34 字
3. 合併後的每個單位叫一「句」，**以它的開始時間決定什麼時候捲到它**。cue 的結束時間只在合併判斷時用到

**標點**：腳本只會在合併時插入「，」，不會加句號或其他標點。原稿裡的標點原樣保留。

**中英混排**：換行時以 regex `[A-Za-z0-9%.$'\-]+|\s+|.` 切詞，英文單字、數字、`14.8`、`33.9%`、`$` 不會被拆開；中文逐字切。行首空白會被去掉。

**專有名詞**：沒有字典，也不做替換。人名、股票代號、`NVIDIA`、`Claude Code`、`Neo Cloud` 等，SRT 寫什麼就顯示什麼。

---

## 5. 其他畫面元素

| 元素 | 有沒有 | 說明 |
|---|---|---|
| 片頭 | 沒有 | 第 0 秒就是正片，第一句直接顯示在錨點 |
| 片尾 | 沒有 | 音檔結束影片就結束 |
| 標題文字 | 有 | 左上角「停損王」＋「第 N 集」；`--title` 改節目名，`--ep` 改集數文字（格式「第 177 集」，數字前後各一個半形空白） |
| Logo | 有 | 就是封面圖 `assets/cover.png` |
| 進度條 | 有 | 右下角，寬 300px、高 6px、圓角 3；軌道 `#DED6C8`（222,214,200），已播放 `#A02828`；最少畫 6px。進度條右端在時間文字左邊 28px |
| 時間 | 有 | `目前 / 總長`，右對齊在 x=1690、垂直中心 y=1022。總長 ≥ 1 小時就用 `H:MM:SS`（含目前時間，例 `0:25:00 / 1:03:46`），否則用 `MM:SS` |
| 浮水印、章節標題、音波 | 沒有 | |

---

## 6. 工具、素材、檔案位置

**環境**：Linux、Python 3、`ffmpeg`/`ffprobe`、`pip install pillow numpy`。

| 東西 | 位置 |
|---|---|
| 轉檔腳本 | `podcast-video/podcast_to_video.py`（完整程式碼見文末附錄） |
| 簡易說明 | `podcast-video/README.md` |
| 封面 | `podcast-video/assets/cover.png`（使用者提供的書法「損王」） |
| 成品範例截圖 | `podcast-video/assets/sample_ep177_25m00s.png`（EP177 第 25:00） |
| 字型 | **不在 repo 裡**（8 MB），每次照上面網址下載 |
| 輸出 | `podcast-video/out/`，已列入 `.gitignore`，**不要 commit mp4** |
| 音檔 | 不存 repo；每集從 Vocaroo 下載到暫存資料夾 |

**參數**

| 參數 | 說明 |
|---|---|
| `srt audio cover font out` | 五個位置參數，依序是字幕、音檔、封面、字型、輸出 |
| `--title` | 節目名，預設「停損王」 |
| `--ep` | 集數文字，例「第 177 集」 |
| `--start` / `--dur` | 只輸出某一段（秒），試排版用 |
| `--fps` | 預設 30 |

**效能**：4 核心機器上，EP176（59 分）約 22 分鐘、EP177（64 分）約 27 分鐘，大約是音檔長度的 0.4 倍。轉檔過程每分鐘會在 stderr 印一行 `N min`。整集一定要放背景跑（Bash 的 `run_in_background`），不然會撞到前景 timeout。

---

## 7. 成品範例與常見的坑

**範例**：`assets/sample_ep177_25m00s.png`。EP176、EP177 的成品 mp4 已經交給使用者，沒有留在 repo。

![EP177 25:00](assets/sample_ep177_25m00s.png)

**常見的坑**
1. **Vocaroo 連結不是音檔**。`voca.ro/<ID>` 是網頁；mp3 在 `https://media1.vocaroo.com/mp3/<ID>`，要帶 `User-Agent` 和 `Referer: https://vocaroo.com/`。下載後用 `file` 確認是 MPEG，不是 HTML。
2. **封面要用 `assets/cover.png`**。使用者第一次沒給封面，我先做了紅底佔位圖，後來換成書法字。不要再用佔位圖。
3. **字型一定要支援繁中**。系統沒有 CJK 字型，PIL 會畫出方塊。
4. **長度驗收**：成品 duration 要等於音檔 duration（誤差 < 0.1 秒）。如果短很多，代表 ffmpeg 中途被殺掉了。
5. **重轉前先停舊的**。中途要換素材時，`pkill -f podcast_to_video.py` 之後也要 `pkill ffmpeg`，再刪掉半成品。
6. **SRT 多行 cue 會黏字**（見第 4 節）。如果哪天字幕變成多行 cue，英文會黏在一起，得改 `"".join(p[2:])` 那行。
7. **不要動校正版的字**。使用者已經人工校過，連口語贅字（「齁」「啦」）都是刻意留的。
8. **不要 commit 成品**。`out/` 已經 ignore；repo 的 stop hook 會要求 commit 未追蹤檔案，有新的暫存檔就放 scratchpad，不要放 repo。
9. **交付**：用 SendUserFile（`display: attach`）傳 mp4，說明長度、大小、檢查過哪一格。只抽看過幾格就照實說，不要說「全片已檢查」。
10. **同一集重做**：舊的 mp4 會被覆蓋。下一集開始前可以刪掉上一集的成品省空間（使用者會先下載）。
11. 想改顏色、字級、版面，全部都在腳本開頭的常數（`BG/INK/NEXT/FS/LH/GAP/X0/TEXT_W/ANCHOR/TOP/BOT`）。改之前先問使用者，目前這版是使用者確認過的。

---

## 附錄：`podcast_to_video.py` 完整程式碼

```python
"""捲軸式逐句字幕影片：講過和正在講的句子是墨黑色，還沒講到的淡灰，畫面一次露出一大段方便截圖。

用法：
  python3 podcast_to_video.py 字幕.srt 音檔.mp3 封面.png 字型.otf 輸出.mp4 --ep "第 173 集"
  # 先試 60 秒：加 --start 1395 --dur 60
"""
import re, sys, subprocess, argparse
import numpy as np
from PIL import Image, ImageDraw, ImageFont

ap = argparse.ArgumentParser()
ap.add_argument("srt"); ap.add_argument("audio"); ap.add_argument("cover"); ap.add_argument("font"); ap.add_argument("out")
ap.add_argument("--title", default="停損王"); ap.add_argument("--ep", default="")
ap.add_argument("--start", type=float, default=0); ap.add_argument("--dur", type=float, default=None)
ap.add_argument("--fps", type=int, default=30)
a = ap.parse_args()

W, H = 1920, 1080
BG = np.array([244, 239, 228], np.float32)
INK = np.array([28, 28, 28], np.float32)
NEXT = np.array([160, 153, 140], np.float32)   # 還沒講到的句子
FS, LH, GAP = 64, 94, 30          # 字級、行高、句與句之間距
X0, TEXT_W = 230, 1460
ANCHOR = 400                        # 目前句子頂端停在畫面的 y
TOP, BOT = 250, 985                # 文字可見範圍

# ---------- 讀字幕、合併成「句」 ----------
def ts(s):
    h, m, r = s.strip().split(":"); sec, ms = r.split(",")
    return int(h) * 3600 + int(m) * 60 + int(sec) + int(ms) / 1000
cues = []
for b in re.split(r"\n\s*\n", open(a.srt, encoding="utf-8-sig").read().replace("\r", "").strip()):
    p = b.split("\n")
    if len(p) >= 3 and "-->" in p[1]:
        s, e = p[1].split("-->"); t = "".join(p[2:]).strip()
        if cues and cues[-1][2] == t:          # 語音辨識重複的句子直接併掉
            cues[-1][1] = ts(e); continue
        cues.append([ts(s), ts(e), t])
units = []                                     # [start, text]
for s, e, t in cues:
    if units and len(units[-1][1]) < 16 and s - units[-1][2] < 0.6 and len(units[-1][1]) + len(t) <= 34:
        units[-1][1] += "，" + t; units[-1][2] = e
    else:
        units.append([s, t, e])

font = ImageFont.truetype(a.font, FS)
def wrap(t):
    toks = re.findall(r"[A-Za-z0-9%.$'\-]+|\s+|.", t)
    lines, cur = [], ""
    for tok in toks:
        if font.getlength(cur + tok) > TEXT_W and cur:
            lines.append(cur.rstrip()); cur = tok.lstrip()
        else:
            cur += tok
    lines.append(cur); return lines
ys, y = [], 0
for u in units:
    u.append(wrap(u[1])); ys.append(y); y += len(u[3]) * LH + GAP

cache = {}
def mask(i):                                   # 句子的 alpha 遮罩，用到才畫
    if i not in cache:
        if len(cache) > 80: cache.pop(next(iter(cache)))
        ls = units[i][3]; im = Image.new("L", (TEXT_W + 40, len(ls) * LH), 0); d = ImageDraw.Draw(im)
        for k, l in enumerate(ls): d.text((0, k * LH + (LH - FS) // 2 - 6), l, font=font, fill=255)
        cache[i] = np.asarray(im, np.float32)[..., None] / 255
    return cache[i]

# ---------- 底圖 ----------
bg = Image.new("RGB", (W, H), tuple(int(v) for v in BG)); d = ImageDraw.Draw(bg)
c = Image.open(a.cover).convert("RGB"); ch = 130; cw = round(c.width * ch / c.height)
bg.paste(c.resize((cw, ch), Image.LANCZOS), (X0, 60))
d.text((X0 + cw + 32, 82), a.title, font=ImageFont.truetype(a.font, 46), fill=(28, 28, 28))
d.text((X0 + cw + 32, 145), a.ep, font=ImageFont.truetype(a.font, 32), fill=(160, 40, 40))
base = np.asarray(bg, np.float32)
# 上下邊緣漸層淡出
fade = np.ones((H, 1, 1), np.float32)
for yy in range(H):
    if yy < TOP + 90: fade[yy] = max(0, (yy - TOP) / 90)
    if yy > BOT - 160: fade[yy] = min(fade[yy], max(0, (BOT - yy) / 160))

def ease(p): return 1 - (1 - p) ** 3
starts = np.array([u[0] for u in units])
total = float(subprocess.check_output(["ffprobe", "-v", "error", "-show_entries", "format=duration", "-of", "csv=p=0", a.audio]))
dur = a.dur or total - a.start
# ---------- 右下角進度條＋時間 ----------
f_time = ImageFont.truetype(a.font, 28)
def hms(x):
    x = int(x); h, m, s = x // 3600, x % 3600 // 60, x % 60
    return f"{h}:{m:02d}:{s:02d}" if h or total >= 3600 else f"{m:02d}:{s:02d}"
RIGHT, PY, BAR_W = X0 + TEXT_W, 1022, 300
TOTAL_TXT = hms(total)
def draw_progress(fr, t):
    im = Image.fromarray(fr.astype(np.uint8)); d = ImageDraw.Draw(im)
    txt = f"{hms(t)} / {TOTAL_TXT}"
    tw = f_time.getlength(txt); d.text((RIGHT, PY), txt, font=f_time, fill=(120, 114, 103), anchor="rm")
    bx1 = RIGHT - tw - 28; bx0 = bx1 - BAR_W
    d.rounded_rectangle((bx0, PY - 3, bx1, PY + 3), 3, fill=(222, 214, 200))
    d.rounded_rectangle((bx0, PY - 3, bx0 + max(6, BAR_W * t / total), PY + 3), 3, fill=(160, 40, 40))
    return np.asarray(im, np.float32)
N = int(dur * a.fps)
ff = subprocess.Popen(["ffmpeg", "-y", "-v", "error", "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", f"{W}x{H}", "-r", str(a.fps), "-i", "-",
    "-ss", str(a.start), "-t", str(dur), "-i", a.audio, "-map", "0:v", "-map", "1:a",
    "-c:v", "libx264", "-preset", "veryfast", "-crf", "20", "-pix_fmt", "yuv420p", "-c:a", "aac", "-b:a", "192k",
    "-shortest", "-movflags", "+faststart", a.out], stdin=subprocess.PIPE)
prev_key, prev_buf = None, None
for f in range(N):
    t = a.start + f / a.fps
    i = max(0, int(np.searchsorted(starts, t, side="right")) - 1)
    p = min(1.0, (t - units[i][0]) / 0.45) if i > 0 else 1.0
    scroll = ys[i - 1] + (ys[i] - ys[i - 1]) * ease(p) if i > 0 else ys[0]
    key = (i, round(scroll), int(t))
    if key != prev_key:
        fr = base.copy(); off = ANCHOR - scroll
        j = i
        while j > 0 and ys[j] + off > TOP - 200: j -= 1
        while j < len(units) and ys[j] + off < BOT:
            m = mask(j); top = int(round(ys[j] + off)); h = m.shape[0]
            y0, y1 = max(top, TOP), min(top + h, BOT)
            if y1 > y0:
                col = INK if j <= i else NEXT
                mm = m[y0 - top:y1 - top] * fade[y0:y1]
                reg = fr[y0:y1, X0:X0 + m.shape[1]]
                reg += (col - reg) * mm
            j += 1
        fr = draw_progress(fr, t)
        prev_buf = fr.astype(np.uint8).tobytes(); prev_key = key
    ff.stdin.write(prev_buf)
    if f % (a.fps * 60) == 0: print(f"{t/60:.0f} min", file=sys.stderr, flush=True)
ff.stdin.close(); ff.wait()
```
