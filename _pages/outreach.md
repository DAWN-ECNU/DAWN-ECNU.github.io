---
layout: page
title: "<span class='nav-cn'>科普</span><span class='nav-en'>Outreach</span>"
browser_title: 科普 · Science Outreach
permalink: /outreach/
dawn_section: outreach
nav: true
nav_order: 7
films:
  - id: kmeans
    title: K-means 聚类分析
    category: 机器学习
    duration: "04:27"
    seconds: 266.6
    summary: 12 位同学点咖啡，团购只做 3 种配方。奶量、浓度都一样，一个要少冰，一个要多冰，还该分在一组吗？
    chapters:
      - { start: 11.2, time: "00:11", title: 什么是无监督学习？ }
      - { start: 67.65, time: "01:08", title: 找最近的中心，算新的配方 }
      - { start: 145.1, time: "02:25", title: 怎么看组内和组间差异？ }
      - { start: 181.8, time: "03:02", title: 加上冰量，从二维到三维 }
  - id: pca
    title: 主成分分析（PCA）
    category: 统计学
    duration: "04:29"
    seconds: 269
    summary: 投篮差了 16 分，综合得分怎么会打平？转动一把尺子，看 PCA 如何把三关成绩画进一张图。
    chapters:
      - { start: 58, time: "00:58", title: 转动尺子，寻找主成分 }
      - { start: 132.45, time: "02:12", title: 加赛一关，走进三维空间 }
      - { start: 156.9, time: "02:37", title: 算分的权重从哪儿来？ }
      - { start: 222.85, time: "03:43", title: 该保留几个主成分？ }
---

{% for film in page.films %}
{% assign base = '/assets/video/' | append: film.id | append: '-explained' %}
{% assign video = base | append: '.mp4' | relative_url %}

<section class="card dawn-film" id="{{ film.id }}" lang="zh-CN" aria-labelledby="{{ film.id }}-title">
  <div class="dawn-film__stage">
    <video
      controls
      playsinline
      preload="none"
      width="1920"
      height="1080"
      poster="{{ base | append: '.png' | relative_url }}"
      src="{{ video }}"
      aria-label="{{ film.title }}，普通话讲解，画面含中文字幕"
    >
      <a href="{{ video }}">打开《{{ film.title }}》视频</a>
    </video>
    <button type="button" class="dawn-film__play" aria-label="从头播放《{{ film.title }}》" hidden>
      <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M7 4.7a1 1 0 0 1 1.52-.85l12 7.3a1 1 0 0 1 0 1.7l-12 7.3A1 1 0 0 1 7 19.3Z"/></svg>
    </button>
  </div>
  <div class="card-body">
    <div class="dawn-film__meta">{{ film.category }} · 科普动画 <time datetime="PT{{ film.seconds }}S">{{ film.duration }}</time></div>
    <h2 class="card-title" id="{{ film.id }}-title">{{ film.title }}</h2>
    <p class="card-text">{{ film.summary }}</p>
    <nav class="dawn-film__chapters" aria-label="按章节播放《{{ film.title }}》">
      {% for chapter in film.chapters %}
      <a href="{{ video }}#t={{ chapter.start }}"><time datetime="PT{{ chapter.start }}S">{{ chapter.time }}</time>{{ chapter.title }}</a>
      {% endfor %}
    </nav>
    <small class="dawn-film__credit">© 2026 刘贇喆 Yunzhe Liu</small>
  </div>
</section>

{% endfor %}
