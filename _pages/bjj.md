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
    grid-template-columns: 6fr 4fr;
    column-gap: 2rem;
    align-items: start;
    max-width: 700px;
    margin: 0 auto;
  }
  .bjj-pic,
  .bjj-extra {
    margin-top: 1.5rem;
  }
  .bjj-title {
    font-size: 1.25rem;
    font-weight: 500;
    margin: 0 0 0.5em;
  }
  .bjj-text p,
  .bjj-extra p {
    font-size: 0.85rem;
    line-height: 1.55;
    color: var(--global-text-color);
    margin-bottom: 0.75rem;
  }
  .bjj-insta iframe,
  .bjj-pic img {
    width: 100%;
    max-width: 400px;
    display: block;
    margin: 0 auto;
  }
  @media (max-width: 768px) {
    .bjj-columns {
      grid-template-columns: 1fr;
    }
  }
---

<div class="bjj-columns">
  <div class="bjj-col-left">
    <div class="bjj-text">
      <h3 class="bjj-title">Come train with us!</h3>
      <p> BJJ Competition training for women* </p>
      <p>⏱️: Every Friday 18:00-19:00</p>
      <p>📍: Fenriz Gym Berlin</p>
      <p> A free training session focused on competition prep, from beginners to advanced. We work on both the physical and the mental game. </p>
      <h3 class="bjj-title">...or join us for the events...</h3>
      <p> The gym hosts seminars, workshops, and fight events, for Brazilian Jiujitsu and other martial arts. You will probably see us around in other gyms for women*'s open mats and classes as well! </p>
    </div>
    <div class="bjj-pic">
      {% include figure.liquid path="assets/img/euros2026.jpg" class="img-fluid" %}
    </div>
  </div>
  <div class="bjj-col-right">
    <div class="bjj-insta">
      <iframe
        src="https://www.instagram.com/fightclub.bjj/embed"
        height="480"
        frameborder="0"
        scrolling="no"
        allowtransparency="true"
        style="border: none; overflow: hidden;"
      ></iframe>
    </div>
    <div class="bjj-extra">
      <h3 class="bjj-title">...or book us for some fun!</h3>
      <p> Some of us are athletes and coaches who can offer BJJ seminars and private trainings. Some are experienced in awareness and safety especially in nightlife. Some can DJ and some know a lot about nutrition and working-out. Get in touch and we can always come up with something fun together! 💃</p>
    </div>
  </div>
</div>
