---
layout: page
date: 2014-07
title: OR WebSite
tagline: Do what you love, love what you do!
---
{% include JB/setup %}

## 2026 核心项目

当前主线聚焦两大方向：**risk-first 的量化 / 交易系统**，以及**把 A 股与市场数据标准化为 AI 可调用工具（MCP）**。

- **交易系统** — [grokbot](https://github.com/openroc/grokbot)（Grok 只出提案，确定性代码负责执行与风控）· [pmbot](https://github.com/openroc/pmbot)（Polymarket CLOB）· [KalshiBot](https://github.com/openroc/KalshiBot) / [kalshi-bot](https://github.com/openroc/kalshi-bot)（纯预警，只读白名单）· [CapitalBot](https://github.com/openroc/CapitalBot) · [pump-trade-bot](https://github.com/openroc/pump-trade-bot) · [CandleLab-](https://github.com/openroc/CandleLab-) · [QuotexSuite](https://github.com/openroc/QuotexSuite) · [footy-bot](https://github.com/openroc/footy-bot)
- **MCP / AI 工具化** — [py-yanbao-mcp](https://github.com/openroc/py-yanbao-mcp)（研报知识库 + RAG）· [py-tdx-mcp](https://github.com/openroc/py-tdx-mcp)（通达信 55 个 MCP 工具）· [rust_easy_tdx](https://github.com/openroc/rust_easy_tdx) · [Patcher](https://github.com/openroc/Patcher) · [staybot](https://github.com/openroc/staybot) · [vertical-cam-studio](https://github.com/openroc/vertical-cam-studio)

> 查看完整介绍 → [2026 Core Projects]({{ BASE_PATH }}/projects.html)

## Open Source List 


####JS

  - **js-circle-progress**, which is a pure javascript canvas implementation

####Unity3D

  - **Radar Chart**, this is plugin for Unity3d UI. [>>> More details...](http://openroc.github.io/)

## Posts

<ul class="posts">
  {% for post in site.posts %}
    <li>
      <a href="{{ BASE_PATH }}{{ post.url }}">{{ post.title }} @{{post.date | date: "%Y-%m" }}</a>
    </li>
  {% endfor %}
</ul>
