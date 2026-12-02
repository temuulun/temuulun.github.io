---
layout: page
title: "BJJ <3"
permalink: /bjj/
nav: false
_styles: >
  .post-title,
  .post-description {
    display: none;
  }
  .bjj-columns {
    display: grid;
    grid-template-columns: 2fr 3fr 2fr;
    column-gap: 2rem;
    align-items: start;
  }
  .bjj-columns .bjj-text {
    padding-left: 16.67%;
    padding-right: 16.67%;
  }
  .bjj-title {
    font-size: 1.25rem;
    font-weight: 500;
    margin: 0 0 0.5em;
  }
  .bjj-text p {
    font-size: 0.85rem;
    line-height: 1.55;
    color: var(--global-text-color);
    margin-bottom: 0.75rem;
  }
  @media (max-width: 768px) {
    .bjj-columns {
      grid-template-columns: 1fr;
      row-gap: 1.5rem;
    }
    .bjj-columns .bjj-text {
      padding-left: 0;
      padding-right: 0;
    }
  }
---

<div class="bjj-columns">
  <div>
    {% include figure.liquid path="assets/img/euros2026.jpg" class="img-fluid" %}
  </div>
  <div class="bjj-text">
    <h3 class="bjj-title">Come train with us!</h3>
    <p>Every Friday 18:00.</p>
  </div>
  <div>
    <iframe
      src="https://www.instagram.com/fightclub.bjj/embed"
      height="480"
      frameborder="0"
      scrolling="no"
      allowtransparency="true"
      style="width: 100%; max-width: 400px; border: none; overflow: hidden; display: block; margin: 0 auto;"
    ></iframe>
  </div>
</div>
