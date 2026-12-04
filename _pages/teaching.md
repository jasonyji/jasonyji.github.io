---
layout: archive
title: "Teaching"
permalink: /teaching/
author_profile: false
---

{% assign courses = site.courses | sort: "order" %}

<section class="section-block" style="margin-top: 0;">
  <div class="section-header">
    <h2>Teaching Assistantship</h2>
  </div>
  <div class="research-list">
    {% for course in courses %}{% if course.section == "ta" %}{% include course-card.html course=course %}{% endif %}{% endfor %}
  </div>
</section>
