---
layout: archive
title: "Coursework"
permalink: /coursework/
author_profile: false
---

{% for group in site.data.coursework %}
<section class="coursework-group">
  <h2 class="coursework-group__title">{{ group.field }}</h2>
  <div class="coursework-grid">
    {% for course in group.courses %}
      <div class="coursework-item">
        <div class="coursework-item__head">
          <span class="coursework-item__title">{{ course.name }}</span>
        </div>
        <div class="coursework-item__meta">
          Instructor{% if course.instructors contains " and " %}s{% endif %}: {{ course.instructors }}
          {% if course.website %}
            <span class="coursework-item__sep">&middot;</span>
            <a class="coursework-item__link" href="{{ course.website }}" target="_blank" rel="noopener noreferrer">Course Website &#8599;</a>
          {% endif %}
        </div>
      </div>
    {% endfor %}
  </div>
</section>
{% endfor %}
