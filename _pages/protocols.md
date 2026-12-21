---
layout: default
permalink: /protocols/
title: Protocols
---

<div class="wiki-wrap protocol-index">
  <header class="protocol-index__header">
    <h1>Protocols</h1>
    <p>Lab protocols from The Shields Lab — built for use at the bench and shared with the microbiology community. <span class="protocol-index__count">{{ site.protocols.size }} protocols</span></p>
  </header>

  <div class="protocol-controls">
    <input type="search" id="protocol-search" class="protocol-search" placeholder="Search protocols (e.g., plasmid, miniprep, DNA)..." aria-label="Search protocols">
    <div class="protocol-filters" id="protocol-filters">
      <button type="button" class="protocol-filter-btn is-active" data-category="all">All ({{ site.protocols.size }})</button>
      {% assign grouped_pills = site.protocols | group_by: "category" | sort: "name" %}
      {% for gp in grouped_pills %}
        {% assign gp_name = gp.name | default: "General" %}
        <button type="button" class="protocol-filter-btn" data-category="{{ gp_name | downcase | escape }}">{{ gp_name }} ({{ gp.items.size }})</button>
      {% endfor %}
    </div>
  </div>

  <div id="protocol-groups">
    {% assign grouped = site.protocols | group_by: "category" | sort: "name" %}
    {% for group in grouped %}
      {% assign group_name = group.name | default: "General" %}
      <section class="protocol-group" data-group-category="{{ group_name | downcase | escape }}">
        <h2 class="protocol-group__title">{{ group_name }}</h2>
        <ul class="protocol-list">
          {% assign sorted_items = group.items | sort: "title" %}
          {% for proto in sorted_items %}
            <li class="protocol-item"
                data-title="{{ proto.title | downcase | escape }}"
                data-summary="{{ proto.summary | downcase | escape }}"
                data-category="{{ group_name | downcase | escape }}">
              <a class="protocol-card" href="{{ proto.url | relative_url }}">
                <div class="protocol-card__top">
                  <span class="protocol-card__title">{{ proto.title }}</span>
                  {% if proto.updated %}
                    <span class="protocol-card__date">Updated {{ proto.updated | date: "%b %-d, %Y" }}</span>
                  {% endif %}
                </div>
                {% if proto.summary %}
                  <p class="protocol-card__summary">{{ proto.summary }}</p>
                {% endif %}
              </a>
            </li>
          {% endfor %}
        </ul>
      </section>
    {% endfor %}
  </div>

  <p id="protocol-empty" class="protocol-empty" hidden>No matching protocols found.</p>
</div>

<script>
(function () {
  var searchInput = document.getElementById('protocol-search');
  var filterBtns = document.querySelectorAll('.protocol-filter-btn');
  var groups = document.querySelectorAll('.protocol-group');
  var emptyMsg = document.getElementById('protocol-empty');
  var activeCategory = 'all';

  function applyFilters() {
    var query = (searchInput.value || '').trim().toLowerCase();
    var totalVisible = 0;

    groups.forEach(function (group) {
      var items = group.querySelectorAll('.protocol-item');
      var groupVisible = 0;

      items.forEach(function (item) {
        var cat = item.getAttribute('data-category') || '';
        var title = item.getAttribute('data-title') || '';
        var summary = item.getAttribute('data-summary') || '';
        var matchesCat = activeCategory === 'all' || cat === activeCategory;
        var matchesQuery = !query || title.indexOf(query) !== -1 || summary.indexOf(query) !== -1 || cat.indexOf(query) !== -1;

        if (matchesCat && matchesQuery) {
          item.style.display = '';
          groupVisible++;
          totalVisible++;
        } else {
          item.style.display = 'none';
        }
      });

      group.style.display = groupVisible > 0 ? '' : 'none';
    });

    emptyMsg.hidden = totalVisible > 0;
  }

  searchInput.addEventListener('input', applyFilters);

  filterBtns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      filterBtns.forEach(function (b) { b.classList.remove('is-active'); });
      btn.classList.add('is-active');
      activeCategory = btn.getAttribute('data-category');
      applyFilters();
    });
  });
})();
</script>
