# Webwright 研究與個人使用指南

> 個人研究筆記 — 整理 Microsoft Research 於 2026 年 5 月發布的 Webwright,做為日後本機安裝與使用的參考。

## 2026-12-22 更新：CUAWright 相容性

Microsoft 於 2026-10-03 將 Webwright 更名為 [CUAWright](https://github.com/microsoft/CUAWright)，瀏覽器功能仍可用，舊的 `webwright` CLI 與 Python import 仍有相容性支援。本文其餘章節保留 2026 年 5 月的研究背景與當時的 benchmark 數字。

現在新安裝可由上游的 [Browser Quick Start](https://github.com/microsoft/CUAWright/blob/35dbcf389ce2d9a77eb22f539c79a1274ea53559/README.md#-browser-quick-start) 開始。建立 virtual environment 後，安裝方式仍為 `pip install -e .` 和 `playwright install chromium`。最新文件的瀏覽器執行入口為 `python -m cuawright.webwright.run.cli main`，其後接 `-c`、`-t`、`--start-url`、`--task-id` 與 `-o` 等參數。本文第七節已更新為上述 CLI。

此更新已核對上游 README（commit `35dbcf389ce2d9a77eb22f539c79a1274ea53559`）；已在 Windows 的獨立 Python 3.12.16 virtual environment 執行 `pip install -e .`、`playwright install chromium`、CLI `main --help`、`pip check`，並成功以 Headless Chromium 開啟本地測試頁面。未執行需要 API key 或付費模型的完整任務。

## 一、什麼是 Webwright?

**Webwright** 是 Microsoft Research 開源的 **terminal-native web agent framework**。

核心理念:**把 agent 跟 browser 解耦** — agent 不再每一步預測一個瀏覽器動作,而是在 terminal loop 中 **撰寫並執行 Playwright Python 程式碼** 來操作瀏覽器。Browser 是 agent 可以隨時啟動、檢查、丟棄的「工作區」,真正持久的產出是 **程式碼與 log**。

- 授權: MIT
- 語言: Python 3.10+
- 瀏覽器: Chromium(Playwright)
- Repo: https://github.com/microsoft/CUAWright

## 二、架構(極簡四件套,約 1300 行)

| 元件 | 行數 | 角色 |
| --- | --- | --- |
| Agent Loop | ~450 | observe → predict code → execute 循環 |
| Playwright Environment | ~570 | 瀏覽器 workspace 管理 |
| CLI | ~150 | 任務進入點 |
| Model Backends | ~150–200 each | OpenAI / Anthropic / OpenRouter |

沒有 multi-agent orchestration、沒有複雜 planning hierarchy — 單一 agent loop 為主。

## 三、Benchmark 表現

| Benchmark | 任務數 | GPT-5.4 | Claude Opus |
| --- | --- | --- | --- |
| Online-Mind2Web | 300 | 86.7% | 84.7% |
| Odysseys(long-horizon) | 200 | 60.1% | — |

Odysseys 60.1% 較 base GPT-5.4 的 33.5% 提升 **26.6 點**,較 prior SOTA 提升 **15.6 點**。

## 四、系統需求

- Python 3.10 或以上
- 能跑 Chromium 的作業系統(macOS / Linux / Windows)
- 任一 LLM provider 的 API key:
  - `OPENAI_API_KEY`(OpenAI)
  - `ANTHROPIC_API_KEY`(Anthropic)
  - 或 OpenRouter token

## 五、安裝步驟(本機)

```bash
git clone https://github.com/microsoft/CUAWright.git
cd CUAWright

# 建立虛擬環境
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# 安裝 Webwright(editable)+ Chromium
pip install -e .
playwright install chromium
```

依賴會自動帶入 `httpx`、`pydantic`、`typer`、`playwright` 等。

## 六、配置 API key

```bash
export OPENAI_API_KEY=sk-...
# 或
export ANTHROPIC_API_KEY=sk-ant-...
```

Repo 內附對應的 config 檔:
- `model_openai.yaml`
- `model_claude.yaml`

可疊加 `base.yaml`(共用設定)+ 選一個 model config。

## 七、跑第一個任務

```bash
python -m cuawright.webwright.run.cli main \
    -c base.yaml -c model_claude.yaml \
    -t "Search for flights from SEA to JFK on 2026-08-15 to 2026-08-20" \
    --start-url https://www.google.com/flights \
    --task-id demo_first \
    -o outputs/default
```

### Flag 說明

| Flag | 用途 |
| --- | --- |
| `-c` | Config 檔(可堆疊,通常 base + model 各一) |
| `-t` | 任務指令(自然語言) |
| `--start-url` | Agent 啟動的初始頁面 |
| `--task-id` | 輸出資料夾名稱(在 `-o` 之下) |
| `-o` | 輸出根目錄(會收 log、screenshots、產生的 Playwright code) |

執行完到 `outputs/default/demo_first/` 看 agent 寫出來的程式碼與 trajectory。

## 八、個人使用情境

### 1. 重複性 web 操作自動化
- 每週/每日從某 dashboard 擷取數據後存 CSV
- 整理多個 GitHub Release notes 成週報
- 批次填寫表單、提交申請

### 2. 長 horizon 研究任務
- 跨多頁面 + 多步驟的資料蒐集(屬 Odysseys 類型,Webwright 強項)
- 比價、訂位、調研競品功能矩陣

### 3. 學習 minimal agent loop 設計
- 全 codebase 約 **1300 行**,適合精讀
- 重點看 Agent Loop 怎麼把「LLM 寫 code → 執行 → 看結果 → 再寫」串成一個收斂的迴圈
- 對比一下 ReAct / function-calling agent 的差異

## 九、使用心得 / 注意事項(預先整理)

- **持久產出是程式而非 session**:跑完一次的價值在於拿到一段可重用的 Playwright 程式碼,下次相同任務可以直接跑程式不再 call LLM
- **長任務成本**:Odysseys 等級的任務 LLM token 用量會偏高,建議先在便宜的 model(Claude Haiku / GPT-mini 類)上 dry run
- **網站防爬**:Cloudflare、Google reCAPTCHA 等仍會擋,跟一般 Playwright 自動化相同的反爬問題都會遇到
- **Headless vs headed**:debug 時打開 headed mode,正式跑再切 headless

## 十、故障排除 / FAQ

### 1. `playwright install chromium` 失敗 / 缺 system dependencies

```bash
# Linux(Ubuntu/Debian)— 缺 libnss3、libatk-bridge 等
sudo playwright install-deps chromium

# macOS — 通常一次成功;若失敗
xcode-select --install

# Windows — 以系統管理員身分執行 terminal 再重試
```

### 2. 429 / API rate limit

- Dry run 先切便宜 model(Claude Haiku、GPT-mini 系列)壓低 token 用量
- LLM SDK 內建 exponential backoff retry;遇到持續 429 申請更高 tier
- 任務拆細,單次 trajectory 不要超過 100 步

### 3. Proxy / corporate firewall

```bash
export HTTPS_PROXY=http://proxy.example.com:8080
export HTTP_PROXY=http://proxy.example.com:8080
```

Playwright 走 proxy 需要在 launch options 額外加參數(寫在 `base.yaml` 的 launch_args 內):

```yaml
launch_args:
  - "--proxy-server=http://proxy.example.com:8080"
```

### 4. reCAPTCHA / Cloudflare 擋下

Webwright 本身**不繞過**人機驗證。實務做法:

- 切 **headed mode**,人工過完驗證再讓 agent 接手
- 用 user data dir 重用 cookie / session,避免每次重新驗證
- 進階:在產出的 Playwright code 上接 [`playwright-extra`](https://github.com/berstend/puppeteer-extra/tree/master/packages/playwright-extra) + stealth plugin

### 5. Headed vs headless 切換

在 model / environment config 設:

```yaml
headless: false   # debug 時打開瀏覽器看 agent 在幹嘛
# headless: true  # 正式批次跑切回 true
```

### 6. 任務跑很久 / 卡死

到 `outputs/<task-id>/` 看 trajectory log,通常 agent 卡在某頁不知如何操作。解法:

- 把 task description 拆細(分階段給)
- `--start-url` 直接給更具體的 landing page,跳過導航
- 改 prompt 加 hint(例如「按右上角的 Search 按鈕」)

### 7. 產出的 Playwright code 想脫離 LLM 重跑

```bash
cd outputs/<task-id>
python <generated-script>.py
```

跑成功後可以納入 cron / GitHub Actions,完全不再 call LLM,長期成本歸零。

### 8. 多任務並行

```bash
# Terminal A
python -m cuawright.webwright.run.cli main ... --task-id taskA -o outputs/parallel &

# Terminal B
python -m cuawright.webwright.run.cli main ... --task-id taskB -o outputs/parallel &
```

注意整體 API rate limit;CPU / RAM 隨 Chromium 實例數線性上升。

## 十一、後續可探索方向

- [ ] 把跑出來的 Playwright 程式 cron 化(脫離 LLM,純自動化)
- [ ] 自訂 model backend(例如接本機 Ollama)
- [ ] 寫一兩個自己常用的 task config 模板存起來
- [ ] 對照 OpenAI Operator / Anthropic Computer Use 的差異

## 參考來源

- GitHub: <https://github.com/microsoft/CUAWright>
- 官方介紹頁: <https://microsoft.github.io/CUAWright/>
- Microsoft Research 文章: <https://www.microsoft.com/en-us/research/articles/webwright-a-terminal-is-all-you-need-for-web-agents/>
- MarkTechPost 報導: <https://www.marktechpost.com/2026/05/24/microsoft-research-releases-webwright-a-terminal-native-web-agent-framework-that-scores-60-1-on-odysseys-up-from-base-gpt-5-4s-33-5/>
- WinBuzzer 報導: <https://winbuzzer.com/2026/05/25/microsoft-webwright-turns-web-agents-into-reusable-code-xcxwbn/>
