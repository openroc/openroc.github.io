---
layout: default
permalink: /
lang: en
title: OR
tagline: Write the code, change the world!
description: "openroc's blog and open-source work: risk-first quantitative trading systems, AI agent tooling, and MCP data services."
body_class: list
---
{% assign posts = site.posts | where_exp: "post", "post.archived != true" %}
{% assign LT = site.data.projects.en.local_translate %}
{% assign WB = site.data.projects.en.libp2p_whiteboard %}
{% assign RAG = site.data.projects.en.libp2p_rag %}
{% assign HD = site.data.projects.en.hyperdistribute %}
{% assign H = site.data.projects.en.hecate %}
{% assign A = site.data.projects.en.ai_usage_stat %}
{% assign V = site.data.projects.en.voice_trans %}
{% assign LT_stages = LT.pipeline | map: "stage" | join: " → " %}
{% assign WB_stages = WB.pipeline | map: "stage" | join: " → " %}
{% assign RAG_stages = RAG.pipeline | map: "stage" | join: " → " %}
{% assign HD_stages = HD.pipeline | map: "stage" | join: " → " %}
{% assign H_stages = H.pipeline | map: "stage" | join: " → " %}
{% assign V_stages = V.pipeline | map: "stage" | join: " → " %}
{% assign H_footer = H.pipeline_label | append: ": " | append: H_stages %}
{% assign LT_footer = LT.pipeline_label | append: ": " | append: LT_stages %}
{% assign WB_footer = WB.pipeline_label | append: ": " | append: WB_stages %}
{% assign RAG_footer = RAG.pipeline_label | append: ": " | append: RAG_stages %}
{% assign HD_footer = HD.pipeline_label | append: ": " | append: HD_stages %}
{% assign A_footer = A.agents_label | append: ": " | append: A.agents %}
{% assign V_footer = V.pipeline_label | append: ": " | append: V_stages %}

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

{% include featured-card.html item=WB url="/libp2p-whiteboard/" footer=WB_footer %}
{% include featured-card.html item=RAG url="/libp2p-rag/" footer=RAG_footer %}
{% include featured-card.html item=LT url="/local-translate/" footer=LT_footer %}
{% include featured-card.html item=HD url="/hyperdistribute/" footer=HD_footer %}
{% include featured-card.html item=H url="/hecate/" footer=H_footer %}
{% include featured-card.html item=A url="/ai-usage-stat/" footer=A_footer %}
{% include featured-card.html item=V url="/voice-trans/" footer=V_footer %}

<article class="post-entry">
  <header class="entry-header">
    <h2 class="entry-hint-parent">
      <a href="{{ '/projects/' | relative_url }}">2026 Core Projects</a>
    </h2>
  </header>
  <div class="entry-content">
    <p>
      Risk-first trading systems (grokbot, pmbot, KalshiBot, CapitalBot, CandleLab, QuotexSuite, footy-bot),
      MCP / AI tooling that turns market data into tools an agent can call (py-yanbao-mcp, py-tdx-mcp,
      rust_easy_tdx, Patcher, staybot, vertical-cam-studio), and tools that run entirely on this machine
      (ai-usage-stat, voice-trans, hecate).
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
