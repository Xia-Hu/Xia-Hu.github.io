---
title: "Xia Hu"
layout: homelay
sitemap: false
permalink: /
---

### About Me

I am currently a Research Engineer at Google DeepMind. I live in Los Angeles, California.

Prior to joining Google, I obtained my Ph.D. in Computing Science from [Simon Fraser University](https://www.sfu.ca/)
in 2021, advised by Dr. [Jian Pei](https://sites.google.com/view/jpei/jian-peis-homepage). During my doctoral studies,
I also closely worked and collaborated with Dr. [Oliver Schulte](https://www.cs.sfu.ca/~oschulte/). Before
pursuing my Ph.D., I worked as a software engineer at Sogou and Baidu. I obtained my B.E. degree in Computer Science
from the [University of Science and Technology of China](https://en.ustc.edu.cn/) in 2013.

**Research interests:** My research combines theoretical and mathematical perspectives with empirical analysis to address practical problems in machine learning and AI. Currently, I focus on multimodal LLMs, with recent work on capability and failure diagnosis, visual reasoning, and multimodal personalization. I also remain deeply interested in the fundamental understanding of deep model structures, building on my earlier work in model complexity and interpretability.

**Contact me:** amber.hx01@gmail.com

### Work Experiences

<div class="jumbotron">
<ul class="work-list">
{% for member in site.data.work %}
  <li>{{ member.role }} at <b>{{ member.company }}</b> ({{ member.yearStart }} - {{ member.yearEnd }})</li>
{% endfor %}
</ul>
</div>

### Selected Publications

<div class="jumbotron">
{% bibliography --query @inproceedings || @article %}
</div>

### Tutorial

<div class="jumbotron">
{% bibliography --query @tutorial %}
</div>

### Affiliations

<div class="jumbotron">
  <div class="affiliations-bar">
  {% for aff in site.data.affiliation %}<a href="{{ aff.url }}" target="_blank" rel="noopener noreferrer"><img src="{{ site.url }}{{ site.baseurl }}/images/{{ aff.image }}" alt="{{ aff.name }}"/></a>{% endfor %}
  </div>
</div>
