---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
description: "CV of William J. Zeng: education, work experience, skills, and publications."
redirect_from:
  - /resume
---

{% include base_path %}

<p class="print-only"><strong>{{ site.author.name }}</strong> | {{ site.author.email }} | {{ site.url }}</p>

<button type="button" class="btn btn--inverse no-print" onclick="window.print()">Print / save as PDF</button>

Education
======
* B.S. in computer science, economics, and math, University of Wisconsin, Madison, 2021-2024

Work experience
======
* 07/2024-present: Research Analyst @ **Federal Reserve Bank of New York** (New York City, NY)
  * Work on the Forecasting and International Studies Teams
  * Two-part *Liberty Street Economics* series on global inflation trends ([part one](https://libertystreeteconomics.newyorkfed.org/2025/02/global-trends-in-u-s-inflation-dynamics/), [part two](https://libertystreeteconomics.newyorkfed.org/2025/02/supply-and-demand-drivers-of-global-inflation-trends/))

* 06/2023-08/2023: Summer Intern @ **Center for Indian Country Development, Federal Reserve Bank of Minneapolis** (Minneapolis, MN)
  * Helped compile the Native Entity Enterprise Dataset ([article](https://www.minneapolisfed.org/article/2025/new-data-showcase-the-breadth-of-tribally-owned-businesses))

* 01/2023-12/2023: Academic Mentor @ **Center for Academic Excellence, UW-Madison** (Madison, WI)
  
Skills
======
* Programming languages
  * Python
  * MATLAB
  * Java
  * R
  * JavaScript

* Tools
  * Git/GitHub
  * Excel
  * PowerPoint
  * \\(\LaTeX\\)

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
<!-- Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul> -->
  
<!-- Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul> -->
  
<!-- Service and leadership
======
* Currently signed in to 43 different slack teams -->
