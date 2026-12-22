---
title: Publications
permalink: /publications/
---

{% assign newest_first = site.publications | sort: "date" | reverse %}

## Journal Articles

{% include papers.html from=newest_first category="journals" %}

## Conference Papers

{% include papers.html from=newest_first category="conferences" %}

## Consortium Articles

{% include papers.html from=newest_first category="consortium" %}
