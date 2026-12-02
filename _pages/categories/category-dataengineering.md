---
title: "데이터 엔지니어링"
layout: archive
permalink: categories/data-engineering
author_profile: true
sidebar_main: true
---

<!-- 주제별 하위 카테고리(Lakehouse, Performance, AutoLoader, Streaming, Ingestion, Governance, Network, Troubleshooting)의 글을 모두 모은 페이지 -->

***

{% assign posts = site.posts | where_exp: "p", "p.url contains '/dataengineering/'" %}
{% for post in posts %} {% include archive-single2.html type=page.entries_layout %} {% endfor %}