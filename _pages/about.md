---
permalink: /
title: "About"
author_profile: true
description: "William J. Zeng is a research analyst at the Federal Reserve Bank of New York interested in high-frequency shock identification, international finance, and Indian Country issues."
redirect_from: 
  - /about/
  # - /about.html
---

I'm a research analyst on the Forecasting and International Studies Teams at the Federal Reserve Bank of New York. 

<!-- I worked as a Center for Indian Country Development intern at the Federal Reserve Bank of Minneapolis.  -->

I'm interested in high-frequency shock identification, international finance, and Indian Country issues.

## Selected writing

{% for post in site.publications %}
* [{{ post.title }}]({{ post.link }}), *{{ post.venue }}*, {{ post.date | date: "%B %Y" }}
{%- endfor %}

See also my [blog](/blog/), [personal projects](/personal_projects/), and [CV](/cv/).
