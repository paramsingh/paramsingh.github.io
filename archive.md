---
layout: post
title: Archive
permalink: /archive/
---

For new writing, start with [the log](https://log.param.codes/).

- [Notes](https://notes.param.codes/): Technical notes and things I've been learning.
- [Newsletter back issues](https://newsletter.param.codes/archive): Longer writing on Substack.
- [Diary](/diary): Older personal updates.

## Older blog posts

<section class="post-list">
  <div class="container">
    {% for post in site.posts %}
      {% unless post.next %}
        <h2 class="category-title">{{ post.date | date: '%Y' }}</h2>
      {% else %}
        {% capture year %}{{ post.date | date: '%Y' }}{% endcapture %}
        {% capture nyear %}{{ post.next.date | date: '%Y' }}{% endcapture %}
        {% if year != nyear %}
          <h2 class="category-title">{{ post.date | date: '%Y' }}</h2>
        {% endif %}
      {% endunless %}
      <article class="post-item">
        <span class="post-meta date-label">{{ post.date | date: "%b %d" }}</span>
        <div class="article-title"><a class="post-link" href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a></div>
      </article>
    {% endfor %}
  </div>
</section>
