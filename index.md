---
layout: default
permalink: /
lang: en
title: OR
tagline: Write the code, change the world!
description: "openroc's blog and open-source work: risk-first quantitative trading systems, AI agent tooling, and MCP data services."
body_class: list
---
{% assign posts = site.posts %}
{% assign A = site.data.projects.en.ai_usage_stat %}
{% assign V = site.data.projects.en.voice_trans %}

<div class="home-info">
  <h1>{{ site.title }}</h1>
  <p>{{ site.tagline }}</p>
</div>

{% if posts.size > 0 %}
<header class="page-header">
  <h1>Latest Posts</h1>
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

<article class="post-entry featured-entry">
  <header class="entry-header">
    <h2 class="entry-hint-parent">
      <a href="{{ '/ai-usage-stat/' | relative_url }}">{{ A.name }}</a>
      <small class="entry-lang">{{ A.lang }}</small>
    </h2>
  </header>
  <a class="featured-cover" href="{{ '/ai-usage-stat/' | relative_url }}" aria-label="{{ A.name }}">
    <img src="{{ '/assets/images/ai-usage-stat.jpg' | relative_url }}"
         alt="{{ A.name }} dashboard" loading="lazy">
  </a>
  <div class="entry-content">
    <p>{{ A.tagline }} {{ A.summary }}</p>
  </div>
  <footer class="entry-footer">
    <span>{{ A.agents_label }}: {{ A.agents }}</span>
  </footer>
  <a class="entry-link" aria-label="{{ A.name }}" href="{{ '/ai-usage-stat/' | relative_url }}"></a>
</article>

<article class="post-entry featured-entry">
  <header class="entry-header">
    <h2 class="entry-hint-parent">
      <a href="{{ '/voice-trans/' | relative_url }}">{{ V.name }}</a>
      <small class="entry-lang">{{ V.lang }}</small>
    </h2>
  </header>
  <a class="featured-cover" href="{{ '/voice-trans/' | relative_url }}" aria-label="{{ V.name }}">
    <img src="{{ '/assets/images/voice-trans.jpg' | relative_url }}"
         alt="{{ V.name }} GUI" loading="lazy">
  </a>
  <div class="entry-content">
    <p>{{ V.tagline }} {{ V.summary }}</p>
  </div>
  <footer class="entry-footer">
    <span>{{ V.pipeline_label }}: {{ V.pipeline | map: 'stage' | join: " → " }}</span>
  </footer>
  <a class="entry-link" aria-label="{{ V.name }}" href="{{ '/voice-trans/' | relative_url }}"></a>
</article>

<article class="post-entry">
  <header class="entry-header">
    <h2 class="entry-hint-parent">
      <a href="{{ '/projects/' | relative_url }}">2026 Core Projects</a>
    </h2>
  </header>
  <div class="entry-content">
    <p>
      Risk-first trading systems (grokbot, pmbot, KalshiBot, CapitalBot, CandleLab, QuotexSuite, footy-bot)
      and MCP / AI tooling that turns market data into tools an agent can call (py-yanbao-mcp, py-tdx-mcp,
      rust_easy_tdx, Patcher, staybot, vertical-cam-studio).
    </p>
  </div>
  <footer class="entry-footer">
    <a href="{{ '/projects/' | relative_url }}">Read the full breakdown →</a>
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
    <p>
      81 public repositories (35 owned · 46 forked) in Python, JavaScript and Rust —
      73 stars across owned projects.
    </p>
  </div>
  <footer class="entry-footer">
    <a href="https://github.com/openroc" rel="noopener" target="_blank">Browse all repositories →</a>
  </footer>
  <a class="entry-link" aria-label="GitHub profile" href="https://github.com/openroc"></a>
</article>
