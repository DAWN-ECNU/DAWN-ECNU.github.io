---
layout: course
# 1. 标题：保持 HTML 写法，为了实现双语渐变效果
title: "<span class='course-main-title'>多源数据分析与实践</span><span class='course-sub-title'>Multi-source Data Analytics and Practice</span>"

# 2. 描述
description: ""

# 3. 封面图 (可选)
img: assets/img/course_cover.jpg
importance: 1
category: work

# --- 课程详细信息 ---

# 4. 授课人
instructor: "Dr. Yunzhe Liu"

# 5. 课程编号
course_id: "SOCI235.01"
course_level: "本科生 · 专业选修"
year: 2026
term: "2026年 秋"
location: "法商北楼 101"
time: "星期二 10：40 - 12：15"

# --- 教学大纲 ---
related_publications: false
# 课程导论与第一至三章 · 课堂解析 HTML 课件已开放；后续课件按周更新。
# 第0—9章教程全部开放。
schedule:
  - week: 0
    type: "软件安装" # 👈 新增标签
    topic: "第0章：环境搭建与准备"
    description: "Chapter 0: Environment & Tools Setup"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第零章.html"
      - name: "课程导论"
        kind: "slides"
        url: "/assets/slides/课程导论.html"

  - week: 1
    type: "基础章节" # 👈 新增标签
    topic: "第1章：RStudio与R Markdown入门"
    description: "Introduction to RStudio & R Markdown"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第一章.html"
      - name: "第一章 · 课堂解析"
        kind: "slides"
        url: "/assets/slides/第一章重点解析.html"
      # - name: "课件 (第二节课ppt)"
      #   url: "/assets/ppt/第二周_ba.pptx"

  - week: 2
    type: "基础章节" # 👈 新增标签
    topic: "第2章：数据处理与探索性数据分析"
    description: "Basic Data Processing & EDA"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第2章.html"
      - name: "第二章 · 课堂解析"
        kind: "slides"
        url: "/assets/slides/第二章重点解析.html"
      # - name: "课件 (第三节课ppt)"
      #   url: "/assets/ppt/第三周_ba.pptx"

  - week: 3
    type: "基础章节" # 👈 新增标签
    topic: "第3章：数据可视化 1: ggplot2"
    description: "Data Visualisation 1: ggplot2"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第3章.html"
      - name: "第三章 · 课堂解析"
        kind: "slides"
        url: "/assets/slides/第三章重点解析.html"
    # - name: "课件 (第四节课ppt)"
    #   url: "/assets/ppt/第四周_ba.pptx"

  - week: 4
    type: "基础章节" # 👈 新增标签
    topic: "第4章：数据可视化 2: 空间制图"
    description: "Data Visualisation 2: Geo-Visualisation"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第4章.html"
      - name: "第四章 · 课堂解析"
        kind: "slides"
        url: "/assets/slides/第四章重点解析.html"
    # - name: "课件 (第五节课ppt)"
    #   url: "/assets/ppt/第五周_ba.pptx"

  - week: 5
    type: "专题章节" # 👈 新增标签
    topic: "第5章：专题1: 点数据分析"
    description: "Theme 1: Points"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第5章.html"
      - name: "第五章 · 专题研究1"
        kind: "slides"
        url: "/assets/slides/第五章重点解析1.html"
      - name: "第五章 · 专题研究2"
        kind: "slides"
        url: "/assets/slides/第五章重点解析2.html"
    # - name: "课件 (第七节课ppt) （清明假期）"
    #   url: "/assets/ppt/第七周_ba.pptx"
    # - name: "课件 (第八节课ppt)"
    #   url: "/assets/ppt/第八周_ba.pptx"

  - week: 6
    type: "专题章节" # 👈 新增标签
    topic: "第6章：专题2: 图与网络分析"
    description: "Theme 2: Graph & Network"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第6章.html"
      - name: "第六章 · 专题研究1"
        kind: "slides"
        url: "/assets/slides/第六章重点解析1.html"
      - name: "第六章 · 专题研究2"
        kind: "slides"
        url: "/assets/slides/第六章重点解析2.html"
    # - name: "课件 (第九节课ppt) （五一假期）"
    #   url: "/assets/ppt/第九周_ba.pptx"
    # - name: "课件 (第十一节课ppt) （五一假期）"
    #   url: "/assets/ppt/第十一周_ba.pptx"

  - week: 7
    type: "专题章节" # 👈 新增标签
    topic: "第7章：专题3: 人口普查与地理人口特征分类"
    description: "Theme 3: Census & Clustering & Geodemographics"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第7章.html"
      - name: "第七章 · 重点解析 1 & 2"
        kind: "slides"
        url: "/assets/slides/第七章重点解析1与2.html"
    # - name: "课件 (第十二节课ppt) "
    #   url: "/assets/ppt/第十二周_msc.pptx"
    # - name: "讲座 (第十三节课ppt) "
    #   url: "/assets/ppt/讲座.pptx"

  - week: 8
    type: "专题章节" # 👈 新增标签
    topic: "第8章：专题4: 综合指数构建"
    description: "Theme 4: Composite Index"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第8章.html"
      - name: "第八章 · 重点解析 1 & 2"
        kind: "slides"
        url: "/assets/slides/第八章重点解析1与2.html"
    # - name: "课件 (第十四节课ppt) "
    #   url: "/assets/ppt/第十四周_msc.pptx"
    # - name: "课件 (第十五节课ppt) "
    #   url: "/assets/ppt/第十五周_ba.pptx"

  - week: 9
    type: "专题章节" # 👈 新增标签
    topic: "第9章：专题5: 自然语言处理入门"
    description: "Theme 5: Introduction to NLP"
    materials:
      - name: "课程学习"
        kind: "tutorial"
        url: "/assets/html/第9章.html"
      - name: "第九章 · 重点解析 1"
        kind: "slides"
        url: "/assets/slides/第九章重点解析1.html"
    # - name: "课件 (第十四节课ppt) "
    #   url: "/assets/ppt/第十四周_msc.pptx"

  # 后续你可以这样添加：
  # - week: 5
  #   type: "专题章节"
  #   topic: "第5章：xxxx"
  #   ...

lectures:
  - date: "2026-12-16"
    title: "算法定“段位”：机器学习的社科应用"
    url: "/assets/slides/20261216讲座.html"
---

<section id="lectures" class="d-lg-flex align-items-baseline px-2 px-sm-3 py-2 mb-4 rounded-lg" aria-labelledby="lectures-heading"
  style="background-color: color-mix(in srgb, var(--global-bg-color) 86%, transparent);">
  <h2 id="lectures-heading" class="h6 text-nowrap mr-lg-4 mb-2 mb-lg-0">讲座系列</h2>
  <ul class="list-unstyled flex-grow-1 mb-0">
    {% for lecture in page.lectures %}
    <li class="d-md-flex align-items-baseline py-1">
      <time class="small text-nowrap mr-3" datetime="{{ lecture.date }}">{{ lecture.date | replace: '-', '.' }}</time>
      <div class="mr-md-auto">{{ lecture.title | escape }}</div>
      <div class="schedule-materials small text-nowrap ml-md-3 mt-2 mt-md-0">
        <a class="schedule-material-link mr-3" href="{{ lecture.url | relative_url | escape }}" target="_blank" rel="noopener" aria-label="在线查看：{{ lecture.title | escape }}">
          <i class="fas fa-external-link-alt schedule-material-action" aria-hidden="true"></i>在线查看
        </a>
        <a class="schedule-material-link" href="{{ lecture.url | relative_url | escape }}" download="{{ lecture.url | split: '/' | last | escape }}" aria-label="离线下载：{{ lecture.title | escape }}">
          <i class="fas fa-download schedule-material-action" aria-hidden="true"></i>离线下载
        </a>
      </div>
    </li>
    {% endfor %}
  </ul>
</section>
