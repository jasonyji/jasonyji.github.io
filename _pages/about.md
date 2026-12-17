---
layout: archive
permalink: /
title: "Home"
seo_title: "Yi Ji"
author_profile: false
redirect_from:
  - /about/
  - /about.html
  - /cv/
  - /resume
---

{% include base_path %}

<section class="hero">
  <div class="hero__profile">
    <div class="hero__portrait">
      <img src="{{ base_path }}/images/{{ site.author.avatar }}" alt="{{ site.author.name }}">
    </div>
    <h1 class="hero__name">Yi Ji</h1>
    <div class="hero__affiliation">
      <span class="hero__title-line">Ph.D. Student in Quantitative Marketing</span><br>
      HKU Business School
    </div>
    <div class="hero__meta-links">
      <a href="https://www.hkubs.hku.hk/people/yi-ji/" target="_blank" rel="noopener noreferrer">HKU</a>
      <span>&middot;</span>
      {% if site.author.googlescholar %}<a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener noreferrer">Scholar</a>{% endif %}
      <span>&middot;</span>
      {% if site.author.github %}<a href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener noreferrer">GitHub</a>{% endif %}
      <span>&middot;</span>
      {% if site.author.linkedin %}<a href="https://www.linkedin.com/in/{{ site.author.linkedin }}" target="_blank" rel="noopener noreferrer">LinkedIn</a>{% endif %}
    </div>
    <div class="hero__contact">
      yi-ji-mkt [at] connect.hku.hk<br>
      Office: Room 1326, K.K. Leung Building
    </div>
  </div>

  <div class="hero__bio">
    <p>
      I am a third-year Ph.D. student in Quantitative Marketing at HKU Business School, the University of Hong Kong,
      where I am fortunate to be advised by
      <a href="https://www.shanhhuang.com/" target="_blank" rel="noopener noreferrer">Prof. Shan Huang</a>.
    </p>
    <p>
      My research lies at the intersection of artificial intelligence, marketing, and computational social science,
      with a particular focus on AI applications in marketing and the economics of AI. Methodologically, I combine
      large language models, machine learning, and large-scale field experiments to study how AI shapes
      decision-making, consumer behavior, and market dynamics.
    </p>
    <p>
      My work bridges academic research and real-world practice through close collaborations with industry
      practitioners at leading technology companies and emerging startups, aiming to develop research that is
      both academically rigorous and practically impactful.
    </p>
    <p>
      I have worked as a research and data science intern at ByteDance, Tencent, and WeChat, as well as a consultant
      at DataWake AI. Before HKU, I earned dual bachelor's degrees in Computer Science and Economics from the
      Chinese University of Hong Kong.
    </p>
  </div>
</section>
