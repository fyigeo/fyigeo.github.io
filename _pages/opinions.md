---
layout: page
title: მოსაზრებები
permalink: /opinions/
comments: false
---

<p class="opinions-intro">გაეცანი <a href="{{ site.baseurl }}/idea-lab">„იდეების ლაბორატორიის“</a> მონაწილეთა ესეებს საერთაშორისო პოლიტიკისა და უსაფრთხოების შესახებ.</p>

<div class="row opinion-grid">

{% assign opinions = site.opinions | sort: 'order' %}
{% for opinion in opinions %}
{% assign author = site.authors[opinion.author] %}

<div class="col-md-6 mb-4">
<a class="opinion-card" href="{{ site.baseurl }}{{ opinion.url }}">
{% if opinion.image %}<img class="opinion-card-image" src="{{ site.baseurl }}/{{ opinion.image }}" alt="{{ opinion.title }}">{% endif %}
<span class="opinion-card-title">{{ opinion.title }}</span>
<span class="opinion-card-subtitle">{{ opinion.subtitle }}</span>
<span class="opinion-card-footer">
<span class="opinion-card-author">
<img class="opinion-card-avatar" src="{{ site.baseurl }}/{{ author.avatar }}" alt="{{ author.display_name }}">
<span>{{ author.display_name }}</span>
</span>
<span class="opinion-card-more">წაიკითხე <span aria-hidden="true">&#8594;</span></span>
</span>
</a>
</div>

{% endfor %}

</div>
