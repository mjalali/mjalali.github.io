---
layout: page
permalink: /publications/
title: publications
description: "*: Equal Contribution"
meta_description: "Publications by Mohammad Jalali (CUHK) at ICML, NeurIPS, CVPR, ICCV, AISTATS, and ISIT on generative models, diffusion guidance, diversity evaluation, and representation alignment."
years: [2026, 2025, 2024, 2023]
nav: true
nav_order: 1
---
<!-- _pages/publications.md -->
<div class="pub-oval-bar" role="region" aria-label="Filter publications">
  <div class="pub-oval-group" role="tablist" aria-label="Filter by topic">
    <button type="button" class="pub-oval-btn active" data-topic="all" role="tab" aria-selected="true"><i class="fas fa-th-large"></i><span>All</span></button>
    <button type="button" class="pub-oval-btn" data-topic="evaluation" role="tab" aria-selected="false"><i class="fas fa-chart-line"></i><span>Evaluation &amp; Diversity</span></button>
    <button type="button" class="pub-oval-btn" data-topic="guidance" role="tab" aria-selected="false"><i class="fas fa-compass"></i><span>Guidance &amp; Generation</span></button>
    <button type="button" class="pub-oval-btn" data-topic="representations" role="tab" aria-selected="false"><i class="fas fa-cubes"></i><span>Representations</span></button>
  </div>

  <button type="button" class="pub-oval-btn pub-oval-lead" id="pub-lead-toggle" role="switch" aria-checked="false">
    <span class="pub-oval-dot" aria-hidden="true"></span>
    <span>First / Co-First</span>
  </button>
</div>

<div class="publications">

{%- for y in page.years %}
  <div class="pub-year-group" data-year="{{y}}">
    <h2 class="year">{{y}}</h2>
    {% bibliography -f papers -q @*[year={{y}}]* %}
  </div>
{% endfor %}

</div>

<script>
(function() {
  var topicBtns = Array.prototype.slice.call(document.querySelectorAll('.pub-oval-btn[data-topic]'));
  var leadToggle = document.getElementById('pub-lead-toggle');
  var activeTopic = 'all';
  var firstOnly = false;

  function applyFilters() {
    var groups = document.querySelectorAll('.pub-year-group');

    groups.forEach(function(group) {
      var items = group.querySelectorAll('ol.bibliography > li');
      var shownInGroup = 0;

      items.forEach(function(li) {
        var row = li.querySelector('.row[data-tags]');
        var raw = row ? (row.getAttribute('data-tags') || '') : '';
        var tags = raw.split(',').map(function(t) { return t.trim().toLowerCase(); }).filter(Boolean);

        var matchTopic = (activeTopic === 'all') || (tags.indexOf(activeTopic) !== -1);
        var matchFirst = (!firstOnly) || (tags.indexOf('first') !== -1);
        var visible = matchTopic && matchFirst;

        var wasHidden = li.style.display === 'none';
        li.style.display = visible ? '' : 'none';
        if (visible && wasHidden) {
          li.classList.remove('pub-fade-in');
          void li.offsetWidth;
          li.classList.add('pub-fade-in');
        }
        if (visible) shownInGroup += 1;
      });

      group.style.display = shownInGroup > 0 ? '' : 'none';
    });
  }

  topicBtns.forEach(function(btn) {
    btn.addEventListener('click', function() {
      activeTopic = btn.getAttribute('data-topic');
      topicBtns.forEach(function(b) {
        var isActive = (b === btn);
        b.classList.toggle('active', isActive);
        b.setAttribute('aria-selected', isActive ? 'true' : 'false');
      });
      applyFilters();
    });
  });

  leadToggle.addEventListener('click', function() {
    firstOnly = !firstOnly;
    leadToggle.classList.toggle('active', firstOnly);
    leadToggle.setAttribute('aria-checked', firstOnly ? 'true' : 'false');
    applyFilters();
  });
})();
</script>
