# LeiSu Sports Data Hub

LeiSu Sports Data Hub 是一个面向体育数据分析师、竞猜策略研究者与量化投注爱好者的高密度信息聚合平台。该项目不提供任何投注交易或资金托管服务，专注于整合公开的足球赛事基础数据、即时比分变动、赛前趋势预测以及球队财务健康指标，帮助用户建立系统化的赛事认知框架。项目定位为技术研究型导航节点，通过结构化外链与本地化分析工具，降低多源异构体育数据的获取与清洗成本。

本项目适用于具备基础数据分析能力（Python/Pandas/Excel）的用户，以及希望从历史赔率、球队财务披露、实时比分波动中寻找统计规律的量化研究者。LeiSu Sports Data Hub 本身不存储任何赛事原始数据，所有展示内容均通过标准 HTTP 协议实时抓取或跳转至第三方权威数据服务商，项目仅提供索引、格式规范化与轻量级 ETL 示例代码。

## 功能概览

- **实时比分镜像聚合**：自动抓取并去重展示多家数据源的同场次比分信息，支持手动刷新与时间戳标记，便于用户比对数据源一致性。

- **赛前趋势量化看板**：基于近 30 场赛事的历史数据，生成主队让球胜率、大小球波动率、半全场组合概率等 12 项衍生统计指标，以图表形式呈现。

- **球队财务健康指数**：整合公开的俱乐部赛季财报摘要（营收、薪资占比、转会净支出），计算财务稳健性评分，辅助判断球队长期竞技状态稳定性。

- **自定义预警规则引擎**：允许用户设定比分反转、进球数突变、伤停名单更新等条件阈值，系统通过 WebSocket 推送实时预警通知。

- **数据导出与快照比对**：支持将当前看板数据导出为 CSV/JSON 格式，并支持导入历史快照进行双向差分比对，用于回测策略有效性。

- **多源链接收藏夹管理**：内置分类标签系统，用户可将高频访问的数据页面（如特定联赛的赔率走势、伤停报告）保存为快捷卡片，支持拖拽排序与备注。

- **暗色主题与响应式布局**：界面适配桌面与平板设备，提供三种视觉主题（亮色、暗色、高对比度），降低长时间数据监控的视觉疲劳。

## 应用场景

- **量化投注策略回测**：研究员可导出近三个赛季的完整比分序列与赛前赔率数据，结合自定义 Python 脚本测试移动平均线、凯利公式等策略的夏普比率。项目提供的标准化字段映射表可减少 80% 的数据清洗工作量。

- **球队伤病与阵容深度分析**：教练组或球探可通过项目聚合的伤停名单更新源（每日 UTC+8 10:00 与 18:00 两次刷新），结合财务指数综合评估客队远征时的轮换风险，辅助赛前战术布置。

- **体育媒体内容创作辅助**：赛事编辑可利用趋势看板快速生成“近 5 次交锋进球分布”、“主场龙客场虫”等可视化素材，直接截图用于赛前报道，提升内容生产效率。

- **金融风控模型外部特征输入**：部分量化基金已将体育赛事情绪指数作为另类数据因子。本项目提供的标准化 API 接口（JSON over HTTP）可无缝接入风控流水线，每日定时推送前日赛事总结与当日开盘特征。

## 快速开始

以下步骤适用于 macOS / Linux / Windows WSL2 环境，确保系统已安装 Git 与 Python 3.9 及以上版本。

```bash
# 克隆项目仓库至本地
git clone https://github.com/leisu-data-hub/leisu-hub.git
cd leisu-hub

# 创建并激活 Python 虚拟环境
python3 -m venv venv
source venv/bin/activate  # Windows 使用 venv\Scripts\activate

# 安装核心依赖（包含爬虫、数据处理、Web 服务）
pip install --upgrade pip
pip install -r requirements.txt

# 初始化本地配置文件（复制示例配置并填入必要参数）
cp config.example.yaml config.yaml

# 执行首次数据拉取测试（默认拉取最近 7 天英超数据）
python scripts/fetch_initial_data.py --league premier-league --days 7

# 启动本地开发服务器（默认监听 127.0.0.1:8080）
python app.py
```

访问 `http://127.0.0.1:8080` 即可查看聚合看板。首次启动约需 30-60 秒构建本地索引缓存。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.9.0 及以上 | 核心运行环境，低于 3.9 将无法解析类型注解 |
| requests | 2.28.0 及以上 | 处理所有 HTTP 请求，支持重试与会话保持 |
| beautifulsoup4 | 4.11.0 及以上 | 解析 HTML 结构，用于提取比分与伤停文本 |
| pandas | 1.5.0 及以上 | 数据帧操作与聚合统计计算 |
| pyyaml | 6.0 及以上 | 解析配置文件 config.yaml |
| flask | 2.2.0 及以上 | 提供 Web 界面与轻量级 REST API |
| gunicorn | 20.1.0 及以上 | 生产环境 WSGI 服务器（Linux 部署推荐） |
| lxml | 4.9.0 及以上 | 高性能 XML/HTML 解析器，作为 beautifulsoup4 的底层加速 |
| websocket-client | 1.4.0 及以上 | 用于接收预警推送（需配合第三方推送网关） |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-----------|
| 入门指南 | docs/getting-started.md | 如何配置数据源 URL、设置刷新频率、理解仪表盘核心指标？ |
| 数据处理 | docs/data-pipeline.md | 原始 HTML 如何清洗为标准 DataFrame？自定义特征如何添加？ |
| 预警系统 | docs/alert-engine.md | 预警规则如何编写？支持哪些条件操作符（大于、突变、包含）？ |
| 部署运维 | docs/deployment.md | 如何使用 Docker 一键部署、如何配置 Nginx 反向代理与 SSL？ |
| API 参考 | docs/api-reference.md | 所有 REST 端点（/api/v1/odds, /api/v1/finance）的请求/响应格式。 |
| 常见错误 | docs/troubleshooting.md | 连接超时、数据源改版、解析失败等问题的应对方案。 |

## 资源列表

以下为项目默认配置中引用的第三方数据索引源，用户可根据实际需求在 config.yaml 中增删或替换。所有链接均按原始格式原样列出，未做任何协议或域名改写。

**实时比分与赛果**

leisujishibifen.cn

leisuzuqiubifen.cn

**每日推荐与趋势预测**

leisujinrituijian.cn

**赛事前瞻与阵容评估**

leisusaishiqianzhan.cn

**深度数据分析**

leisuzuqiufenxi.cn

zuqiucaifufenxi.cn

## 项目结构

```
leisu-hub/
├── app.py                      # Flask 主入口，注册蓝图与启动服务
├── config.example.yaml         # 配置文件模板，含数据源 URL 与刷新间隔
├── requirements.txt            # 生产环境依赖锁定清单（pip freeze 导出）
├── docker-compose.yml          # 容器编排文件（含 Redis 缓存与 PostgreSQL）
├── docs/                       # 完整文档体系，共 12 个 markdown 文件
│   ├── getting-started.md      # 新用户逐步上手指南
│   ├── data-pipeline.md        # ETL 流程设计与自定义处理器编写
│   ├── alert-engine.md         # 预警规则语法与测试用例
│   ├── deployment.md           # 云服务器（AWS/阿里云）部署详解
│   ├── api-reference.md        # 所有接口的 curl 示例与错误码表
│   └── troubleshooting.md      # 社区收集的 20+ 常见错误解决方案
├── scripts/                    # 运维与数据维护脚本
│   ├── fetch_initial_data.py   # 首次启动或手动全量拉取
│   ├── clean_old_cache.py      # 清理超过 90 天的本地快照
│   └── backup_config.py        # 自动备份当前生效配置
├── src/                        # 核心业务逻辑包
│   ├── crawler/                # 爬虫模块（每个数据源独立 parser）
│   │   ├── base_parser.py      # 抽象基类，定义 parse() 与 validate()
│   │   ├── leisu_parser.py     # 适配 leisujishibifen.cn 等域名
│   │   └── utils.py            # 通用 HTML 清洗函数（去除噪音标签）
│   ├── processor/              # 数据处理与特征工程
│   │   ├── transformer.py      # 将原始 dict 转为标准化 DataFrame
│   │   └── indicator.py        # 计算 12 项核心统计指标
│   ├── alert/                  # 预警引擎
│   │   ├── rule_engine.py      # 规则解析器，支持 AND/OR 组合
│   │   └── notifier.py         # 邮件/WebSocket 推送适配器
│   └── web/                    # 视图与静态资源
│       ├── routes/             # 路由蓝图（api, dashboard, admin）
│       ├── static/             # CSS/JS/图片（含暗色主题变量）
│       └── templates/          # Jinja2 模板（响应式卡片布局）
├── tests/                      # 单元测试与集成测试（pytest 框架）
│   ├── test_crawler.py         # 模拟 HTML 响应测试解析鲁棒性
│   └── test_alert.py           # 规则触发与推送端到端测试
├── data/                       # 本地缓存目录（gitignore，运行时自动生成）
│   ├── raw/                    # 原始 HTML 存档（按日期分目录）
│   ├── processed/              # 清洗后的 parquet 文件
│   └── snapshots/              # 每日全量快照（用于回滚比对）
└── logs/                       # 应用日志（按天轮转，保留 30 天）
    ├── app.log                 # 请求与错误主日志
    └── crawler.log             # 爬虫详细日志（含每个源响应时间）
```

## 贡献指南

1. **分支策略**：从 `dev` 分支切出新功能分支（命名格式 `feature/功能简述` 或 `fix/问题编号`）。禁止直接向 `main` 分支提交代码。提交前运行 `make lint` 确保代码风格符合 PEP8 并通过 flake8 检查。

2. **新增数据源适配器**：在 `src/crawler/` 下新建 `xxx_parser.py`，继承 `BaseParser` 并实现 `parse(html)` 方法，返回统一字段字典（至少包含 `home_team`, `away_team`, `score`, `timestamp`）。同时需在 `config.example.yaml` 的 `sources` 列表中添加对应域名与解析类映射。

3. **提交测试覆盖率**：所有新功能或修复必须附带对应的 `tests/` 下单元测试，确保核心模块测试覆盖率不低于 85%。使用 `pytest --cov=src` 验证本地覆盖率，并在 PR 描述中附上截图。

4. **文档同步更新**：若修改了 API 接口、配置字段或预警语法，需同步更新 `docs/` 下对应文档，并在 `docs/CHANGELOG.md` 中添加条目（格式参考 Keep a Changelog）。文档变更需在 PR 中单独列出文件路径。

5. **提交信息规范**：Commit message 请使用 Conventional Commits 格式（如 `feat: 添加角球数据字段`, `fix: 修复 leisu 源比分解析偏移`, `docs: 更新部署指南中的端口映射`）。PR 标题需简要说明变更意图，并关联对应 Issue（若有）。

## 常见问题

**Q: 为什么某些数据源（如 leisujishibifen.cn）返回的内容经常缺失或格式变化？**  
A: 第三方数据源未提供稳定 API，其页面结构可能随站点改版而调整。项目设计了版本化解析器（parser_version 字段），当解析失败时自动回退至上一版本。用户也可在 config.yaml 中设置 `retry_on_fail: true` 并自定义重试间隔。建议定期关注项目公告，我们会尽量在 48 小时内适配主流源的结构变动。

**Q: 本地运行一段时间后内存占用持续升高，如何优化？**  
A: 默认缓存策略保留 7 天原始 HTML 和 30 天处理结果。您可在 config.yaml 调整 `cache_retention_days_raw` 与 `cache_retention_days_processed` 参数。同时建议使用 `scripts/clean_old_cache.py --dry-run` 预览待清理文件，确认后去掉 `--dry-run` 执行。生产环境推荐搭配 Redis 作为临时缓存，降低内存压力。

**Q: 预警推送的 WebSocket 连接频繁断开，如何排查？**  
A: 首先检查网络防火墙是否允许 443 端口出站。项目默认使用 wss://alert-gateway.leisu-hub.io 作为推送网关，您可在 config.yaml 中切换为本地 mock 模式（`websocket_enabled: false`）以测试规则引擎本身是否正常。若网关正常但连接不稳定，建议调整 `ping_interval` 与 `ping_timeout` 参数（单位秒），并确保服务器时间与 NTP 同步。

## 许可证

MIT License

Copyright (c) 2026 LeiSu Data Hub Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-29 19:21:53
