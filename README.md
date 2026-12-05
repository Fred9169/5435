# 平面环境分析 (Eight Mansions Floorplan)

一个单文件、零依赖的户型平面环境分析网页工具。上传户型图 → 标定正北 → 标注门/卧室/灶/厕 → 自动生成九宫方位叠加与定性优缺点报告。

内部采用八宅派「门上起伏位 + 大游年九星」算法，但对外呈中性表述（宜居方 / 不宜方），不含「风水」品牌字样。

## 功能

- 上传本地平面图，纯前端处理，图片不上传服务器
- 拖拽指北盘标定朝向，九宫格 3×3 自动均分（可拖拽缩放对齐）
- 门上起伏位定宅卦，大游年九星自动落宫上色
- 灶 / 厕 / 卧房宜忌断语 + 多宫组合推演（deduceCombo），只列优缺点不打分
- 导出叠加图 PNG、分析报告 TXT、灶厕宜忌图 PNG

## 作为 Agent Skill 使用

本目录即一个标准 skill 包，同时兼容 **WorkBuddy** 与 **Codex CLI / Codex App**：

- `SKILL.md` — 技能指令与元数据（name / description）
- `assets/fengshui-floorplan.html` — 完整单文件网页模板，复制即用
- `references/algorithm.md` — 算法与数据表参考（改代码前必读）
- `agents/openai.yaml` — Codex UI 元数据（显示名、短描述、品牌色）

安装方式：把整个 `eight-mansions-floorplan/` 目录放到

- WorkBuddy：`~/.workbuddy/skills/eight-mansions-floorplan/`
- Codex：`~/.codex/skills/eight-mansions-floorplan/`

然后说「生成一个平面环境分析网页」即可触发；Codex 中也可显式用 `$eight-mansions-floorplan`。

## 直接使用网页

用浏览器打开 `assets/fengshui-floorplan.html` 即可，无需安装、无需联网。

## 目录结构

```
eight-mansions-floorplan/
├── SKILL.md
├── README.md
├── agents/openai.yaml
├── assets/fengshui-floorplan.html
└── references/algorithm.md
```

## License

MIT
