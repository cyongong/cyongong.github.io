<h2 id="publications" style="margin: 2px 0px -15px;"><span id="pub-heading">Selected Publications</span></h2>

<div class="publications">
<div class="pub-controls" style="display:flex;flex-wrap:wrap;gap:8px 10px;align-items:center;margin:0 0 1.8rem;">
<div class="pub-filter pub-scope" style="margin:0;">
  <button type="button" class="active" data-scope="selected">Selected</button>
  <button type="button" data-scope="all">All publications</button>
</div>
<div class="pub-filter pub-branch" style="margin:0;">
  <button type="button" class="active" data-filter="all">All topics</button>
  <button type="button" data-filter="perception">Perception</button>
  <button type="button" data-filter="action">Action</button>
  <button type="button" data-filter="foundation">Foundation</button>
</div>
<span id="pub-scope-note" style="font-size:13px;opacity:.7;">First-author and co-first-author (&#42;) papers</span>
</div>
<ol class="bibliography">

{% for link in site.data.publications.main %}

{% assign lead = link.authors | slice: 0, 22 %}
{% if lead == '<strong>Chaeyoung Jung' or link.authors contains '<strong>Chaeyoung Jung*' %}{% assign sel = 'true' %}{% else %}{% assign sel = 'false' %}{% endif %}
<li data-branch="{{ link.branch }}" data-selected="{{ sel }}"{% if sel == 'false' %} style="display:none"{% endif %}>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    {% if link.image %} 
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" style="width=100;height=40%">
    {% if link.conference_short %} 
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
    {% endif %}
  </div>
  <div class="col-sm-9" style="position: relative;padding-right: 15px;padding-left: 20px;">
      <div class="title"><a href="{{ link.pdf }}">{{ link.title }}</a></div>
      <div class="author">{{ link.authors }}</div>
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    <div class="links">
      {% if link.pdf %} 
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>
      {% endif %}
      {% if link.code %} 
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.page %} 
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
      {% endif %}
      {% if link.bibtex %} 
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
      {% endif %}
      {% if link.notes %} 
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %} 
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>

{% endfor %}

</ol>
</div>

<script>
(function () {
  var scopeButtons = document.querySelectorAll('.pub-scope button');
  var branchButtons = document.querySelectorAll('.pub-branch button');
  var items = document.querySelectorAll('.publications ol.bibliography > li');
  var heading = document.getElementById('pub-heading');
  var note = document.getElementById('pub-scope-note');
  var scope = 'selected';
  var branch = 'all';
  function apply() {
    items.forEach(function (li) {
      var inScope = scope === 'all' || li.getAttribute('data-selected') === 'true';
      var inBranch = branch === 'all' || li.getAttribute('data-branch') === branch;
      li.style.display = (inScope && inBranch) ? '' : 'none';
    });
    if (heading) heading.textContent = scope === 'all' ? 'All Publications' : 'Selected Publications';
    if (note) note.style.display = scope === 'all' ? 'none' : '';
  }
  scopeButtons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      scope = btn.getAttribute('data-scope');
      scopeButtons.forEach(function (b) { b.classList.toggle('active', b === btn); });
      apply();
    });
  });
  branchButtons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      branch = btn.getAttribute('data-filter');
      branchButtons.forEach(function (b) { b.classList.toggle('active', b === btn); });
      apply();
    });
  });
  apply();
})();
</script>
