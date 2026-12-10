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
{% for post in posts %} {% include archive-single2.html %} {% endfor %}
