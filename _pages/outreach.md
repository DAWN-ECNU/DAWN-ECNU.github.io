---
layout: page
title: "<span class='nav-cn'>科普</span><span class='nav-en'>Outreach</span>"
browser_title: 科普 · Science Outreach
permalink: /outreach/
dawn_section: outreach
nav: true
nav_order: 7
---

{% assign pca_video = '/assets/video/pca-explained.mp4' | relative_url %}

<section class="card dawn-film" lang="zh-CN" aria-labelledby="pca-title">
  <div class="dawn-film__stage">
    <video
      controls
      playsinline
      preload="none"
      width="1920"
      height="1080"
      poster="{{ '/assets/video/pca-explained.png' | relative_url }}"
      src="{{ pca_video }}"
      aria-label="主成分分析 PCA，普通话讲解，画面含中文字幕"
    >
      <a href="{{ pca_video }}">打开主成分分析视频</a>
    </video>
    <button type="button" class="dawn-film__play" aria-label="从头播放主成分分析" hidden>
      <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M7 4.7a1 1 0 0 1 1.52-.85l12 7.3a1 1 0 0 1 0 1.7l-12 7.3A1 1 0 0 1 7 19.3Z"/></svg>
    </button>
  </div>
  <div class="card-body">
    <div class="dawn-film__meta">统计学 · 科普动画 <time datetime="PT4M29S">04:29</time></div>
    <h2 class="card-title" id="pca-title">主成分分析（PCA）</h2>
    <p class="card-text">投篮差了 16 分，综合得分怎么会打平？转动一把尺子，看 PCA 如何把三关成绩画进一张图。</p>
    <nav class="dawn-film__chapters" aria-label="按章节播放">
      <a href="{{ pca_video }}#t=58"><time datetime="PT58S">00:58</time>转动尺子，寻找主成分</a>
      <a href="{{ pca_video }}#t=132.45"><time datetime="PT2M12S">02:12</time>加赛一关，走进三维空间</a>
      <a href="{{ pca_video }}#t=156.9"><time datetime="PT2M37S">02:37</time>算分的权重从哪儿来？</a>
      <a href="{{ pca_video }}#t=222.85"><time datetime="PT3M43S">03:43</time>该保留几个主成分？</a>
    </nav>
    <small class="dawn-film__credit">© 2026 刘贇喆 Yunzhe Liu</small>
  </div>
</section>
