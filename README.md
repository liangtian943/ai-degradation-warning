<div align="center">

# AI 降智预警器

**上下文越长，AI 越容易忘要求、重复犯错、前后矛盾。**
**给当前对话打个分，判断该继续、该总结，还是该开新对话交接。**

AI Degradation Warning — score your conversation, hand off before it degrades.

`纯本地计算` · `单文件 HTML` · `零依赖` · `MIT`

**在线预览 / Live demo：**（部署 GitHub Pages 后填入链接 / link to be added after enabling GitHub Pages）

</div>

---

| 评分 | 交接 | 历史 | 数据 |
| :---: | :---: | :---: | :---: |
| 百分制仪表盘 | 一键复制备忘录 | 趋势折线对比 | 纯本地运行 |
| 占用 50 + 异常 30 + 混杂 20 | 目标 / 决定 / 未完成 / 约束 | 与上次变化一目了然 | 不联网、不上传 |

> The longer the context, the more an AI tends to "degrade": forgetting instructions, repeating mistakes, contradicting itself. Score your current conversation, decide whether to continue, summarize, or hand off to a fresh chat — and keep a history to see whether the score is rising or falling.

## 功能 / Features

| 1 · 降智评分仪表盘 | 2 · 无损交接备忘录 | 3 · 历史记录对比 |
| :--- | :--- | :--- |
| 百分制：上下文占用 50 分 + 异常表现 30 分 + 话题混杂 20 分 | 一键按当前评分生成备忘录并复制到剪贴板 | 点「保存本次评估到历史」，每次评估存入 localStorage |
| 占用超过 70% 后权重陡增，长对话后半段翻车概率不是线性涨的 | 含风险分、等级、三项数值与建议动作 | 趋势折线按时间排列，最新一条高亮标注 |
| 半圆仪表盘 + 指针动画，五档等级与对应建议 | 附新对话先复述的四件事，复制失败可长按手动复制 | 每条标注与上次的变化，可删单条、可清空全部 |

- 三项分项分一目了然，滑杆状态保存在本机，刷新不丢
- 历史最多保留最近 100 条，悬停趋势数据点可看时间与分数
- 清空全部历史前有确认，不会误删

## 项目卡片 / Project Card

| 项目 | 说明 |
| :--- | :--- |
| 类型 | 单文件网页小工具（`index.html`） |
| 运行方式 | 浏览器直接打开，无需安装、无需联网 |
| 技术栈 | 原生 HTML / CSS / JavaScript，零依赖 |
| 数据 | 全部本地计算；滑杆与历史只存本机 localStorage |
| 适配 | 桌面与手机浏览器，界面已做移动端适配 |
| 许可 | MIT |

## 使用方法 / Usage

任选其一：

1. **直接打开**：下载 `index.html`，用任意浏览器打开即可
2. **在线使用**：访问上方在线预览链接（GitHub Pages）
3. **手机使用**：把文件发到手机，用浏览器打开

## 技术说明 / Tech Notes

- SVG 半圆仪表盘 + CSS 动画指针；SVG 趋势折线为手写绘制，无图表库
- 评分公式：占用分 `min(50, 占用/2 + max(0, 占用-70)×0.5)` + 异常分 `异常×3` + 混杂分 `混杂×2`，总分封顶 100
- localStorage 持久化滑杆状态与评估历史

## 为什么做这个 / Why

长对话用着用着，AI 就开始忘事、串话、重复犯错——这不是错觉，是上下文负担的必然结果。
把「感觉它变笨了」变成一个能算的分数，再把每次评估存成趋势：分数一路涨，就该总结或交接；
交接后分数掉下来，说明新对话确实清醒了。下次真遇到降智，你会知道该在什么时候动手。

## 声明 / Disclaimer

评分是自定义风险参考，不是任何模型的官方智力指标。

## License

MIT
