---
layout: homepage
---

<nav class="page-nav" aria-label="Sections">
  <a href="#about-me">About</a>
  <a href="#research-direction">Research</a>
  <a href="#work-experience">Experience</a>
  <a href="#news">News</a>
  <a href="#publications">Publications</a>
  <a href="#education">Education</a>
  <a href="#selected-awards">Awards</a>
  <a href="#academic-service">Service</a>
  <button type="button" class="theme-toggle" id="theme-toggle" title="Toggle dark mode" aria-label="Toggle dark mode"><i class="fa-solid fa-moon"></i></button>
</nav>

<script>
(function () {
  var KEY = 'theme';
  var btn = document.getElementById('theme-toggle');
  var mq = window.matchMedia('(prefers-color-scheme: dark)');
  var feature = /\(\s*prefers-color-scheme:\s*dark\s*\)/;
  var rules = [];
  function collect(list) {
    for (var i = 0; i < list.length; i++) {
      var rule = list[i];
      if (rule.media && rule.cssRules) {
        if (feature.test(rule.media.mediaText)) rules.push({ rule: rule, original: rule.media.mediaText });
        collect(rule.cssRules);
      }
    }
  }
  for (var i = 0; i < document.styleSheets.length; i++) {
    try { collect(document.styleSheets[i].cssRules); } catch (e) {}
  }
  function stored() {
    try { return localStorage.getItem(KEY); } catch (e) { return null; }
  }
  function isDark() {
    var s = stored();
    return s ? s === 'dark' : mq.matches;
  }
  function apply() {
    var s = stored();
    var dark = isDark();
    rules.forEach(function (r) {
      r.rule.media.mediaText = !s ? r.original : (dark ? r.original.replace(feature, '(min-width: 0px)') : 'not all');
    });
    if (btn) {
      btn.firstElementChild.className = dark ? 'fa-solid fa-sun' : 'fa-solid fa-moon';
      btn.setAttribute('aria-pressed', dark ? 'true' : 'false');
    }
  }
  if (btn) {
    btn.addEventListener('click', function () {
      var next = isDark() ? 'light' : 'dark';
      try {
        if ((next === 'dark') === mq.matches) localStorage.removeItem(KEY);
        else localStorage.setItem(KEY, next);
      } catch (e) {}
      apply();
    });
  }
  if (mq.addEventListener) mq.addEventListener('change', apply);
  apply();
})();
</script>

## About Me

<p style="font-size: 16px;">
I am Chaeyoung Jung, a second-year Ph.D. student at KAIST advised by Professor
<a href="https://mm.kaist.ac.kr/joon/">Joon Son Chung</a>. I interned at Meta Reality Labs in 2026.
</p>

## Research Direction

<p style="font-size: 16px;">
My research goal is to build <strong>embodied agents that understand and act on the world through sound</strong>. A camera sees only what is in front of it, while sound arrives from everywhere, so hearing is often what tells an agent that something needs its attention. I view this as two linked problems: <strong>perceiving audio faithfully</strong>, and <strong>deciding what to do about it</strong>. My work addresses both sides, making Omni-LLMs truly use what they hear in real time, and connecting that perception to timely action.
</p>

<div id="at-home" style="margin: 0 0 20px;">
  <iframe title="At Home with Chaeyoung — interactive spatial audio demo" allow="microphone 'self'" style="display:block;width:100%;height:clamp(530px,64vw,640px);border:0;border-radius:16px;" data-src="/assets/at-home.html"></iframe>
  <noscript>The interactive demo needs JavaScript.</noscript>
</div>
<script>
(function () {
  var demo = document.querySelector('#at-home iframe');
  function loadDemo() {
    demo.src = demo.dataset.src;
  }
  function observeDemo() {
    if (!('IntersectionObserver' in window)) { loadDemo(); return; }
    var observer = new IntersectionObserver(function (entries) {
      if (!entries[0].isIntersecting) return;
      observer.disconnect();
      if ('requestIdleCallback' in window) window.requestIdleCallback(loadDemo, {timeout: 650});
      else loadDemo();
    }, {rootMargin: '140px 0px'});
    observer.observe(demo);
  }
  if (document.readyState === 'complete') observeDemo();
  else window.addEventListener('load', observeDemo, {once: true});
})();
</script>

<p style="font-size: 16px;">
I am always happy to connect with people working on related problems, so feel free to reach out by email!
</p>

## Work Experience
- Research Intern at **Meta Reality Labs**, Menlo Park, CA (2026.06 - 2026.11)
  - Supervised by <a href="https://scholar.google.com/citations?user=cPtgl3wAAAAJ&hl=en&oi=ao">Zhaojiang Lin</a>
- Intern at **Samsung Electronics**, Hwaseong, South Korea (2021.09 - 2022.02)

## News

- **[Sep. 2026]** One paper is accepted to EMNLP findings 2026.
- **[May. 2026]** One paper is accepted to ICML 2026.
- **[Jan. 2026]** One paper is accepted to ICASSP 2026.
- **[Sep. 2025]** One paper is accepted to NeurIPS 2025.
- **[May. 2025]** Two papers are accepted to Interspeech 2025.
- **[Mar. 2025]** I started Ph.D course in <a href="https://mm.kaist.ac.kr">MMAI</a>, KAIST!

{% include_relative _includes/publications.md %}

## Education
- Korea Advanced Institute of Science and Technology (**KAIST**), South Korea  (2025 - Present)
  - Ph.D in Electrical Engineering (advisor: Prof. Joon Son Chung) 
- Korea Advanced Institute of Science and Technology (**KAIST**), South Korea  (2023 - 2025)
  - M.S in Electrical Engineering (advisor: Prof. Joon Son Chung) 
- Korea Advanced Institute of Science and Technology (**KAIST**), South Korea  (2018 - 2023)
  - B.S in Electrical Engineering 

## Selected Awards
- **1st Place (Winner)** in the Audio Track and 4th Place in the Audio-Visual Track, NIST Speaker Recognition Evaluation (SRE) 2024, as part of the I4U consortium (in collaboration with **Microsoft Italy** and others)

{% include_relative _includes/services.md %}

<script>
(function () {
  var links = Array.prototype.slice.call(document.querySelectorAll('.page-nav a'));
  var targets = links.map(function (a) { return document.querySelector(a.getAttribute('href')); });
  function update() {
    var current = 0;
    targets.forEach(function (el, i) {
      if (el && el.getBoundingClientRect().top <= 100) current = i;
    });
    if (window.innerHeight + window.pageYOffset >= document.documentElement.scrollHeight - 2) current = links.length - 1;
    links.forEach(function (a, i) { a.classList.toggle('is-active', i === current); });
  }
  window.addEventListener('scroll', update, { passive: true });
  window.addEventListener('resize', update);
  update();
})();
</script>
