---
title: "신규 기술"
layout: archive
permalink: categories/new-tech
author_profile: true
sidebar_main: true
---

새로 나온 기술·제품·기능을 공식 자료로 확인해 정리하고 분석한 글 모음입니다. (상태, 기존 기술과의 비교, 도입 판단 포함)

***

{% assign posts = site.posts | where_exp: "p", "p.url contains '/newtech/'" %}
{% if posts.size == 0 %}
아직 글이 없습니다.
{% endif %}
{% for post in posts %} {% include archive-single2.html type=page.entries_layout %} {% endfor %}
