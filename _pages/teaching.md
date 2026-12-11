---
layout: page
permalink: /teaching/
title: teaching
description: Teaching Assistant experience and course materials at CUHK and IUT.
meta_description: "Teaching Assistant experience and course materials by Mohammad Jalali at The Chinese University of Hong Kong (CUHK) and Isfahan University of Technology (IUT)."
nav: true
nav_order: 5
---

### The Chinese University of Hong Kong (CUHK)
*Teaching Assistant, Department of Computer Science and Engineering (2024 – 2026)*

- **CSCI 3320: Fundamentals of Machine Learning** — Spring 2026
- **Advanced Topics in Parallel Computing** — Spring 2025
- **Numerical Optimization** — Fall 2024

---

### Isfahan University of Technology (IUT)
*Teaching Assistant, Department of Electrical and Computer Engineering & Department of Mathematical Sciences (2018 – 2024)*

- **Algorithms of Data Science** *(Graduate)* — Fall 2023
- **Computational Data Mining** *(Graduate)* — Spring 2023
- **Applied Linear Algebra** — Fall 2022, Spring 2021
- **Graph Mining** *(Graduate)* — Spring 2022
- **Computer Networks** — Spring 2022
- **Game Theory** — Fall 2021
- **Formal Languages and Automata** — Spring 2021
- **Advanced Programming** — Spring 2021, Spring 2020

#### Course Materials & Repositories
Below are homework assignments and projects I developed during my teaching assistantships at IUT. Feel free to browse them and reach out if you have any questions.

{% if site.data.repositories.teaching_repos %}
<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.teaching_repos %}
    {% include repository/repo.html repository=repo %}
  {% endfor %}
</div>
{% endif %}
