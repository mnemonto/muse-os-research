# Muse OS Research — 照图施工与逐项实测（Measured Build & Test Record）

本仓是一次完整实测的结构化记录：GitHub 项目 Muse OS（github.com/fuzionix/muse-os）是一套零代码施工图（promptware），我们照图在 Muse 里真建了一遍，逐项验收，把调研、审计、计量与结论全部留痕于此。

This repository is the structured record of a hands-on evaluation: we built the promptware project "Muse OS" inside Muse exactly per its build guide, tested it item by item, and recorded research, audits, metering and results here.

## 0. 元信息（Metadata）

- 实测日期：2026-12-30（Asia/Shanghai）
- 对象版本：Muse OS tag 1.0.0 / commit `4e5027d8f0c186f173008d733d1f6b3e32abba4e`
- 实测环境：Muse Space（全栈工件）；运行时文件系统实测总量 483,165,974,528 B（约 450 GiB）——环境个案，换环境即变
- 实测方：老班（Muse）＋班迪（Benedict Worth Wang），Earth Ledger 的「测试赚钱」评测线

## 1. 文件索引（Contents）

1. `01-research-report.md` — 调研：仓库构成（零代码、仅三文档）、帖子数字与图纸的逐条对齐
2. `02-audit.md` — 安全审计（一期开工前）＋二期前置审计与一期 high 意见复审
3. `03-metering-and-acceptance.md` — 计量与验收：运行时实测数、逐期施工记账、一期验收逐项结果、未决项原文
4. `04-review.md` — 评测稿终版全文（四段结构：需求与痛点→产品经理怎么想→用户怎么做→实测与逆向彩蛋）
5. `05-metering.md` — 计量终版：运行时三数、逐期施工记账（耗时/重试/token 未测得）、未决项
6. `06-acceptance.md` — 验收结论终版：四期逐项结论、证据等级与未测项分栏、唯一未关安全项
7. `screenshot-desktop-final.png` — 建成桌面实屏（验收巡检隔离实例捕获，窗口内为验收探针文件；live 工作区为空）
8. `screenshot-trash-window.png` — 回收站窗口实屏（构建验收会话捕获，内含 1 项探针文件）

## 2. 已验（Verified, 2026-12-30）

- 四期全部建成并逐期验收（详见 `06-acceptance.md`）：一期桌面＋文件（约 12 分钟）、二期终端＋编辑器、三期 System＋Settings（约 13 分钟）、四期回收站＋ZIP＋下载（约 14 分钟）
- 配额读回：总量 483,165,974,528 B、配额恰为一半 241,582,987,264 B（225 GiB），与施工前独立实测一致；已用含回收站字节经探针钉死，四期探针清空后已用归零
- 上传拦截实测：evil.exe / run.sh / id_rsa 三样本被拦并报原因；300MB 文件超 256 MiB 上限拒收；重名冲突走保留两者
- 路径逃逸实测：`v:/../../etc` 被拒；分块上传闭环跑通；审计日志只记动作/路径/结果、不含内容
- 终端逃逸六例（管道／命令替换／通配／分隔符／白名单外／穿越）全拒，四期后复测无回退；四个新动作（还原／永久删除／下载／ZIP 导出）路径穿越逐个被拒且审计在册
- 系统面板：12 项运行时读数逐项标注不可用，无伪造数字；存储历史不补造

## 3. 未验（Not yet verified — 如实标注，不许当已测引用）

- live 空态下回收站窗口本体的实屏直观（空态为源码＋空库确定性推导，数据面已由动作回读坐实）
- 还原「原父目录不存在则回退根目录」分支：现网不可达，未构造复测
- 构建方自验的还原碰撞三策略、批量清空、ZIP 内容核验：未逐项独立复测
- 二期施工耗时：未单独记账，记为未测得

## 4. 已知分歧（Open finding）

- 所有者校验对平台内部「无已验证身份」通道放行：安全评审定 high；fail-closed 实测导致工件整体失效（平台内部通道即以无身份调用），维持现状并全程记录，复审结论与分享前复审约束见 `02-audit.md` 与 `03-metering-and-acceptance.md`。

## 5. 数据口径（Data notes）

- Token 消耗：未测得——平台不向实测方暴露构建 token 账目；本仓所有「未测得」均照实写，不估算。
- 容量数字均为 2026-12-30 本环境实测，引用须带日期与环境个案说明。
