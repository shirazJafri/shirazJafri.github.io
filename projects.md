---
layout: default
title: Case studies
permalink: /projects/
description: Case studies from Shiraz Jafri's backend, platform and ML work, each with the problem, approach and result.
---

<section class="wrap section section--page" aria-labelledby="page-title">
  <div class="section__head">
    <p class="eyebrow"><a href="{{ '/' | relative_url }}">← Home</a></p>
    <h1 id="page-title">Case studies</h1>
    <p class="lede">Each one covers the problem, what I did, and what changed afterwards.</p>
  </div>
  <div class="cases">
    {%- for c in site.data.work %}{% include case.html case=c %}{% endfor %}
  </div>
</section>
