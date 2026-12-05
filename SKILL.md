---
name: eight-mansions-floorplan
description: "Generate a single-file, zero-dependency 平面环境分析 (floor-plan environmental analysis) web app from a bundled HTML template. Uses the Eight Mansions (八宅) 门上起伏位 + 大游年 nine-star algorithm with neutral wording (宜居方/不宜方, no 风水 branding). Use when the user asks to build, generate, scaffold, or explain a 平面环境分析 / 户型方位格局 / 九宫叠加 web tool, or wants a self-contained HTML page that overlays a house plan with a nine-palace grid, marks rooms (door/bedroom/stove/toilet), and produces qualitative pros/cons plus multi-palace combination reasoning (deduceCombo) without numeric scores."
agent_created: true
version: "1.0.0"
license: MIT
---

# 平面环境分析 (Web 生成器 · 基于八宅门上起伏位算法)

## Overview

生成单文件、零依赖的平面环境分析网页（纯 HTML + Canvas + 原生 JS，无构建步骤、无外部库）。
模板已内置完整的八宅算法与交互，复制到目标目录即可直接打开使用；如需定制（配色、文案、增删字段），
先读 `references/algorithm.md` 理解口径再改，避免破坏大游年表与门上起伏位逻辑。

## When to use

- 用户要「做一个平面环境分析网页 / 方位格局分析工具 / 生成 index.html」。
- 用户要在已有网页里加入九宫叠加、门上起伏位计算、灶厕宜忌、优缺点报告或组合推演。
- 用户问八宅算法细节、想改报告口径、想换配色/文案/字段。

## Quick Start（生成网页）

1. 确定输出路径，例如 `<目标目录>/index.html`。
2. 复制模板到目标路径：
   - 资源位置：`assets/fengshui-floorplan.html`
   - 用文件复制（不要重写整个文件，以免引入偏差）；复制后即为可用成品。
3. 在浏览器打开验证：上传一张平面图 → 标定正北 → 调整九宫框 → 点「大门」再点图上大门 → 继续标卧室/灶/厕 → 「生成环境分析报告」。
4. 若用户只要算法片段（非整页），从模板抽取 `<script>` 内对应函数（见 `references/algorithm.md` 第五节 deduceCombo、第四节量化函数）。

## Core capabilities

### 1. 九宫叠加与门上起伏位
- 第一个标定的大门 = 伏位起点 = 宅卦 `zhaiGua`；九星由宅卦向八方飞布（`YOUNIAN_TABLE`）。
- 中心格为「中宫」，中性，不计入评分、不参与组合严重性判断。
- 方位量化：格心相对九宫框中心 `atan2(dx,-dy) - northAngle` → 八卦（`angleToGua`）。

### 2. 房间宜忌（灶/厕/卧）
- 灶宜吉方（生气/延年/天医），伏位平稳可用，凶方与中宫忌。
- 厕宜四凶方（以污化煞），吉方/伏位/中宫忌。
- 卧室宜吉方，凶方/中宫忌；主卧压凶方影响更重。
- 单点诊断 `pointDiag(key,g)` 返回 `{good, star, kind, tip}`，tip 即「会出现的具体问题」断语。

### 3. 定性优缺点报告（不打分）
- `buildProsCons()` 汇总单点房间宜忌 + `deduceCombo()` 组合推演，分「优点 / 缺点与隐患（含会出现的问题）」两栏。
- 九宫参考表去掉评分/权重列，仅列方位·九星·吉凶·功能建议。

### 4. 多宫组合推演（deduceCombo，格局层）
- 规则：C1 卧室尽凶 / C2 宜居方尽污 / A 对宫相冲 / E2 门厕相对 / E3 门灶相邻 / B1 污气外溢 / B2 火(秽)气扰卧 / F 正向格局（优）。
- **吉方闲置按中性不报**（不强求占满）。
- 详见 `references/algorithm.md` 第五节。

### 5. 导出
- 叠加图 PNG、分析报告 TXT（优缺点 + 九宫参考）、灶厕宜忌图 PNG（弹窗，绿=宜/红=忌/橙=可）。

## Customization guidelines

- **改算法口径**：只改 `references/algorithm.md` 与模板内对应常量/函数；保持 `YOUNIAN_TABLE`、伏位属吉（`JI_XING` 含伏位）、灶宜吉方口径不变，否则会与小程序端（`八宅风水小程序/`）结果不一致。
- **改文案/配色**：CSS 变量在 `<style>:root`；报告文案在 `renderReport`/`buildProsCons`；宜忌图在 `generateAdviceImage`。
- **新增标记类型**：在 `marks`、`markMode`、标点按钮、`drawMarks`、`pointDiag` 四处同步加，并在 `deduceCombo` 的 `add(...)` 收集里补类型。
- **保持单文件零依赖**：勿引入外部 CDN/框架；所有逻辑在 `<script>` 内。

## Resources

### assets/
- `fengshui-floorplan.html` — 完整可用的单文件 Web 应用模板，复制即用。

### references/
- `algorithm.md` — 八宅算法与数据表参考（YOUNIAN_TABLE、九星吉凶、WEIGHTS、ROOM_PROBLEM、deduceCombo 规则、方位量化公式），改代码前必读。
