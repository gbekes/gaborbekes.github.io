---
title: "Gábor Békés"
layout: single
author_profile: true
classes: wide
permalink: /
---

<p class="eyebrow">Vienna &middot; Budapest &mdash; Economics &amp; Data Analysis</p>

<p>Gábor Békés is associate professor of economics at <span class="institution-name">Central European University</span> (CEU) in Vienna and senior research fellow at the <span class="institution-name">ELTE KRTK Institute of Economics</span> (Budapest). He is also a research fellow at <span class="institution-name">CEPR</span> and <span class="institution-name">Centro LdA</span>, and an external advisor to the <span class="institution-name">Microsoft AI Economy Institute</span>. He is an applied economist working on firm behavior, international economics, economic geography and organizations, mostly with large firm-, transaction- and person-level microdata. His work has appeared in Management Science, the Journal of International Economics and Economic Policy. With Gábor Kézdi, he wrote the textbook <em>Data Analysis for Business, Economics, and Policy</em> (Cambridge University Press, 2021). He has done policy work for the ECB and the European Commission. He received an MSc in Economics from the LSE in 2000 and his PhD from CEU in 2007. His <span class="institution-name">Data Analysis and AI Lab</span> supports research, produces education materials, and helps link academia and industry.</p>

<p>
  <a href="/assets/pdf/CV_BekesGabor.pdf?v=2026-10" class="btn btn--primary" target="_blank" rel="noopener">Download CV</a>
  <a href="/research/" class="btn">Research</a>
  <a href="/policy/" class="btn">Policy</a>
  <a href="mailto:bekesg@ceu.edu" class="btn">Email</a>
</p>

<div class="content-section">
  <h2>Featured</h2>
  <div class="quiet-grid">
    <div class="quiet-card">
      <h3><a href="https://telex.hu/g7/kozelet/2026/12/01/bekes-gabor-interju-termelekenyseg-cegek-multi-tamogatas-euro" target="_blank" rel="noopener">Amíg a régióban multikat, itthon pályázógépeket termelt ki a gazdaságpolitika</a></h3>
      <p>G7 interview, December 2026 (in Hungarian): productivity, firm subsidies and the euro. A background page lists the research and data behind each point.</p>
      <a href="https://telex.hu/g7/kozelet/2026/12/01/bekes-gabor-interju-termelekenyseg-cegek-multi-tamogatas-euro" class="quiet-link" target="_blank" rel="noopener">Read on G7 &rarr;</a> &middot; <a href="/g7-termelekenyseg-interju/" class="quiet-link">Background &rarr;</a>
    </div>
    <div class="quiet-card">
      <h3><a href="https://matyas-molnar.github.io/files/paris_exhibition.pdf" target="_blank" rel="noopener">What Happens in Paris, Does Not Stay in Paris</a></h3>
      <p>Revise and resubmit at the Journal of International Economics (with Mátyás Molnár and Claudia Steinwender). Hungarian firms at the 1900 Paris World Exhibition: taking part raised the probability of exporting outside Austria-Hungary by 4 to 18 percentage points.</p>
      <a href="https://matyas-molnar.github.io/files/paris_exhibition.pdf" class="quiet-link" target="_blank" rel="noopener">Latest version (PDF) &rarr;</a>
    </div>
    <div class="quiet-card">
      <h3><a href="/ceu-ai-podcast-2026/">Teaching Analytics in the Age of AI</a></h3>
      <p>CEU podcast with Eduardo Ariño de la Rubia (July 2026) on how AI changes what we teach in data analysis, and how. Highlights and transcript.</p>
      <a href="/ceu-ai-podcast-2026/" class="quiet-link">Listen and read &rarr;</a>
    </div>
    <div class="quiet-card">
      <h3><a href="https://www.portfolio.hu/gazdasag/20260615/ha-nem-nonek-meg-a-magyar-cegek-itthon-verik-meg-oket-a-csehek-es-a-lengyelek-839682" target="_blank" rel="noopener">Ha nem nőnek meg a magyar cégek, itthon verik meg őket a csehek és a lengyelek</a></h3>
      <p>Portfolio.hu interview, June 2026 (in Hungarian): restarting a stalled economy, regional expansion as the way out for Hungarian firms, and why AI may widen gaps between countries.</p>
      <a href="https://www.portfolio.hu/gazdasag/20260615/ha-nem-nonek-meg-a-magyar-cegek-itthon-verik-meg-oket-a-csehek-es-a-lengyelek-839682" class="quiet-link" target="_blank" rel="noopener">Read on Portfolio &rarr;</a>
    </div>
  </div>
</div>

<div class="content-section">
  <h2>What's new</h2>
  <ul class="news-list">
    {% for item in site.data.news limit: 5 %}
    <li>
      <span class="news-date">{{ item.date }}</span>
      <span class="news-body"><span class="news-tag">{{ item.tag }}</span> {{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}</span>
    </li>
    {% endfor %}
  </ul>
</div>

{% assign today = site.time | date: "%Y%m%d" | plus: 0 %}
{% assign events_sorted = site.data.events | sort: "date" %}
{% assign upcoming = 0 %}{% for e in events_sorted %}{% assign d = e.date | date: "%Y%m%d" | plus: 0 %}{% if d >= today %}{% assign upcoming = upcoming | plus: 1 %}{% endif %}{% endfor %}
{% if upcoming > 0 %}
<div class="content-section">
  <h2>Coming up</h2>
  <ul class="talks-list">
    {% for e in events_sorted %}{% assign d = e.date | date: "%Y%m%d" | plus: 0 %}{% if d >= today %}
    <li><span class="year-style">{{ e.date | date: "%-d %b %Y" }}</span> &mdash; <strong>{{ e.title }}</strong>{% assign last = e.title | slice: -1 %}{% if last != "?" %},{% endif %} {{ e.venue }}.{% if e.note %} {{ e.note }}{% endif %}{% if e.url %} <a href="{{ e.url }}"{% if e.url contains 'http' %} target="_blank" rel="noopener"{% endif %}>{{ e.link_label | default: "Details" }}</a>{% endif %}</li>
    {% endif %}{% endfor %}
  </ul>
</div>
{% endif %}

<div class="content-section">
  <h2>Research</h2>
  <p>Journal articles, discussion papers and work in progress are listed in reverse chronological order, each tagged by topic.</p>
  <p>
    <a href="/research/" class="btn">All research</a>
    <a href="https://scholar.google.hu/citations?user=Yk5xy7EAAAAJ&amp;hl=hu" class="btn btn--info" target="_blank" rel="noopener">Google Scholar</a>
  </p>
</div>

<div class="content-section">
  <h2>Textbook</h2>
  <div class="book-feature">
    <a href="https://gabors-data-analysis.com" target="_blank" rel="noopener"><img src="/assets/images/textbook-cover.jpg" alt="Cover of Data Analysis for Business, Economics, and Policy by Gábor Békés and Gábor Kézdi" width="180" height="236" loading="lazy"></a>
    <div>
      <p><em>Data Analysis for Business, Economics, and Policy</em> (with Gábor Kézdi), Cambridge University Press, 2021. Used in courses in more than 40 countries.</p>
      <p>
        <a href="https://gabors-data-analysis.com" class="btn" target="_blank" rel="noopener">Textbook site</a>
        <a href="/textbook/" class="btn btn--info">About the book</a>
      </p>
    </div>
  </div>
</div>

<div class="content-section">
  <h2>Teaching</h2>
  <div class="quiet-grid">
    <div class="quiet-card">
      <h3>Data Analysis 1&ndash;4</h3>
      <p>A graduate course sequence at CEU based on the textbook.</p>
      <a href="/teaching/" class="quiet-link">Courses &rarr;</a>
    </div>
    <div class="quiet-card">
      <h3>Data Analysis with AI</h3>
      <p>Open-access upskilling course for economics and social science students.</p>
      <a href="https://gabors-data-analysis.com/ai-course/" class="quiet-link" target="_blank" rel="noopener">Course material &rarr;</a>
    </div>
  </div>
  <p>Asking for a recommendation letter? Please read my <a href="/ref-letter/">reference letter policy</a> first.</p>
</div>

<div class="content-section">
  <h2>Press &amp; interviews</h2>
  <p>Featured in the Boston Globe, Financial Times, Der Standard, and Portfolio. Podcasts and video interviews are on the media page.</p>
  <p><a href="/popular-press/" class="btn btn--small">Media and videos</a></p>
</div>

<div class="content-section">
  <h2>Other</h2>
  <p>Inviting me to dinner? Here is <a href="/my-allium-allergy/">my allium allergy</a>: no onion, garlic or anything else from the onion family, please.</p>
</div>
