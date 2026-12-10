---
title: "기술 동향"
layout: archive
permalink: categories/new-tech
author_profile: true
sidebar_main: true
---

새로 나온 기술·제품·기능을 **공식 자료로 확인해** 정리하고, 기존 기술과 비교해 도입 판단까지 적은 글 모음입니다.
동향 글은 시간이 지나면 상태(Preview, GA 등)가 바뀌므로, 각 글에 **릴리스 상태**와 **확인일**을 함께 표시합니다.

***

{% assign posts = site.posts | where_exp: "p", "p.url contains '/newtech/'" %}
{% if posts.size == 0 %}
아직 글이 없습니다.
{% endif %}
<div class="trend-list">
{% for post in posts %}
  {% assign checked = post.last_modified_at | default: post.date %}
  {% assign now_s = 'now' | date: '%s' | plus: 0 %}
  {% assign chk_s = checked | date: '%s' | plus: 0 %}
  {% assign age_days = now_s | minus: chk_s | divided_by: 86400 %}
  <a class="trend-card" href="{{ post.url }}">
    <div class="trend-card__badges">
      {% if post.tech_vendor %}<span class="trend-badge trend-badge--vendor">{{ post.tech_vendor }}</span>{% endif %}
      {% if post.tech_status %}<span class="trend-badge trend-badge--status">{{ post.tech_status }}</span>{% endif %}
    </div>
    <div class="trend-card__title">{{ post.title }}</div>
    <div class="trend-card__excerpt">{{ post.excerpt | strip_html | strip }}</div>
    <div class="trend-card__meta">확인일 {{ checked | date: "%Y.%m.%d" }}{% if age_days > 180 %} · <span class="trend-stale">6개월 이상 지남, 최신 상태 재확인 필요</span>{% endif %}</div>
  </a>
{% endfor %}
</div>
