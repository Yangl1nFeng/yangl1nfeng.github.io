---
permalink: /
title: ""
excerpt: "Yanglin Feng — multimodal learning and 3D vision research"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<section class="biography" aria-labelledby="home-title">
  <h1 id="home-title">Yanglin Feng <span lang="zh-Hans">奉仰麟</span></h1>
  <p>Hi! My name is Yanglin Feng (奉仰麟). I’m a Ph.D. student (since the fall of 2024) at the College of Computer Science, Sichuan University, fortunately advised by Prof.&nbsp;<a href="https://cs.scu.edu.cn/info/1282/13563.htm">Dezhong Peng</a> and Prof.&nbsp;<a href="https://penghu-cs.github.io/">Peng Hu</a>.</p>
  <p>Currently, I work as a research intern at <a href="https://s.alibaba.com/cn/LargeModel/">Alibaba AAGI Lab</a>, led by Longtao Huang and advised by Ting Ma, where I conduct research on hallucination mitigation in MLLMs and participate in the Yuvion LLM project.</p>
  <p>My research interests mainly focus on multimodal learning, cross-domain learning, and 3D vision &amp; language. Recently, I’ve been conducting research related to interactive learning and LLM-driven agent.</p>
</section>

{% assign icml_paper = site.portfolio | where: "url", "/portfolio/mm17/" | first %}
<section class="home-section" aria-labelledby="news-title">
  <h2 id="news-title">News</h2>
  <ol class="news-list">
    <li><time datetime="2026-10">Oct 2026</time><span>Received the <strong>Doctoral Student National Scholarship</strong>.</span></li>
    <li><time datetime="2026-09-14">Sep 2026</time><span>One paper was accepted by <a href="{{ '/portfolio/za_101/' | relative_url }}">IEEE Transactions on Knowledge and Data Engineering (TKDE)</a>. Congratulations to Yongxiang and coauthors!</span></li>
    <li><time datetime="2026-05-01">May 2026</time><span>One paper was accepted by <a href="{{ icml_paper.url | relative_url }}">ICML 2026</a>{% if icml_paper.presentation %} <strong>({{ icml_paper.presentation | escape }})</strong>{% endif %}. Thanks to all coauthors!</span></li>
    <li><time datetime="2026-03-28">Mar 2026</time><span>One paper was accepted by <a href="{{ '/portfolio/mm18/' | relative_url }}">IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)</a>.</span></li>
    <li><time datetime="2026-01-09">Jan 2026</time><span>Received the Sichuan University Tencent Scholarship (Special Grade).</span></li>
    <li><time datetime="2025-12-15">Dec 2025</time><span>Selected for the Doctoral Program of the CAST Young Science and Technology Talent Cultivation Project.</span></li>
  </ol>
  <details class="news-archive">
    <summary>Earlier updates</summary>
    <ol class="news-list">
      <li><time datetime="2025-09-18">Sep 2025</time><span>Three papers were accepted by NeurIPS 2025.</span></li>
      <li><time datetime="2025-07-05">Jul 2025</time><span>One paper was accepted by <a href="{{ '/portfolio/za_099/' | relative_url }}">ACM Multimedia 2025</a>. Congratulations to Ao and coauthors!</span></li>
      <li><time datetime="2025-01-19">Jan 2025</time><span>One paper was accepted by <a href="{{ '/portfolio/mm21/' | relative_url }}">IEEE Transactions on Multimedia (TMM)</a>.</span></li>
      <li><time datetime="2024-12-10">Dec 2024</time><span>One paper was accepted by <a href="{{ '/portfolio/za_100/' | relative_url }}">AAAI 2025</a>. Congratulations to Ziniu and coauthors!</span></li>
      <li><time datetime="2024-11-01">Nov 2024</time><span>Received a Graduate Student National Scholarship.</span></li>
      <li><time datetime="2023-10-13">Oct 2023</time><span>Received a Graduate Student National Scholarship.</span></li>
      <li><time datetime="2023-07-26">Jul 2023</time><span>One paper was accepted by <a href="{{ '/portfolio/mm23/' | relative_url }}">ACM Multimedia 2023</a>.</span></li>
      <li><time datetime="2023-02-28">Feb 2023</time><span>One paper was accepted by <a href="{{ '/portfolio/portfolio-1/' | relative_url }}">CVPR 2023</a>.</span></li>
      <li><time datetime="2021-09-01">Sep 2021</time><span>Started my research journey.</span></li>
    </ol>
  </details>
</section>
