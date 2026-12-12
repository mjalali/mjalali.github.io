---
layout: page
permalink: /teaching/
title: teaching
description: Workshops, talks, teaching assistant experience, and course materials.
meta_description: "Workshops, invited talks, Teaching Assistant experience, and course materials by Mohammad Jalali at CUHK and IUT."
nav: true
nav_order: 5
---

<div class="teaching-page">

  <section class="teaching-section">
    <h2 class="teaching-section-title">Talks &amp; Workshops</h2>

    <div class="talk-list">
      <div class="talk-card">
        <div class="talk-card-header">
          <div class="talk-title">Theory and Applications of Diffusion Models</div>
          <span class="talk-badge">Course &middot; Instructor &amp; Mentor</span>
        </div>
        <ul class="talk-points">
          <li>Statistical &amp; information-theoretic foundations of forward and reverse diffusion processes</li>
          <li>DDPM vs. DDIM convergence proofs and empirical comparison</li>
          <li>Score-based &amp; conditional diffusion models, architectures, and mentored hands-on projects</li>
        </ul>
      </div>

      <div class="talk-card">
        <div class="talk-card-header">
          <div class="talk-title">Linear Algebra in Computer Science</div>
          <span class="talk-badge">4-Hour Workshop &middot; IUT</span>
        </div>
        <div class="talk-meta">Computer Engineering Scientific Association, Isfahan University of Technology</div>
        <ul class="talk-points">
          <li>Linear operators and Schur, Polar, &amp; SVD decompositions</li>
          <li>PSD matrices, block matrix inequalities, and Schur complements</li>
          <li>
            Research applications: differential clustering (<a href="https://arxiv.org/abs/2405.02700" target="_blank" rel="noopener noreferrer">FINC</a>),
            embedding comparison (<a href="https://proceedings.mlr.press/v267/jalali25a.html" target="_blank" rel="noopener noreferrer">SPEC</a>),
            and dissecting CLIP embeddings (<a href="https://arxiv.org/abs/2412.18645" target="_blank" rel="noopener noreferrer">Scendi</a>)
          </li>
        </ul>
      </div>

      <div class="talk-card">
        <div class="talk-card-header">
          <div class="talk-title">Interpretable Evaluation of Generative Models</div>
          <span class="talk-badge">Talk &middot; Dec 2024</span>
        </div>
        <ul class="talk-points">
          <li>
            Kernel- and entropy-based frameworks for interpretable diversity and novelty evaluation of generative models
            <a class="talk-link" href="https://www.linkedin.com/posts/mjalali_i-will-be-presenting-on-interpretable-evaluation-share-7278513841167097857-74Di/" target="_blank" rel="noopener noreferrer">Post <i class="fas fa-external-link-alt"></i></a>
          </li>
          <li>
            Covered works:
            <a href="https://openreview.net/forum?id=PdZhf6PiAb" target="_blank" rel="noopener noreferrer">RKE</a> (NeurIPS '23),
            <a href="https://openreview.net/forum?id=Ex3rPvEct8" target="_blank" rel="noopener noreferrer">FKEA</a> (NeurIPS '24),
            <a href="https://arxiv.org/abs/2405.02700" target="_blank" rel="noopener noreferrer">FINC</a> (CVPR '25), and
            <a href="https://arxiv.org/abs/2411.02817" target="_blank" rel="noopener noreferrer">Conditional Vendi</a> (AISTATS '26)
          </li>
        </ul>
      </div>
    </div>
  </section>

  <section class="teaching-section">
    <h2 class="teaching-section-title">Teaching Assistant</h2>

    <div class="ta-group">
      <div class="ta-inst-header">
        <div>
          <h3 class="ta-inst-name">The Chinese University of Hong Kong (CUHK)</h3>
          <div class="ta-inst-dept">Department of Computer Science and Engineering</div>
        </div>
        <span class="ta-inst-years">2024 – 2026</span>
      </div>
      <ul class="ta-course-list">
        <li>
          <span class="ta-course-name">CSCI 3320: Fundamentals of Machine Learning</span>
          <span class="ta-course-term">Spring 2026</span>
        </li>
        <li>
          <span class="ta-course-name">Advanced Topics in Parallel Computing</span>
          <span class="ta-course-term">Spring 2025</span>
        </li>
        <li>
          <span class="ta-course-name">Numerical Optimization</span>
          <span class="ta-course-term">Fall 2024</span>
        </li>
      </ul>
    </div>

    <div class="ta-group">
      <div class="ta-inst-header">
        <div>
          <h3 class="ta-inst-name">Isfahan University of Technology (IUT)</h3>
          <div class="ta-inst-dept">Dept. of Electrical &amp; Computer Engineering · Dept. of Mathematical Sciences</div>
        </div>
        <span class="ta-inst-years">2018 – 2024</span>
      </div>
      <ul class="ta-course-list">
        <li>
          <span class="ta-course-name">Algorithms of Data Science <span class="ta-grad-tag">Grad</span></span>
          <span class="ta-course-term">Fall 2023</span>
        </li>
        <li>
          <span class="ta-course-name">Computational Data Mining <span class="ta-grad-tag">Grad</span></span>
          <span class="ta-course-term">Spring 2023</span>
        </li>
        <li>
          <span class="ta-course-name">Applied Linear Algebra</span>
          <span class="ta-course-term">Fall 2022, Spring 2021</span>
        </li>
        <li>
          <span class="ta-course-name">Graph Mining <span class="ta-grad-tag">Grad</span></span>
          <span class="ta-course-term">Spring 2022</span>
        </li>
        <li>
          <span class="ta-course-name">Computer Networks</span>
          <span class="ta-course-term">Spring 2022</span>
        </li>
        <li>
          <span class="ta-course-name">Game Theory</span>
          <span class="ta-course-term">Fall 2021</span>
        </li>
        <li>
          <span class="ta-course-name">Formal Languages and Automata</span>
          <span class="ta-course-term">Spring 2021</span>
        </li>
        <li>
          <span class="ta-course-name">Advanced Programming</span>
          <span class="ta-course-term">Spring 2021, Spring 2020</span>
        </li>
      </ul>
    </div>
  </section>

  <section class="teaching-section">
    <h2 class="teaching-section-title">Course Materials &amp; Repositories</h2>
    <p class="teaching-repo-note">Homework assignments and projects developed during my teaching assistantships at IUT. Feel free to browse and reach out with any questions.</p>

    {% if site.data.repositories.teaching_repos %}
    <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
      {% for repo in site.data.repositories.teaching_repos %}
        {% include repository/repo.html repository=repo %}
      {% endfor %}
    </div>
    {% endif %}
  </section>

</div>
