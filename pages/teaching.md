---
title: Teaching
permalink: /teaching/
---

Click on any course for information on the syllabus, learning objectives, and teaching evaluations.

{% assign courses = site.teaching | sort: "date" | reverse %}
{% assign venues = courses | map: "venue" | uniq %}
{% for venue in venues %}
<h2>{{ venue }}</h2>
<ul>
{% for course in courses %}{% if course.venue == venue %}
<li><a href="{{ course.url }}">{{ course.title }}</a>, {% if course.category == "graduate" %}Postgraduate{% else %}Undergraduate{% endif %}</li>
{% endif %}{% endfor %}
</ul>
{% endfor %}

## Selected student comments

* "Honestly this was the best seminar I ever joined. The atmosphere was very friendly and entertaining, but also the teaching was quick enough to not be boring. I smiled & laughed a lot and I'm actually convinced it's the first course I would have visited voluntarily even if I did not have to. Also when you said it felt lonely in quarantine I kind of realized that on lonely days for me your entertainment made it go away, so thanks for the teaching but even more for the company! You're awesome!"
* "I just want to say we are so lucky to have you as our teacher! I believe it would be so lucky for your future students to have you as their teacher as well! I really hope you would continue to become a professor one day so that more students can enjoy your teaching. You are just so excellent and talented in teaching. You made everything so clear and much easier to understand. Thank you for all the efforts in saving our microeconomics."
* "I want to thank you for the really great help the past few days in finishing my thesis, I was on the brink of giving up. No matter the outcome, when this is all done, I'm buying you a beer."
