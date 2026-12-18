# renegade-ai-Updater — Project CLAUDE.md

## 架构
- **news_radar.py** — 新闻雷达（RSS + NewsAPI + AI HOT 等）；日报由 WorkBuddy 以 --no-llm 模式驱动（见 AUTOMATION.md）
- **academic_radar.py** — 学术雷达（arXiv + Semantic Scholar），GitHub Actions 每周一 11:00 运行
- **radar_index_generator.py** — 生成 docs/index.html 归档主页（调用下方两个子生成器）
- **generate_news_index.py** — 生成 docs/news/index.html 新闻列表页
- **generate_academic_index.py** — 生成 docs/academic/index.html 学术列表页
- **card_utils.py** — 共享卡片提取工具（lxml 优先 + 正则降级），供上述三个生成器共用
- **news_md_to_html.py** — 将新闻 Markdown 报告转换为 HTML
- **academic_md_to_html.py** — 将学术 Markdown 报告转换为 HTML
- **config.py** — 集中配置：模型选择、RSS 源列表、约 126 个英文概念词（密钥在 .env，不入库）
- **logger.py** — 日志系统（控制台 + 文件）
- **cache.py** — 缓存管理（论文缓存、搜索缓存、草稿缓存）
- **news_sources.py** — 资讯源聚合（NewsAPI + RSS 解析）
- **notify/** — 通知子系统（钉钉 + Telegram），通过 `python -m notify --type news|papers` 调用
- **scripts/daily_update.sh** — 本地手动脚本（2026-12-18 起默认停用，见调度说明）
- **.github/workflows/daily-radar.yml** — 新闻雷达手动 fallback（定时已停用）
- **.github/workflows/academic-weekly.yml** — 学术雷达每周一 11:00
- **AUTOMATION.md** — WorkBuddy 每日新闻雷达 v2 提示词（唯一日报口径，书 v5.9）

## 常用命令
```bash
# 手动运行新闻雷达
python3 news_radar.py

# 手动运行学术雷达
python3 academic_radar.py

# 重新生成归档主页（会自动调用 generate_news_index.py 和 generate_academic_index.py）
python3 radar_index_generator.py

# 单独生成列表页
python3 generate_news_index.py
python3 generate_academic_index.py

# 本地手动运行（默认停用；先确认 WorkBuddy 当日未运行）
RADAR_LOCAL_ENABLE=1 bash scripts/daily_update.sh

# 发送通知
python -m notify --type news
python -m notify --type papers
```

## 路径说明
- 输出写入 docs/news/ 和 docs/academic/
- config.py 中的路径已处理为绝对路径（BASE_DIR = Path(__file__).parent），可在任意目录下运行
- .env 文件包含 API 密钥，不在 git 中追踪
- 缓存在 paper_cache.json、cache/、docs/*/cache.json；其中 docs/news/news_cache.json 有意追踪入库（分析已随报告公开，便于跨机去重）

## AI 模型配置
- 日报分析：WorkBuddy 内置模型（--no-llm 采集 + 内置模型逐条分析，框架见 AUTOMATION.md）
- 手动 fallback（news_radar.py 直跑）：config.py 中 ANALYSIS_MODELS 三模型并行取均值
- COT 提示可切换：config.py 中 ENABLE_COT_PROMPT

## 调度说明（2026-12-18 方案B）
- **新闻日报唯一生产者：WorkBuddy**，按 AUTOMATION.md 的 v3 静默抓取提示词运行（每日存档、只报一级材料，候选周一由每周扫描过四道门）
- **GitHub Actions 新闻定时：已停用**，daily-radar.yml 仅手动触发作 fallback
- **launchd 本地日报：已停用**，plist 带 Disabled，daily_update.sh 默认退出
- **学术雷达：GitHub Actions 每周一 11:00**（academic-weekly.yml），与新闻日报分工不重叠
- 禁止多路并行写同一批产物：MD5 缓存只防重复分析，不防 git 历史与报告文件竞态
- 禁止 force push、禁止删 git 锁文件；push 被拒时 fetch + rebase 后重试一次，仍失败报错停下

## 已弃用文件
- `dingtalk.py` / `notify_dingtalk.py` → 已迁移至 `notify/` 包，可删除
