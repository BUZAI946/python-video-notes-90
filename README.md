# 二级 Python 上岸指南 · 90 集合集学习笔记

<p align="center">
  <img src="banner.svg" alt="banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/BUZAI946/-Python-/stargazers"><img src="https://img.shields.io/github/stars/BUZAI946/-Python-?style=flat-square&color=FFD43B" alt="stars"/></a>
  <a href="https://github.com/BUZAI946/-Python-/watchers"><img src="https://img.shields.io/github/watchers/BUZAI946/-Python-?style=flat-square&color=3776AB" alt="watchers"/></a>
  <img src="https://img.shields.io/badge/license-MIT%20%2B%20CC%20BY--NC--SA%204.0-2563EB?style=flat-square" alt="license"/>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="python"/>
  <img src="https://img.shields.io/badge/coverage-P1--P90-10B981?style=flat-square" alt="coverage"/>
</p>

<p align="center">
  <b>🎯 代码 MIT · 笔记 CC BY-NC-SA 4.0</b><br>
  <sub>笔记可自由转载，请署名并勿用于商业用途</sub><br>
  <code>github.com/BUZAI946/-Python-</code>
</p>

---

> B 站 90 集合集深度笔记（BV1Ys4y1D72T）配套学习资料

## 🎯 项目简介

包含 90 个分P的：

- **考点**（核心知识点）
- **典型代码**（含代码示意图）
- **易错 / 要点**（每集 ≥ 2 条）
- **必背**（考试常考）
- **速记**（关键技巧）
- **Whisper 真实听写节选**（每集 6-8 段）

## 📁 文件结构

| 文件 | 内容 |
|---|---|
| `index.html` | 主页：Hero、7 张章节卡、90 集目录索引 |
| `ch1-路线图.html` | 全集学习路线图 |
| `ch2-深度章节.html` | P1 + P3 深度详细讲解 |
| `ch3-第1-4章.html` | 第 1-4 章完整笔记（P2, P4-P28, 26 集）|
| `ch4-第5章.html` | 第 5 章 字符串（P29-P38, 10 集）|
| `ch5-第6-7章.html` | 第 6-7 章 组合类型 + 文件（P39-P57, 19 集）|
| `ch6-第8-10章.html` | 第 8-10 章 模块/库（P58-P68, 11 集）|
| `ch7-真题模拟.html` | 模拟题 + 真题 + 收尾 + 加餐（P69-P90, 22 集）|

## 🚀 使用方式

### 在线浏览

直接打开 `index.html`。

### 本地浏览（推荐）

1. 启动本地 HTTP server：
   ```bash
   cd notebook
   python -m http.server 8765 --bind 127.0.0.1
   ```
2. 浏览器访问 `http://127.0.0.1:8765/index.html`

> HTTP 模式可以正确加载相对路径，渲染更稳定。

## 📊 笔记数据

| 指标 | 数值 |
|---|---|
| 总 P## | 90 集（全覆盖） |
| 听写 quote | 700 段 |
| 要点（tip/warn/must/rush）| 180+ 条 |
| 总大小 | ~530 KB |

## 🛠️ 技术栈

- 单文件 HTML（**离线可用**）
- 纯 CSS / Vanilla JS（无外部依赖）
- 章节页用 sticky 导航条 + 上下页跳转
- 主色：Python 蓝 `#3776AB` + Python 黄 `#FFD43B`

## 🎓 知识点来源

- [国家计算机二级 Python 考试大纲](http://ncre.neea.edu.cn/)
- B 站视频：<https://www.bilibili.com/video/BV1Ys4y1D72T>

## 📜 License

本项目采用**代码与内容分离的双许可**：

| 范围 | 许可 | 你可以做什么 |
| :--- | :--- | :--- |
| **代码**：脚本、样式、构建工具、配置文件 | [MIT](./LICENSE) | 自由使用、修改、分发、**商用**，保留版权声明即可 |
| **讲解文字与内容**：正文、题面、解析、说明文档 | [CC BY-NC-SA 4.0](./LICENSE-CONTENT.md) | 可转载、节选、翻译、改编，**必须署名**、**禁止商用**、**相同方式共享** |

> 一句话：**代码随便拿去改、拿去做项目、甚至商用**；**把讲解内容搬去卖课 / 收费社群 / 带广告变现，需要先联系作者授权**。

许可全文：[`LICENSE`](./LICENSE)（MIT）· [`LICENSE-CONTENT.md`](./LICENSE-CONTENT.md)（CC BY-NC-SA 4.0）

## 🤝 致谢

- **BUZAI946** —— 整理与开发
- 测试环境：Python 3.10+ · Edge / Chrome
- 鸣谢：所有开源贡献者与提出问题、帮忙纠错的朋友

## 🆘 反馈 / 纠错

| 渠道 | 适用场景 | 响应时间 |
| :---: | :--- | :---: |
| **[Issue](https://github.com/BUZAI946/-Python-/issues/new)** | 错别字 · 内容错误 · 改进建议（**最推荐**） | 1-3 天 |
| **[Pull Request](https://github.com/BUZAI946/-Python-/pulls)** | 直接贡献内容或代码 | 2-5 天 |
| **QQ：3214270981** | 私密沟通 · 紧急勘误 · 合作邀请 | 1-3 天 |

> ⚠️ 加 QQ 前请务必在验证消息里注明「`-Python- + 反馈/纠错`」——不写明来意可能被忽略；广告 / 无关申请一律忽略。
>
> 💡 涉及具体页码 / 代码行号 / 复现步骤时，**优先用 Issue**，这样也能帮到后来遇到同样问题的人。
>
> 🔒 **隐私承诺**：QQ 仅用于必要沟通，不会被加入任何群、不会分享给第三方。
