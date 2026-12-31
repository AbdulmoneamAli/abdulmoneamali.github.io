---
layout: page
title: education
permalink: /education/
nav: true
nav_order: 3
---

<style>
  .ali-education {
    --edu-rule: var(--global-divider-color, rgba(128, 128, 128, .28));
    --edu-mark: 5.5rem;
    line-height: 1.5;
  }
  .ali-education .edu-row {
    display: grid;
    grid-template-columns: var(--edu-mark) minmax(0, 1fr);
    align-items: center;
    gap: 1.5rem;
    padding: 1.3rem 0;
    break-inside: avoid;
  }
  .ali-education .edu-row + .edu-row { border-top: 1px solid var(--edu-rule); }
  .ali-education .edu-row:first-child { padding-top: .25rem; }
  .ali-education .edu-mark {
    display: grid;
    grid-template: minmax(0, 1fr) / minmax(0, 1fr);
    place-items: center;
    width: var(--edu-mark);
    height: calc(var(--edu-mark) * .88);
    background: white;
    border-radius: .38rem;
  }
  .ali-education .edu-mark img {
    display: block;
    min-width: 0;
    width: 100%;
    height: 100%;
    max-height: calc(var(--edu-mark) * .82);
    object-fit: contain;
    box-shadow: none;
    margin: 0;
  }
  .ali-education .edu-mark .edu-crest { width: 72%; }
  .ali-education .edu-school {
    margin: 0 0 .38rem;
    font-size: 1.2rem;
    font-weight: 500;
    line-height: 1.32;
    letter-spacing: normal;
  }
  .ali-education .edu-school a { color: inherit; text-decoration: none; }
  .ali-education .edu-school a:hover,
  .ali-education .edu-school a:focus-visible {
    color: var(--global-theme-color, #b509ac);
    text-decoration: underline;
    text-underline-offset: .18em;
  }
  .ali-education .edu-qualification {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: .25rem 1.2rem;
    margin: 0;
  }
  .ali-education .edu-qualification + .edu-qualification { margin-top: .32rem; }
  .ali-education time, .ali-education .edu-note {
    color: inherit;
    opacity: .78;
    font-size: .925rem;
    font-weight: 400;
  }
  .ali-education time { white-space: nowrap; font-variant-numeric: tabular-nums; }
  .ali-education .edu-training {
    margin: 1.15rem 0 0;
    font-size: 1.6rem;
    font-weight: 400;
    line-height: 1.25;
    break-after: avoid;
  }
  .ali-education .edu-note { margin: .23rem 0 0; }
  @media (max-width: 44rem) {
    .ali-education { --edu-mark: 4rem; }
    .ali-education .edu-row { gap: 1rem; align-items: start; }
    .ali-education .edu-qualification { display: block; }
    .ali-education time { display: block; margin-top: .06rem; }
    .ali-education .edu-qualification + .edu-qualification { margin-top: .65rem; }
    .ali-education .edu-school { font-size: 1.1rem; }
  }
  @media (max-width: 26rem) {
    .ali-education { --edu-mark: 3.35rem; }
    .ali-education .edu-row { gap: .75rem; }
  }
</style>

<div class="ali-education">
  <section class="edu-row" aria-labelledby="edu-charlotte">
    <div class="edu-mark">
      <img src="{{ '/assets/img/education/unc-charlotte.png' | relative_url }}" alt="" width="256" height="197">
    </div>
    <div>
      <h2 class="edu-school" id="edu-charlotte"><a href="https://www.charlotte.edu/">University of North Carolina at Charlotte</a></h2>
      <p class="edu-qualification"><span>Ph.D. in Electrical and Computer Engineering</span> <time datetime="2026-12">December 2026</time></p>
      <p class="edu-qualification"><span>M.Sc. in General Mathematics</span> <time datetime="2025-05">May 2025</time></p>
    </div>
  </section>
  <section class="edu-row" aria-labelledby="edu-nile">
    <div class="edu-mark">
      <img src="{{ '/assets/img/education/nile-university.png' | relative_url }}" alt="" width="256" height="175">
    </div>
    <div>
      <h2 class="edu-school" id="edu-nile"><a href="https://nu.edu.eg/">Nile University, Egypt</a></h2>
      <p class="edu-qualification"><span>M.Sc. in Communication and Information Technology</span> <time datetime="2021-02">February 2021</time></p>
    </div>
  </section>
  <section class="edu-row" aria-labelledby="edu-zagazig">
    <div class="edu-mark">
      <img class="edu-crest" src="{{ '/assets/img/education/zagazig-university.png' | relative_url }}" alt="" width="237" height="256">
    </div>
    <div>
      <h2 class="edu-school" id="edu-zagazig"><a href="https://www.zu.edu.eg/">Zagazig University, Egypt</a></h2>
      <p class="edu-qualification"><span>B.Sc. in Electrical Engineering (Electronics &amp; Communications)</span> <time datetime="2012-05">May 2012</time></p>
    </div>
  </section>
  <h2 class="edu-training" id="professional-training">Professional Training</h2>
  <section class="edu-row" aria-labelledby="edu-iti">
    <div class="edu-mark">
      <img src="{{ '/assets/img/education/iti.png' | relative_url }}" alt="" width="256" height="183">
    </div>
    <div>
      <h3 class="edu-school" id="edu-iti"><a href="https://iti.gov.eg/">Information Technology Institute (ITI), Egypt</a></h3>
      <p class="edu-qualification"><span>Diploma &middot; Wireless Communication Track</span></p>
      <p class="edu-note">Nine-month scholarship from Egypt’s Ministry of Communications and Information Technology</p>
    </div>
  </section>
</div>
