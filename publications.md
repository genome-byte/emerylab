---
layout: single
title: "Publications"
permalink: /publications/
toc: true
toc_sticky: true
---

{% assign pubs = site.data.publications %}

## Preprints and In Preparation

{% for p in pubs %}{% if p.preprint %}
- {{ p.authors }}. {{ p.year }}. {{ p.title }}. *{{ p.journal }}*.{% if p.doi != "" %} [doi:{{ p.doi }}](https://doi.org/{{ p.doi }}){% endif %}
{% endif %}{% endfor %}
- Miller B, Canessa E, Spake L, Hathout Y, Hanson D, Emery MV. Investigating Unangax̂ Whaling in the Aleutians Using Stable Isotope, ZooMS, and Ancient DNA Techniques. *Alaska Journal of Anthropology*. In preparation.

## Peer-Reviewed Publications

{% for p in pubs %}{% unless p.preprint %}
- {{ p.authors | replace: "Emery MV", "**Emery MV**" | replace: "Emery M,", "**Emery M**," }}. {{ p.year }}. {{ p.title }}. *{{ p.journal }}*{% if p.volume != "" %} {{ p.volume }}{% endif %}{% if p.pages != "" %}: {{ p.pages }}{% endif %}.{% if p.doi != "" %} [doi:{{ p.doi }}](https://doi.org/{{ p.doi }}){% endif %}
{% endunless %}{% endfor %}

## Under Review

- Stark RJ, **Emery MV**, Schwarcz HP, Sperduti A, Bondioli L, Prowse TL. On the Road Again to Portus Romae: Using δ<sup>18</sup>O<sub>c</sub> and <sup>87</sup>Sr/<sup>86</sup>Sr to gauge mobility at Isola Sacra (1st to 3rd c. CE). *Archaeometry*. Under review.

A full and current list is on [ORCID](https://orcid.org/0009-0000-5769-6983).
