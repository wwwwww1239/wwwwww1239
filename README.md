<div align="center">

<img src="./assets/banner.svg" width="100%" alt="wwwwww1239 AI 编程造物间" />

<br/><br/>

[![DeepSeek](https://img.shields.io/badge/DeepSeek-AI%20Coding-4D6BFE?style=for-the-badge&logo=deepseek&logoColor=white)](https://www.deepseek.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20Partner-1A73E8?style=for-the-badge&logo=googlegemini&logoColor=white)](https://gemini.google.com/)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![GitHub](https://img.shields.io/badge/GitHub-wwwwww1239-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wwwwww1239)

<p>
  <strong>用 DeepSeek 与 Gemini 驱动的个人开发空间</strong><br/>
  聚焦轻量、直接、好用的小工具与桌面端效率作品 —— 少折腾，直接解决真实问题。
</p>

<p>
  <a href="#️-实用小工具">🛠️ 实用小工具</a> &nbsp;·&nbsp;
  <a href="#-股票工具">📈 股票工具</a> &nbsp;·&nbsp;
  <a href="#-插件">🧩 插件</a> &nbsp;·&nbsp;
  <a href="#-ai-协作方式">🤖 AI 协作方式</a>
</p>

</div>

---

## 🛠️ 实用小工具

> 解决日常高频小痛点的轻量工具合集，开箱即用。

<table>
  <tr>
    <td width="100%">
      <strong>🚧 作品整理中 · Coming Soon</strong><br/>
      <sub>后续开发的桌面效率工具、脚本小工具将陆续归档到这里。</sub>
    </td>
  </tr>
</table>

<!--
新增「实用小工具」模板（复制 <tr>...</tr> 放到上面 <table> 内即可）：
  <tr>
    <td>
      <strong><a href="https://github.com/wwwwww1239/仓库名">🔧 工具名称</a></strong>
      &nbsp;<code>Python</code> <code>Windows</code><br/>
      一句话说明它解决了什么痛点。<br/>
      <sub><a href="https://github.com/wwwwww1239/仓库名/releases">→ 下载</a> · <a href="https://github.com/wwwwww1239/仓库名">→ 查看源码</a></sub>
    </td>
  </tr>
-->

---

## 📈 股票工具

> 面向看盘、盘中情绪观察与量化辅助的轻量看板与工具。

### 🐊 鳄鱼派 · 沪深300 基差悬浮窗

[![Release](https://img.shields.io/badge/release-v1.0.0-orange?style=flat-square)](https://github.com/wwwwww1239/hs300-basis-widget/releases)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square)](https://github.com/wwwwww1239/hs300-basis-widget)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/wwwwww1239/hs300-basis-widget/blob/main/LICENSE)

贴在屏幕角落的迷你基差看板：**基差 = 沪深300 现货 − IF 持仓量加权价**（对齐文华「300股指加权」口径，自动换月）。
置顶悬浮、**按 `Win+D` 显示桌面也不会被最小化**（原生 `WS_EX_TOOLWINDOW`，无需安装 AutoHotkey），点一下即可展开各 IF 合约的最新价 / 涨跌 / 持仓 / 权重。

<div align="center">
  <a href="https://github.com/wwwwww1239/hs300-basis-widget">
    <img src="https://raw.githubusercontent.com/wwwwww1239/hs300-basis-widget/main/docs/hero.png" width="760" alt="沪深300 基差悬浮窗">
  </a>
</div>

> 💡 **为什么做这个工具？**
> 基差是期现之间的「情绪计」：机构拿 IF 做空对冲会把期货压得比现货便宜；**基差缩小说明对冲在退潮，情绪在修复**。这个小窗把这一件事单独拎出来，249×124 像素钉在角落，不挡看盘。

**[→ 下载 exe（免安装）](https://github.com/wwwwww1239/hs300-basis-widget/releases)** &nbsp;·&nbsp; **[→ 查看源码](https://github.com/wwwwww1239/hs300-basis-widget)**

---

## 🧩 插件

> 浏览器扩展、编辑器插件与各类工作流增强组件。

<table>
  <tr>
    <td width="100%">
      <strong>🚧 作品整理中 · Coming Soon</strong><br/>
      <sub>后续发布的浏览器插件、IDE / AI 辅助插件将陆续归档到这里。</sub>
    </td>
  </tr>
</table>

<!--
新增「插件」模板（复制 <tr>...</tr> 放到上面 <table> 内即可）：
  <tr>
    <td>
      <strong><a href="https://github.com/wwwwww1239/仓库名">🧩 插件名称</a></strong>
      &nbsp;<code>Extension</code><br/>
      一句话说明插件功能与适用场景。<br/>
      <sub><a href="https://github.com/wwwwww1239/仓库名/releases">→ 安装 / 下载</a> · <a href="https://github.com/wwwwww1239/仓库名">→ 查看源码</a></sub>
    </td>
  </tr>
-->

---

## 🤖 AI 协作方式

这里的项目主要由 **DeepSeek** 与 **Gemini** 协同完成开发：

| 模型 | 角色定位 | 主要负责 |
| :--- | :--- | :--- |
| **DeepSeek** | 逻辑推理与核心编码 | 算法口径对齐、数据结构设计、Python / 脚本实现与 Bug 排查 |
| **Gemini** | 架构设计与体验打磨 | 交互方案梳理、界面美化、文档结构设计以及端到端工程落地 |

---

<div align="center">
  <sub>👀 有问题或建议欢迎到对应仓库提 Issue · Built with DeepSeek & Gemini</sub>
</div>
