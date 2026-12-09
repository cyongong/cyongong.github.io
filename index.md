---
layout: homepage
---

<nav class="page-nav" aria-label="Sections">
  <a href="#about-me">About</a>
  <a href="#research-direction">Research</a>
  <a href="#work-experience">Experience</a>
  <a href="#education">Education</a>
  <a href="#news">News</a>
  <a href="#publications">Publications</a>
</nav>

## About Me

<p style="font-size: 16px;">
I am Chaeyoung Jung, a second-year Ph.D. student at KAIST advised by Professor
<a href="https://mm.kaist.ac.kr/joon/">Joon Son Chung</a>. I interned at Meta Reality Labs in 2026.
</p>

## Research Direction

<p style="font-size: 16px;">
My research goal is to build <strong>embodied agents that understand and act on the world through sound</strong>. A camera sees only what is in front of it, while sound arrives from everywhere, so hearing is often what tells an agent that something needs its attention. I view this as two linked problems: <strong>perceiving audio faithfully</strong>, and <strong>deciding what to do about it</strong>. My work addresses both sides, making Omni-LLMs truly use what they hear in real time, and connecting that perception to timely action.
</p>

<p style="font-size: 16px;">
In more concrete terms, I am interested in omni-modal LLMs, streaming and proactive assistants, and audio-driven action for egocentric and embodied agents.
</p>

## Work Experience
- Research Intern at **Meta Reality Labs**, Menlo Park, CA (2026.06 - 2026.11)
  - Supervised by <a href="https://scholar.google.com/citations?user=cPtgl3wAAAAJ&hl=en&oi=ao">Zhaojiang Lin</a>
- Intern at **Samsung Electronics**, Hwaseong, South Korea (2021.09 - 2022.02)

## Education
- Korea Advanced Institute of Science and Technology (**KAIST**), South Korea  (2025 - Present)
  - Ph.D in Electrical Engineering (advisor: Prof. Joon Son Chung) 
- Korea Advanced Institute of Science and Technology (**KAIST**), South Korea  (2023 - 2025)
  - M.S in Electrical Engineering (advisor: Prof. Joon Son Chung) 
- Korea Advanced Institute of Science and Technology (**KAIST**), South Korea  (2018 - 2023)
  - B.S in Electrical Engineering 

## News

- **[Sep. 2026]** One paper is accepted to EMNLP findings 2026.
- **[May. 2026]** One paper is accepted to ICML 2026.
- **[Jan. 2026]** One paper is accepted to ICASSP 2026.
- **[Sep. 2025]** One paper is accepted to NeurIPS 2025.
- **[May. 2025]** Two papers are accepted to Interspeech 2025.
- **[Mar. 2025]** I started Ph.D course in <a href="https://mm.kaist.ac.kr">MMAI</a>, KAIST!

{% include_relative _includes/publications.md %}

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
