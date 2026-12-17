---
title: "Open Theses"
layout: page
sitemap: false
permalink: /theses/
---

Interested in working at our lab?

## Master of Applied Research

Interested in doing a master's degree at our lab, focusing on cutting-edge speech research?
The [Master of Applied Research (M-APR)](https://www.th-nuernberg.de/einrichtungen-gesamt/in-institute/institut-fuer-leistungselektronische-systeme-elsys/studium/forschungsmaster/) is a research-focused degree program.
At its core are two consecutive research projects (10 ECTS each) followed by a research thesis (30 ECTS).


## Bachelor and Master Theses

Interested in doing a Bachelor's or Master's thesis at our lab?
We currently offer the following topics, grouped by supervising professor:

{% assign theses = site.pages | where: "dir", "/open-theses/" | sort: "title" %}
{% assign matched_urls = "" | split: "" %}

{% for member in site.data.staff_scientific %}
  {% if member.alias and member.info == "Professor" %}
    {% assign member_theses = "" | split: "" %}
    {% for thesis in theses %}
      {% assign is_advisor = false %}
      {% if thesis.advisor.first %}
        {% if thesis.advisor contains member.alias %}{% assign is_advisor = true %}{% endif %}
      {% elsif thesis.advisor == member.alias %}
        {% assign is_advisor = true %}
      {% endif %}
      {% if is_advisor %}
        {% assign member_theses = member_theses | push: thesis %}
        {% assign matched_urls = matched_urls | push: thesis.url %}
      {% endif %}
    {% endfor %}
    {% if member_theses.size > 0 %}
<h4 id="theses-{{ member.alias }}"><a href="/team/#{{ member.alias }}">Prof. {{ member.name }}</a></h4>
<ul>
      {% for thesis in member_theses %}
  <li><a href="{{ thesis.url }}">{{ thesis.title }}</a>{% if thesis.level %} ({{ thesis.level | join: ", " }}){% endif %}</li>
      {% endfor %}
</ul>
    {% endif %}
  {% endif %}
{% endfor %}

{% assign unmatched = "" | split: "" %}
{% for thesis in theses %}
  {% unless matched_urls contains thesis.url %}
    {% assign unmatched = unmatched | push: thesis %}
  {% endunless %}
{% endfor %}
{% if unmatched.size > 0 %}
<h4 id="theses-other">Further Topics</h4>
<ul>
  {% for thesis in unmatched %}
  <li><a href="{{ thesis.url }}">{{ thesis.title }}</a>{% if thesis.level %} ({{ thesis.level | join: ", " }}){% endif %}</li>
  {% endfor %}
</ul>
{% endif %}
