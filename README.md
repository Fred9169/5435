# 平面环境分析

> 上传户型平面图，自动生成九宫方位与居住建议。单文件、零依赖、可离线运行。

## 直接使用网站

**[点击这里在线体验](https://yeelife-1440583688.cos.ap-beijing.myqcloud.com/8zhai/index.html)**

或者用浏览器打开本仓库的 [`assets/fengshui-floorplan.html`](assets/fengshui-floorplan.html)（GitHub 会显示源码，下载后双击即可打开）。

### 使用流程

1. 上传一张户型平面图
2. 拖动指北盘标定正北
3. 调整九宫框，使其贴合户型
4. 依次标注大门、卧室、灶台、厕所
5. 点击「生成环境分析报告」

图片只在你的浏览器本地处理，不会上传到任何服务器。

## 网站能做什么

- **九宫方位叠加**：在户型图上直接标出各方位的宜居 / 不宜区域
- **房间建议**：分别判断卧室、灶台、厕所的位置是否合适
- **优缺点报告**：只列优点与隐患，不打分
- **多宫组合分析**：检查门厕相对、灶卧相邻等组合问题
- **一键导出**：保存为 PNG 图片或 TXT 文本

## 作为 AI Skill 使用

这是一个同时兼容 **WorkBuddy** 和 **Codex** 的标准 skill。让 AI 助手根据你的需求生成这个网站，或在模板基础上定制。

把整个目录安装到：

| 平台 | 安装位置 |
|---|---|
| WorkBuddy | `~/.workbuddy/skills/eight-mansions-floorplan/` |
| Codex | `~/.codex/skills/eight-mansions-floorplan/` |

然后对 AI 说「生成一个平面环境分析网页」即可。Codex 中也可以显式输入 `$eight-mansions-floorplan`。

## 文件说明（给开发者）

| 文件 | 用途 |
|---|---|
| `SKILL.md` | AI 技能指令与触发规则 |
| `assets/fengshui-floorplan.html` | 网站本体，单文件、复制即用 |
| `references/algorithm.md` | 算法与数据表参考 |
| `agents/openai.yaml` | Codex 界面显示信息 |

如果你只想使用网站，看本文前半部分即可；只有想安装到 AI 或二次开发时，才需要关注这些文件。

## License

MIT
