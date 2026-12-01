---
layout: default
title: Home
---
{%- assign featured = site.data.work | where: "featured", true -%}

<section class="wrap hero" aria-labelledby="hero-title">
  <div class="hero__main">
    <p class="eyebrow"><span class="status-dot" aria-hidden="true"></span>{{ site.availability }}</p>
    <h1 id="hero-title">{{ site.headline }}</h1>
    <p class="lede">{{ site.lede }}</p>
    <div class="hero__actions">
      <a class="btn btn--primary" href="#work">See the work <span aria-hidden="true">↓</span></a>
      <a class="btn btn--ghost" href="mailto:{{ site.email }}">Email me</a>
      {%- if site.cv_link != "" %}
      <a class="btn btn--ghost" href="{{ site.cv_link }}">CV <span aria-hidden="true">↗</span></a>
      {%- endif %}
    </div>
  </div>

  <aside class="card hero__card" aria-label="About">
    <div class="hero__id">
      <img src="{{ site.avatar | relative_url }}" alt="Portrait of {{ site.title }}" width="64" height="64" loading="eager">
      <div>
        <p class="hero__name">{{ site.title }}</p>
        <p class="muted small">{{ site.position }}</p>
      </div>
    </div>
    {%- assign now = site.data.experience | first %}
    <dl class="kv">
      <div><dt>Now</dt><dd>Master's thesis, <a href="{{ now.url }}" rel="noopener">{{ now.org }}</a>: embedded runtime generation</dd></div>
      <div><dt>Before</dt><dd>Platform at anynines, backend at 10Pearls</dd></div>
      <div><dt>Based</dt><dd>{{ site.location }}</dd></div>
    </dl>
    <div class="social">
      <a href="{{ site.github_link }}" rel="noopener" aria-label="GitHub">{% include icon.html name="github" %}</a>
      <a href="{{ site.linkedin }}" rel="noopener" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>
      <a href="mailto:{{ site.email }}" aria-label="Email {{ site.email }}">{% include icon.html name="mail" %}</a>
    </div>
  </aside>
</section>

<section class="wrap proof" aria-label="At a glance">
  <ul>
    {%- for p in site.proof %}
    <li><span class="proof__v">{{ p.value }}</span><span class="proof__l">{{ p.label }}</span></li>
    {%- endfor %}
  </ul>
</section>

<section class="wrap section" id="work" aria-labelledby="work-title">
  <div class="section__head">
    <p class="eyebrow">01 · Selected work</p>
    <h2 id="work-title">Problems I've solved, and what changed afterwards</h2>
  </div>
  <div class="cases">
    {%- for c in featured %}{% include case.html case=c %}{% endfor %}
  </div>
  <p class="section__more"><a href="{{ '/projects/' | relative_url }}">All {{ site.data.work | size }} case studies <span aria-hidden="true">→</span></a></p>
</section>

<section class="wrap section" id="experience" aria-labelledby="exp-title">
  <div class="section__head">
    <p class="eyebrow">02 · Experience</p>
    <h2 id="exp-title">Where I've shipped</h2>
  </div>
  <ol class="ledger">
    {%- for e in site.data.experience %}
    <li class="ledger__row">
      <p class="ledger__date mono">{{ e.dates }}</p>
      <div>
        <h3>{{ e.role }} <span class="muted">·</span> {% if e.url %}<a href="{{ e.url }}" rel="noopener">{{ e.org }}</a>{% else %}{{ e.org }}{% endif %}</h3>
        <p>{{ e.note }}</p>
      </div>
      <p class="ledger__place mono">{{ e.place }}</p>
    </li>
    {%- endfor %}
  </ol>

  <div class="split">
    <div>
      <h3 class="sub-h">Education</h3>
      <ul class="plain">
        {%- for ed in site.data.education %}
        <li><strong>{{ ed.degree }}</strong>, <a href="{{ ed.url }}" rel="noopener">{{ ed.school }}</a> <span class="mono muted small">{{ ed.dates }}</span><br><span class="muted">{{ ed.note }}</span></li>
        {%- endfor %}
      </ul>
    </div>
    <div>
      <h3 class="sub-h">Toolkit</h3>
      <dl class="kv kv--wide">
        <div><dt>Languages</dt><dd>Python, Ruby, Elixir, TypeScript, Go, Rust, SQL, Bash</dd></div>
        <div><dt>Frameworks</dt><dd>FastAPI, Flask, NestJS, Odoo, Ecto, SQLModel, Pydantic</dd></div>
        <div><dt>Cloud &amp; ops</dt><dd>AWS (ECS, API Gateway, Lambda, SQS, S3, KMS, Glue), Docker, Concourse CI, BOSH, Linux</dd></div>
        <div><dt>Data</dt><dd>PostgreSQL, MongoDB, query tuning, migrations</dd></div>
        <div><dt>Observability</dt><dd>Prometheus, Alertmanager, Graphite</dd></div>
        <div><dt>Spoken</dt><dd>English (C2), German (B1, improving)</dd></div>
      </dl>
    </div>
  </div>
</section>

<section class="wrap" id="contact" aria-labelledby="contact-title">
  <div class="cta">
    <div>
      <p class="eyebrow eyebrow--on-ink">03 · Contact</p>
      <h2 id="contact-title">Need someone to own a backend or platform problem?</h2>
      <p>{{ site.availability }}. Email is the fastest way to reach me.</p>
    </div>
    <div class="cta__actions">
      <a class="btn btn--light" href="mailto:{{ site.email }}">{{ site.email }}</a>
      <a class="btn btn--outline-light" href="{{ site.linkedin }}" rel="noopener">LinkedIn <span aria-hidden="true">↗</span></a>
    </div>
  </div>
</section>
