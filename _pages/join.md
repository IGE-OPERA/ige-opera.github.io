---
title: " "
permalink: /join/
layout: opera
---

# Join us

OPERA is a research group at the [Institut des Géosciences de l'Environnement](https://www.ige-grenoble.fr/?lang=en) (IGE), Université Grenoble Alpes & CNRS, in Grenoble, France.

## Open positions

{% assign positions = site.data.positions | where: "status", "open" %}

{% if positions.size > 0 %}
  {% include cards_grid.html items=positions square=true %}
{% else %}
<p class="opera-notice">
  There are no open positions at the moment.
</p>
{% endif %}

## Get in touch

If you would like to do a PhD, a postdoc or an internship with us, get in touch
with the <a href="{{ '/people/' | relative_url }}">team member</a> whose research
is closest to yours — spontaneous applications are welcome. We often cannot
respond to everyone who contacts us, but we read every message.
