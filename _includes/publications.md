<h2 id="publications" style="margin: 2px 0px -15px;">Publications</h2>

<div class="publications">
<div class="pub-filter">
  <button type="button" class="active" data-filter="all">All</button>
  <button type="button" data-filter="listen">Listen</button>
  <button type="button" data-filter="streamline">Streamline</button>
  <button type="button" data-filter="act">Act</button>
  <button type="button" data-filter="foundation">Foundation</button>
</div>
<ol class="bibliography">

{% for link in site.data.publications.main %}

<li data-branch="{{ link.branch }}">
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
      {% if link.branch %}<span class="branch-tag branch-{{ link.branch }}">{{ link.branch }}</span>{% endif %}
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
  var buttons = document.querySelectorAll('.pub-filter button');
  var items = document.querySelectorAll('.publications ol.bibliography > li');
  buttons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      var f = btn.getAttribute('data-filter');
      buttons.forEach(function (b) { b.classList.toggle('active', b === btn); });
      items.forEach(function (li) {
        li.style.display = (f === 'all' || li.getAttribute('data-branch') === f) ? '' : 'none';
      });
    });
  });
})();
</script>
