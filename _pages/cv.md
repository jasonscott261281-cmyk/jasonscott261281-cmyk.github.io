---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Experience

* **Staff Machine Learning Researcher**, NVIDIA
  * Working in Marco Pavone's group on large vision language models and robotics
* **Research Engineer (Computer Vision)**, TRI
  * Two years, prior to graduate study

## Education

* **PhD**, University of Waterloo
* **MSc (Thesis)**, University of Waterloo
* **Undergraduate degree in Computer Science**, Simon Fraser University, 2019
  * Worked on class imbalance
{% if site.publications.size > 0 %}
## Publications

  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% endif %}
