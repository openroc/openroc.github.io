---
layout: default
permalink: /
title: OR
tagline: Write the code, change the world!
description: openroc 的博客与开源项目：量化交易系统、AI Agent 工具化、MCP 数据服务。
body_class: list
---
{% assign posts = site.posts %}

<div class="home-info">
  <h1>{{ site.title }}</h1>
  <p>{{ site.tagline }}</p>
</div>

{% if posts.size > 0 %}
<header class="page-header">
  <h1>最新文章</h1>
</header>

{% for post in posts %}
<article class="post-entry">
  <header class="entry-header">
    <h2 class="entry-hint-parent">
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </h2>
  </header>
  <div class="entry-content">
    <p>{{ post.description | default: post.excerpt | strip_html | truncate: 160 }}</p>
  </div>
  <footer class="entry-footer">
    <span class="post-meta">{{ post.date | date: "%B %e, %Y" }}</span>
    {% if post.categories.size > 0 %}
    &middot; <span>{{ post.categories | join: ", " }}</span>
    {% endif %}
  </footer>
  <a class="entry-link" aria-label="post link to {{ post.title | escape }}" href="{{ post.url | relative_url }}"></a>
</article>
{% endfor %}
{% endif %}

<article class="post-entry">
  <header class="entry-header">
    <h2 class="entry-hint-parent">
      <a href="{{ '/projects/' | relative_url }}">2026 核心项目</a>
    </h2>
  </header>
  <div class="entry-content">
    <p>
      量化交易系统（grokbot / pmbot / KalshiBot / CapitalBot / CandleLab / QuotexSuite / footy-bot）
      与 MCP / AI 工具化（py-yanbao-mcp / py-tdx-mcp / rust_easy_tdx / Patcher / staybot / vertical-cam-studio）。
    </p>
  </div>
  <footer class="entry-footer">
    <a href="{{ '/projects/' | relative_url }}">查看完整介绍 →</a>
  </footer>
  <a class="entry-link" aria-label="2026 core projects" href="{{ '/projects/' | relative_url }}"></a>
</article>

<article class="post-entry">
  <header class="entry-header">
    <h2 class="entry-hint-parent">
      <a href="https://github.com/openroc" rel="noopener" target="_blank">GitHub @openroc</a>
    </h2>
  </header>
  <div class="entry-content">
    <p>81 个公开仓库（自有 35 · Fork 46）· Python / JavaScript / Rust · 自有仓库 Star 合计 73。</p>
  </div>
  <footer class="entry-footer">
    <a href="https://github.com/openroc" rel="noopener" target="_blank">查看全部项目 →</a>
  </footer>
  <a class="entry-link" aria-label="GitHub profile" href="https://github.com/openroc"></a>
</article>
