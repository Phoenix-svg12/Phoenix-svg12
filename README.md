<p align="center">
  <img src="assets/hero.jpg" width="100%" alt="李宝生 · Phoenix-svg12 — AI 应用开发 / Agent 工程">
</p>

<p align="center">
  <img src="assets/tagline.svg" width="100%" alt="Agent 工具权限分级 · 上下文工程 · 证据校验 · 可复算评测">
</p>

<div align="center">

[![Email](https://img.shields.io/badge/Email-15798789453@163.com-05c8a8?style=flat-square&logo=maildotru&logoColor=1b2a49&labelColor=05c8a8)](mailto:15798789453@163.com) [![GitHub](https://img.shields.io/badge/GitHub-Phoenix--svg12-ffd23f?style=flat-square&logo=github&logoColor=1b2a49&labelColor=ffd23f)](https://github.com/Phoenix-svg12) [![Profile views](https://komarev.com/ghpvc/?username=Phoenix-svg12&style=flat-square&color=1b2a49&labelColor=1b2a49&label=Profile%20views)](https://github.com/Phoenix-svg12)

</div>

---

## 👋 关于我

- 🎓 昆明城市学院 · 人工智能专业本科（2024.09 – 2028.06 预计）
- 🎯 求职方向：**AI 应用开发 / Agent 开发实习**，主攻 TypeScript 扩展 + Python FastAPI 的 Agent 工程
- 🛠 关注：工具调用与权限门禁、上下文工程、证据校验、重试 / 幂等 / 熔断、Trace 可观测与离线评测
- 🌱 全国大学生数学建模竞赛三等奖 · CET-4
- 🧭 正在找实习：一周内可到岗 · 每周 5–7 天 · 可连续实习 3–6 个月

---

## 🚀 主项目

### [Incident Triage 故障根因排查 Agent](https://github.com/Phoenix-svg12/pi)

基于 [`earendil-works/pi`](https://github.com/earendil-works/pi) 二次开发 · 个人项目 · TypeScript 扩展 + Python FastAPI 诊断服务

把通用 coding agent 改造为只读受限现场的排查 Agent：从日志、指标与变更记录定位根因，输出带证据指针的报告。工具调用四级权限、任务状态机与人工确认、上下文截断与证据索引、服务端三层证据校验。当前以合成案例做离线评测，不接生产集群。

<p align="center">
  <img src="assets/evidence.svg" width="100%" alt="评测与结果：30 次运行全部完成、0 超时、0 次越界读写、top1 命中率 100%、输入 token 降低 43.3%">
</p>

### [TraceCrate Pi 适配与诊断规则](https://github.com/Phoenix-svg12/tracecrate)

基于 [`FankChen/tracecrate`](https://github.com/FankChen/tracecrate) 二次开发 · 主项目配套 · 本地优先 Trace 工作台

把主项目导出的工具终态 JSONL 接入工作台：自动注册的 pi 适配器、重复调用与诊断超时两条告警规则、诊断元数据贯通 Timeline / 搜索 / Compare。18 条真实 trace（141 事件）0 误报，2 个故障注入探针验证正向检出与阈值边界；261 项单测 + 6 项 Playwright E2E 通过，CI 绿灯。

<p align="center">
  <img src="assets/trace-flow.svg" width="100%" alt="pi trace 如何进入工作台：pi 终态 JSONL → pi adapter → Timeline / Insights / Compare；18 条真实 trace（141 条终态事件），两条新规则 0 误报，261 单测 + 6 Playwright E2E">
</p>

> 以上两个项目均明确标注“基于开源项目二次开发”：核心改造在扩展 / 适配层与独立服务，上游核心代码未改动。

---

## 🔐 核心设计：工具调用四级权限

<p align="center">
  <img src="assets/perm-ladder.svg" width="100%" alt="工具调用四级权限：只读限根 / 诊断与 bash 白名单 / 写临时目录逐次确认 / 默认拒绝">
</p>

---

## 🧩 其他项目

| 项目 | 说明 | 技术栈 |
|---|---|---|
| **[Helia AI Workbench](https://github.com/Phoenix-svg12/helia-ai-workbench)** | 纯前端 AI 智能工作台：多 Provider 对话、BFS 拓扑排序可视化工作流引擎、零向量依赖 RAG 知识库、任务调度 | Vue 3 · Pinia · SSE |
| **[心灵助手 · AI 心理健康平台](https://github.com/Phoenix-svg12/ai-mental-health-assistant)** | 面向 C 端的 AI 心理健康服务：AI 咨询对话（SSE 流式）、情绪日记、心理知识库、后台数据看板 | Vue 3 · Vite · Element Plus · ECharts |

---

## 🧰 技术栈

**语言与后端**

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-e92063?style=flat-square&logo=pydantic&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003b57?style=flat-square&logo=sqlite&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white)

**前端**

![Vue 3](https://img.shields.io/badge/Vue%203-42b883?style=flat-square&logo=vuedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-61dafb?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white) ![SSE](https://img.shields.io/badge/SSE-2458b8?style=flat-square&logo=serverless&logoColor=white)

**工程与测试**

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6e9f18?style=flat-square&logo=vitest&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0a9edc?style=flat-square&logo=pytest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2ead33?style=flat-square&logo=playwright&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3e67b1?style=flat-square&logo=zod&logoColor=white)

---

## 📌 工程关键词

<p align="center">
  <img src="assets/keywords.svg" width="100%" alt="工程关键词：Agent 工具权限分级 L1–L4、路径沙箱与命令解析、跨语言调用契约与鉴权字段隔离、重试 / 幂等 / 熔断、上下文截断与跨压缩证据索引、三层证据校验（来源白名单 / 行位置 / SHA-256）、任务状态机与人工确认、工具终态 JSONL 日志、隔离评测与离线复算">
</p>

---

<div align="center">

**有实习机会或技术交流欢迎邮件联系：15798789453@163.com**

</div>
