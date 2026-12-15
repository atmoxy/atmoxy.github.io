---
layout: default
width: wide
title: All Questions
description: Search and browse every question on Atmoxy, grouped by topic.
---

# All Questions

<input id="q-search" type="search" placeholder="Search questions… e.g. cyclone, salt, radiation" autocomplete="off">
<ul id="search-results" class="q-list"></ul>

{% assign sorted = site.questions | sort: "date" | reverse %}
{% assign groups = sorted | group_by: "category" %}

<div id="all-questions">
{% for group in groups %}
  <h2>{{ group.name }}</h2>
  <ul class="q-list">
    {% for q in group.items %}
    <li>
      <a href="{{ q.url | relative_url }}">{{ q.title }}</a>
      <span class="level">{{ q.level }}</span>
      <p>{{ q.short_answer | truncate: 160 }}</p>
    </li>
    {% endfor %}
  </ul>
{% endfor %}
</div>

<script>
(function () {
  var input = document.getElementById('q-search');
  var results = document.getElementById('search-results');
  var all = document.getElementById('all-questions');
  var data = null;
  function esc(s) {
    return String(s || '').replace(/[&<>"]/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c];
    });
  }
  function render(text) {
    var words = text.toLowerCase().split(/\s+/).filter(Boolean);
    if (!words.length) { results.innerHTML = ''; all.style.display = ''; return; }
    all.style.display = 'none';
    var hits = data.filter(function (d) {
      var hay = (d.title + ' ' + d.short + ' ' + (d.tags || []).join(' ') + ' ' + d.category + ' ' + d.content).toLowerCase();
      return words.every(function (w) { return hay.indexOf(w) !== -1; });
    });
    results.innerHTML = hits.length
      ? hits.map(function (d) {
          return '<li><a href="' + d.url + '">' + esc(d.title) + '</a>' +
                 '<span class="level">' + esc(d.category) + '</span>' +
                 '<p>' + esc(d.short) + '</p></li>';
        }).join('')
      : '<li>No questions found. Try a different word.</li>';
  }
  input.addEventListener('input', function () {
    if (data) { render(input.value); return; }
    fetch('/search.json')
      .then(function (r) { return r.json(); })
      .then(function (j) { data = j; render(input.value); });
  });
})();
</script>
