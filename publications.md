---
layout: single
title: "Publications"
permalink: /publications/
header:
  image: /assets/images/lab_hood_prep.jpg
  caption: "Sample preparation in the B-BAD Lab clean room"
toc: true
toc_sticky: true
---

{% assign pubs = site.data.publications %}
\* denotes co-first authorship. Lab members and students in **bold**.

## Under Review

- Miller B, Canessa E, Cozzarelli A, Naveed A, Hathout Y, Shamoon-Pour M, Emery MV. 2026. Paleoproteomic and Stable Isotope Analysis of Unangax̂ Whale Bone Structures Uncovers Human-Cetacean Ecology in the Aleutian Islands, Alaska. *Journal of Archaeological Science: Reports*. Under review.
- Stark RJ\*, Emery MV\*, Schwarcz HP, Sperduti A, Bondioli L, Prowse TL. 2026. Bayesian Modelling of Mobility at Isola Sacra (1st to 3rd c. CE) Using Dental Enamel δ<sup>18</sup>O and <sup>87</sup>Sr/<sup>86</sup>Sr Isotope Data. *Scientific Reports*. Under review.
{% for p in pubs %}{% if p.preprint %}- {{ p.authors }}. {{ p.year }}. {{ p.title }}. *{{ p.journal }}*. Under review.{% if p.doi != "" %} Preprint: [doi:{{ p.doi }}](https://doi.org/{{ p.doi }}){% endif %}
{% endif %}{% endfor %}
## Peer-Reviewed Publications

{% for p in pubs %}{% unless p.preprint %}- {{ p.authors | replace: "Emery MV", "**Emery MV**" | replace: "Emery M,", "**Emery M**," | replace: "Plummer N", "**Plummer N**" | replace: "Cozzarelli A", "**Cozzarelli A**" }}. {{ p.year }}. {{ p.title }}. *{{ p.journal }}*{% if p.volume != "" %} {{ p.volume }}{% endif %}{% if p.pages != "" %}: {{ p.pages }}{% endif %}.{% if p.doi != "" %} [doi:{{ p.doi }}](https://doi.org/{{ p.doi }}){% endif %}
{% endunless %}{% endfor %}

## Book Chapters

- Prowse TL, Stark RJ, **Emery MV**. 2018. Stable Isotope Analysis and Human Migration in the Ancient Mediterranean World. In A. Zerbini and J. Yoo (eds.), *Migration, Diaspora and Identity in the Near East From Antiquity to the Middle Ages*. Ashgate.

## Reports and Reviews

- **Emery MV**. 2025. Review of *The Trouble with Ancient DNA: Telling Stories of the Past with Genomic Science* by Anna Källén. *Ancient History Bulletin Online Reviews*.
- Gilleland SK, **Emery MV**, Lipo CP. 2025. Exploring the Use of Sedimentary DNA for Paleoenvironmental Reconstruction at Poverty Point, Louisiana: Potential and Challenges. Scientific report submitted to the Louisiana Division of Archaeology.

## Software

- **MitoPipe**: fast ancient and forensic whole mitochondrial genome assembly pipeline (Python).
- **MegaPipe**: trimming, merging, alignment, and quality filtering of single- and paired-end ancient, modern, and forensic sequence data (Python).
- **extract_snp**: extraction of captured whole-genome SNPs from next-generation sequencing libraries (Bash).
- **Lazarus**: comprehensive multi-component paleogenomic pipeline (under construction).
- **MAVEN**: Mitochondrial Analysis by Variant Enhancement Network (under construction).

Code is hosted in the [Stone Laboratory GitHub organization](https://github.com/orgs/ACStoneLab/repositories).

A full and current list is on [ORCID](https://orcid.org/0009-0000-5769-6983).
