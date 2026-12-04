---
layout: archive
title: "Research"
permalink: /research/
author_profile: false
---

{% include base_path %}
{% assign papers = site.research | sort: "order" %}

<section class="section-block" style="margin-top: 0;">
  <div class="section-header">
    <h2>Publications</h2>
  </div>
  <div class="research-list">
    {% for paper in papers %}{% if paper.section == "publication" %}{% include research-card.html paper=paper %}{% endif %}{% endfor %}
  </div>
</section>

<section class="section-block">
  <div class="section-header">
    <h2>Working Papers</h2>
  </div>
  <div class="research-list">
    {% for paper in papers %}{% if paper.section == "working" %}{% include research-card.html paper=paper %}{% endif %}{% endfor %}
  </div>
</section>

<section class="section-block">
  <div class="section-header">
    <h2>Work in Progress</h2>
  </div>
  <div class="research-list">
    {% for paper in papers %}{% if paper.section == "wip" %}{% include research-card.html paper=paper %}{% endif %}{% endfor %}
  </div>
</section>
