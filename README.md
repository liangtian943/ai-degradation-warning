# AI 降智预警器 · AI Degradation Warning

> 上下文越长，AI 越容易「降智」：忘要求、重复犯错、前后矛盾。这个工具先给你的对话打个分，再让你下场玩一局——你的决策决定它会不会翻车。
>
> The longer the context, the more an AI tends to "degrade": forgetting instructions, repeating mistakes, contradicting itself. Score your conversation first, then play a round where your decisions decide whether it crashes.

**在线预览 / Live demo:** （部署 GitHub Pages 后填入链接 / link to be added after enabling GitHub Pages）

![纯本地计算](https://img.shields.io/badge/privacy-100%25%20local-brightgreen)
![单文件](https://img.shields.io/badge/single--file-HTML-blue)
![无依赖](https://img.shields.io/badge/dependencies-none-lightgrey)

---

## 功能 / Features

### 1. 📊 上下文降智评分仪表盘 / Degradation Score Dashboard
- 百分制评分：上下文占用 50 分 + 异常表现 30 分 + 话题混杂 20 分
- 占用超过 70% 后权重陡增——长对话后半段的翻车概率不是线性涨的
- 半圆仪表盘 + 指针动画，五档等级（清醒在线 → 建议立即交接）与对应建议
- 一键生成「无损交接备忘录」并复制，开新对话时粘贴即可带走状态

### 2. 🎮 模拟对话小游戏 / Simulated Chat Game
- 你是一名 AI 运营官，陪用户聊完 12 轮；每轮先选策略，再让 AI 回答
- 四种策略：⚡ 直接回答 / 🗜️ 先总结再答 / 🛟 交接新对话（每局限 2 次）/ 🎲 硬塞新话题
- 上下文越长答错概率越高（最高约 88%），但高占用下答对得分翻倍——贪与稳自己选
- 答错扣健康值并累积异常表现，健康归零提前出局；结算给出称号与复盘
- 游戏状态实时同步到仪表盘，分数怎么涨的一目了然

### 3. 🏅 等级徽章 / Badges
- 8 枚徽章：初露锋芒、五连对、刀尖行者、压缩大师、及时止损、力挽狂澜、零失误通关、老练运营官
- 历史最佳分、徽章、局数保存在浏览器 localStorage，刷新不丢，可一键清空

## 使用方法 / Usage

无需安装、无需联网，任选其一：

1. **直接打开**：下载 `index.html`，用任意浏览器打开即可
2. **在线使用**：访问上方在线预览链接（GitHub Pages）
3. **手机使用**：把文件发到手机，用浏览器打开；界面已做移动端适配

所有计算均在本地浏览器完成，不上传、不收集任何数据。

## 技术栈 / Tech Stack

- 原生 HTML / CSS / JavaScript，单文件，零依赖
- SVG 仪表盘 + CSS 动画指针；聊天流气泡界面
- 答错概率模型：`p = 0.04 + (占用%)² × 0.62 + 话题混杂 × 0.012`，策略在此基础上修正
- localStorage 持久化最佳成绩与徽章

## 为什么做这个 / Why

长对话用着用着，AI 就开始忘事、串话、重复犯错——这不是错觉，是上下文负担的必然结果。
把「感觉它变笨了」变成一个能算的分数，再用一局游戏亲身体验「硬撑 vs 及时交接」的代价，
下次真遇到降智，你会知道该在什么时候总结、什么时候开新对话。

## 声明 / Disclaimer

评分与概率为自定义风险参考，不是任何模型的官方智力指标；游戏中的答错概率为模拟模型，不代表真实模型的表现。

## License

MIT
