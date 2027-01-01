---
layout: home
title: Home
# Swap this for your own artwork any time (svg, jpg or png in assets/img/):
banner: /assets/img/banner.svg
---
<section class="banner" style="background-image: url('{{ page.banner | relative_url }}')">
<div class="container">
<span class="label">Department of Mathematics · Indian Institute of Science</span>
<h1>Naveen Maurya</h1>
<span class="rule"></span>
<p class="sub">Algebraic topology, algebraic geometry, and the higher \(K\)-theory that lives between them.</p>
</div>
</section>

<div class="container">

<section class="row-section">
<div class="label">About</div>
<div>
<p class="intro">I am a final-year master's student in mathematics at IISc, working where algebraic topology and algebraic geometry meet: higher algebraic \(K\)-theory, homotopy theory, and the categorical language that organises them.</p>
<p class="intro">My master's thesis is an introduction to higher \(K\)-theory; my bachelor's thesis was on homotopy type theory.</p>
</div>
</section>

<section class="row-section">
<div class="label">Interests</div>
<ol class="index">
<li><span class="t">Algebraic topology</span><span class="d">Homotopy groups, stable and unstable phenomena, spectra.</span></li>
<li><span class="t">Algebraic geometry</span><span class="d">Schemes, cohomology, and the geometry behind \(K\)-theory.</span></li>
<li><span class="t">Higher algebraic \(K\)-theory</span><span class="d">Quillen's constructions; the \(K\)-theory of rings and schemes.</span></li>
<li><span class="t">Homotopy type theory</span><span class="d">Synthetic homotopy theory and univalent foundations.</span></li>
</ol>
</section>

<section class="row-section">
<div class="label">Thesis</div>
<div class="entry">
<div class="t">An Introduction to Higher Algebraic K-Theory</div>
<div class="meta">Master's thesis · IISc · 2027</div>
<p>Higher algebraic \(K\)-theory, from its classical beginnings to Quillen's constructions. <a href="{{ '/writing/' | relative_url }}">More writing →</a></p>
</div>
</section>

<section class="row-section">
<div class="label">Notebook</div>
<div>
<ul class="posts">
{% for post in site.posts limit:4 %}
<li><a class="row" href="{{ post.url | relative_url }}"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%-d %b %Y" }}</time><span><span class="t">{{ post.title }}</span>{% if post.summary %}<div class="s">{{ post.summary }}</div>{% endif %}</span></a></li>
{% else %}
<li class="empty">First post coming soon.</li>
{% endfor %}
</ul>
<p style="margin:1rem 0 0"><a class="more" href="{{ '/blog/' | relative_url }}">All posts →</a></p>
</div>
</section>

</div>
