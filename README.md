<nav class="simple-nav" aria-label="Main menu">
  <a href="/" aria-current="page">Home</a>
  <a href="/#research">Research</a>
  <a href="/teaching.html">Teaching</a>
  <a href="Sudhir_Singh_CV.pdf" target="_blank">CV</a>
</nav>

<div class="home-hero">
<img src="image.jpg" alt="Sudhir K Singh" class="profile-img">

<div class="home-intro">
<p class="welcome">Welcome!</p>

<p>
I am an economist and a postdoctoral researcher at the University of Rochester. My research is in development and labor economics, with a focus on agriculture, environment, health, and gender. I am also a Fellow of the Global Labor Organization (GLO). 
</p>
<p>
Previously, I was an economist and consultant at the World Bank Group, and also consulted for the International Food Policy Research Institute in Washington, D.C. 
</p>

<p>To learn more about my work, please see my <a href="/research.html">research</a> or download my <a href="Sudhir_Singh_CV.pdf" target="_blank">CV</a>.</p>

<p><strong>Contact Information</strong><br>
University of Rochester<br>
Harkness Hall<br>
Rochester, NY</p>
</div>
</div>

<div style="clear: both;"></div>

<h2 id="research"
    style="height:0; padding:0; margin:20px 0; font-size:0;">
</h2>

{% include research_home.md %}

<script src="{{ '/assets/js/toggle.js' | relative_url }}"></script>




<script>
/* Menu underline follows the page: "Home" at the top, "Research" once the papers are in view */
(function () {
  var home = document.querySelector('.simple-nav a[href="/"]');
  var research = document.querySelector('.simple-nav a[href="/#research"]');
  var target = document.getElementById('research');
  var nav = document.querySelector('.simple-nav');
  if (!home || !research || !target || !nav) return;
  function update() {
    var inResearch = target.getBoundingClientRect().top <= nav.offsetHeight + 40;
    if (inResearch) { research.setAttribute('aria-current', 'page'); home.removeAttribute('aria-current'); }
    else { home.setAttribute('aria-current', 'page'); research.removeAttribute('aria-current'); }
  }
  window.addEventListener('scroll', update, { passive: true });
  window.addEventListener('hashchange', update);
  update();
})();
</script>

<div class="site-footer">
  <p>© 2026 Sudhir K. Singh | ssingh45@ur.rochester.edu</p>
</div>

<!--
<div class="simple-nav">
  <a href="/">Home</a> | 
  <a href="/research.html">Research</a> | 
  <a href="/teaching.html">Teaching</a> | 
  <a href="Sudhir_Singh_CV.pdf" target="_blank">CV</a>
</div>
-->
