---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>

/* =========================
   Main page layout
   ========================= */

.page {
  max-width: none !important;
  width: auto !important;
  margin-left: 260px !important;
  margin-right: 3rem !important;
  padding-right: 0 !important;
}

.page__inner-wrap,
.archive {
  max-width: none !important;
  width: 100% !important;
}

.sidebar {
  opacity: 1 !important;
  z-index: 1;
}

/* =========================
   Home layout
   ========================= */

.home-intro {
  margin-top: 0.5rem;
  margin-bottom: 2rem;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  min-width: 0;
}

.home-top-grid {
  display: grid;
  grid-template-columns: minmax(0, 2.4fr) minmax(260px, 1fr);
  gap: 1.8rem;
  align-items: start;
  width: 100%;
}

.home-card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 18px;
  padding: 1.7rem 1.8rem;
  margin-bottom: 1.4rem;
  box-shadow: 0 2px 10px rgba(15, 23, 42, 0.05);
  transition: all 0.18s ease;
  min-width: 0;
}

.home-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.08);
}

.home-name {
  font-size: 2rem;
  font-weight: 800;
  color: #111827;
  margin-bottom: 0.4rem;
  line-height: 1.2;
}

.home-role {
  font-size: 1.05rem;
  color: #475569;
  line-height: 1.7;
  margin-bottom: 1rem;
}

.home-text {
  color: #475569;
  line-height: 1.9;
  font-size: 1rem;
  margin-bottom: 1rem;
}

.home-text a {
  color: #2563eb;
  text-decoration: none;
  font-weight: 600;
}

.home-text a:hover {
  text-decoration: underline;
}

.home-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.7rem;
  margin-top: 1.2rem;
}

.home-links a {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.5rem 1rem;
  border-radius: 10px;
  border: 1px solid #dbeafe;
  background: #ffffff;
  color: #2563eb;
  font-size: 0.92rem;
  font-weight: 600;
  text-decoration: none !important;
  transition: all 0.15s ease;
}

.home-links a:hover {
  background: #eff6ff;
  border-color: #93c5fd;
  color: #1d4ed8;
}

.home-section-title {
  margin-top: 2.7rem;
  margin-bottom: 1.2rem;
  font-size: 1.8rem;
  font-weight: 800;
  color: #111827;
}

.home-notice {
  background: linear-gradient(135deg, #fff5f7 0%, #fdf2f4 55%, #fff 100%);
  border: 2px solid #800020;
  border-radius: 18px;
  padding: 1.35rem 1.7rem;
  margin-bottom: 1.5rem;
  box-shadow:
    0 4px 18px rgba(128, 0, 32, 0.12),
    0 1px 0 rgba(255, 255, 255, 0.8) inset;
  position: relative;
  overflow: hidden;
}

.home-notice::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 8px;
  height: 100%;
  background: #800020;
}

.home-notice-label {
  font-size: 1.35rem;
  font-weight: 800;
  color: #800020;
  letter-spacing: -0.01em;
  line-height: 1.25;
  margin-bottom: 0.45rem;
  padding-left: 0.35rem;
}

.home-notice-text {
  color: #3f3f46;
  line-height: 1.65;
  font-size: 1.05rem;
  font-weight: 500;
  margin: 0;
  padding-left: 0.35rem;
}

.home-notice-text a {
  color: #2563eb;
  font-weight: 700;
  text-decoration: none;
}

.home-notice-text a:hover {
  text-decoration: underline;
}

/* =========================
   Travels
   ========================= */

.travel-date {
  font-size: 0.82rem;
  font-weight: 800;
  color: #800020;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-bottom: 0.35rem;
}

.travel-title {
  font-size: 1rem;
  font-weight: 700;
  color: #111827;
  line-height: 1.4;
  margin-bottom: 0.25rem;
}

.travel-location {
  color: #64748b;
  font-size: 0.92rem;
  margin-bottom: 0.9rem;
}

.travel-title a {
  color: #111827;
  text-decoration: none;
}

.travel-title a:hover {
  color: #2563eb;
  text-decoration: underline;
}

/* =========================
   Carousels (news and research)
   ========================= */

.home-carousel {
  margin-bottom: 0.4rem;
  min-width: 0;
  max-width: 100%;
}

.home-carousel-viewport {
  overflow: hidden;
  min-width: 0;
  max-width: 100%;
}

.home-carousel-track {
  display: flex;
  align-items: stretch;
  width: 100%;
  min-width: 0;
  transition: transform 0.45s ease;
}

.home-carousel-track > .news-item,
.home-carousel-track > .home-card {
  flex: 0 0 100%;
  width: 100%;
  max-width: 100%;
  min-width: 0;
  margin-bottom: 0;
  box-sizing: border-box;
}

.home-carousel .home-card:hover {
  transform: none;
}

.home-carousel-controls {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.8rem;
  margin-top: 0.95rem;
}

.home-carousel-btn {
  width: 2.25rem;
  height: 2.25rem;
  border-radius: 999px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  color: #800020;
  font-size: 1.4rem;
  line-height: 1;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0;
}

.home-carousel-btn:hover {
  background: #fff5f7;
  border-color: #800020;
}

.home-carousel-dots {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.home-carousel-dot {
  width: 0.55rem;
  height: 0.55rem;
  padding: 0;
  border: 0;
  border-radius: 999px;
  background: #d1d5db;
  cursor: pointer;
}

.home-carousel-dot.is-active {
  width: 1.35rem;
  background: #800020;
}

@media (prefers-reduced-motion: reduce) {
  .home-carousel-track {
    transition: none;
  }
}

.news-item {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 1.1rem 1.35rem;
  box-shadow: 0 2px 10px rgba(15, 23, 42, 0.05);
}

.news-date {
  font-size: 0.78rem;
  font-weight: 800;
  color: #800020;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-bottom: 0.35rem;
}

.news-text {
  color: #475569;
  line-height: 1.7;
  font-size: 1rem;
  margin: 0;
}

.news-text a {
  color: #2563eb;
  text-decoration: none;
  font-weight: 600;
}

.news-text a:hover {
  text-decoration: underline;
}

/* =========================
   Research grid
   ========================= */


/* =========================
   Mobile profile image
   ========================= */

.mobile-profile-img {
  display: none !important;
}

/* =========================
   Responsive fix
   ========================= */

@media (max-width: 1500px) {
  .page {
    margin-left: 320px !important;
    margin-right: 2rem !important;
  }

  .home-top-grid {
    grid-template-columns: minmax(0, 1fr);
  }
}

@media (max-width: 1200px) {
  .sidebar {
    display: none !important;
  }

  .page {
    width: 100% !important;
    max-width: none !important;
    margin-left: 0 !important;
    margin-right: 0 !important;
    padding-left: 2rem !important;
    padding-right: 2rem !important;
  }

  .home-top-grid {
    grid-template-columns: 1fr !important;
  }

  .mobile-profile-img {
    display: block !important;
    width: 150px;
    height: 150px;
    object-fit: cover;
    object-position: center;
    border-radius: 50%;
    border: 4px solid #ffffff;
    box-shadow: 0 0 0 1px #d1d5db;
    margin: 0 auto 1.5rem auto;
  }
}

@media (max-width: 700px) {
  .page {
    padding-left: 1rem !important;
    padding-right: 1rem !important;
  }

  .home-card {
    padding: 1.3rem 1.2rem;
  }

  .home-name {
    font-size: 1.6rem;
  }

  .home-section-title {
    font-size: 1.5rem;
  }
}

</style>

<div class="home-intro">

<div class="home-notice">
  <div class="home-notice-label">On the job market!</div>
  <p class="home-notice-text">
    Seeking an AI/ML for Science postdoc position, starting in Summer / Fall 2027. Here is my <a href="https://drive.google.com/file/d/1u1NpkIptZrqMF3vi0KtcXyNa0nXHukwS/view?usp=sharing">résumé</a>! Feel free to reach out — I'm happy to chat.
  </p>
</div>

<div class="home-top-grid">

<div class="home-card">

<img
  src="{{ site.author.avatar | prepend: '/images/' | relative_url }}"
  alt="{{ site.author.name }}"
  class="mobile-profile-img"
>

<div class="home-name">
Hello!
</div>

<div class="home-role">
สวัสดีครับ (Sawasdee Krub) 🙏
</div>

<div class="home-text">
I am a Ph.D. candidate in Applied Mathematics at the 
<a href="https://cam.cornell.edu/">Center for Applied Mathematics</a>, 
<a href="https://www.cornell.edu/">Cornell University</a>, USA, where I work with 
<a href="https://people.orie.cornell.edu/pfrazier/">Prof. Peter Frazier</a> 
on Bayesian optimization and AI for Science.
</div>

<div class="home-text">
I received a Bachelor’s degree in Mathematics (2017) and a Master’s degree in Applied Mathematics (2020) from 
<a href="https://mahidol.ac.th">Mahidol University</a>, Thailand. 
My master’s thesis focused on Bayesian optimization for set-valued input functions under the supervision of 
<a href="https://sites.google.com/view/tipaluck/">Prof. Tipaluck Krityakierne</a>, 
with co-supervision from 
<a href="https://ginsbourger.github.io">Prof. David Ginsbourger</a> 
during my internship at <a href="https://www.idiap.ch/en/">Idiap Research Institute</a>, Switzerland. 
I also obtained a second Master’s degree in Applied Mathematics from Cornell University in 2024.
</div>

<div class="home-text">
I am a recipient of the DPST scholarship from the 
<a href="https://www.ipst.ac.th/ipsten">Institute for the Promotion of Teaching Science and Technology (IPST)</a>, Thailand, supporting my studies from undergraduate through doctoral levels.
</div>

<div class="home-text">
My research focuses on Bayesian optimization, machine learning, and their applications to scientific problems, including food science, materials design, and chemistry.
</div>

<div class="home-links">
  <a href="mailto:pb482@cornell.edu">✉️ Email</a>
  <a href="/cv/">📄 CV</a>
  <a href="/publications/">📚 Publications</a>
  <a href="/talks/">🎤 Talks</a>
</div>

</div>

<div class="home-card">

<div class="home-name" style="font-size:1.45rem; margin-bottom:1.2rem;">
✈️ Upcoming Travels
</div>

<div class="travel-date">February 5, 2027</div>

<div class="travel-title">
  <a href="https://aimi.cornell.edu/event/ai-mi-fest/">AI-MI Fest</a>
</div>

<div class="travel-location">
Cornell Tech, Roosevelt Island, New York City — poster: When Does Composite Modeling Improve Multi-Objective Bayesian Optimization for Scientific Design?
</div>

</div>

</div>

<div class="home-section-title">
Recent News
</div>

<div class="home-carousel" data-carousel aria-roledescription="carousel" aria-label="Recent news" tabindex="0">
<div class="home-carousel-viewport">
<div class="home-carousel-track">

<div class="news-item">
  <div class="news-date">[November 2026]</div>
  <p class="news-text">
    Our <a href="https://arxiv.org/abs/2611.13565">preprint</a> on investigating composite modeling in multi-objective Bayesian optimization for scientific design is now on arXiv.
  </p>
</div>

<div class="news-item">
  <div class="news-date">[September 2026]</div>
  <p class="news-text">
    My two papers got accepted to the <a href="/publications/">AI4Mat workshop</a> at NeurIPS 2026. See you in Sydney this December!
  </p>
</div>

<div class="news-item">
  <div class="news-date">[September 2026]</div>
  <p class="news-text">
    Our <a href="https://arxiv.org/abs/2609.02126v2">SBOCF preprint</a> on scalable Bayesian optimization for image-based inverse problems in materials characterization is now on arXiv.
  </p>
</div>

<div class="news-item">
  <div class="news-date">[May 2026]</div>
  <p class="news-text">
    Our <a href="https://arxiv.org/abs/2605.06879v2">PULSE preprint</a> on modeling survivorship bias for better protein function prediction is now available.
  </p>
</div>

<div class="news-item">
  <div class="news-date">[November 2025]</div>
  <p class="news-text">
    Our work on Bayesian optimization for phytase formulation design was accepted at <a href="https://www.sciencedirect.com/science/article/pii/S0268005X25012561">Food Hydrocolloids</a> — check it out!
  </p>
</div>

</div>
</div>
<div class="home-carousel-controls">
  <button type="button" class="home-carousel-btn" data-carousel-prev aria-label="Previous news">‹</button>
  <div class="home-carousel-dots" data-carousel-dots></div>
  <button type="button" class="home-carousel-btn" data-carousel-next aria-label="Next news">›</button>
</div>
</div>

<div class="home-section-title">
Research Highlights
</div>

<div class="home-carousel" data-carousel aria-roledescription="carousel" aria-label="Research highlights" tabindex="0">
<div class="home-carousel-viewport">
<div class="home-carousel-track">

<div class="home-card">

<div style="font-size:0.78rem;font-weight:800;letter-spacing:0.18em;text-transform:uppercase;color:#800020;margin-bottom:0.8rem;">
AI for Science
</div>

<div class="home-name" style="font-size:2rem;margin-bottom:1rem;line-height:1.05;">
Materials Characterization
</div>

<div class="home-text">
Developed scalable Bayesian optimization of composite functions for image-based inverse problems, estimating specimen thickness and mistilt from electron microscopy patterns to improve downstream ptychography reconstruction with far fewer expensive simulations.
</div>

<div class="home-links">
<a href="https://arxiv.org/abs/2609.02126v2">🔬 SBOCF</a>
<a href="https://drive.google.com/file/d/1b5RXk11iLWPMxpwldgwxm5vXJ3ZhvA0H/view?usp=sharing">🖼️ Poster</a>
</div>

</div>

<div class="home-card">

<div style="font-size:0.78rem;font-weight:800;letter-spacing:0.18em;text-transform:uppercase;color:#800020;margin-bottom:0.8rem;">
AI for Science
</div>

<div class="home-name" style="font-size:2rem;margin-bottom:1rem;line-height:1.05;">
Protein Function Prediction
</div>

<div class="home-text">
Developed machine learning methods for protein function prediction under heavily biased evolutionary and surveillance data using positive-unlabeled learning and evolutionary modeling.
</div>

<div class="home-links">
<a href="https://arxiv.org/abs/2605.06879v2">🧬 PULSE</a>
</div>

</div>

<div class="home-card">

<div style="font-size:0.78rem;font-weight:800;letter-spacing:0.18em;text-transform:uppercase;color:#800020;margin-bottom:0.8rem;">
AI for Science
</div>

<div class="home-name" style="font-size:2rem;margin-bottom:1rem;line-height:1.05;">
Formulation Design
</div>

<div class="home-text">
Applied Bayesian optimization and machine learning to optimize protein formulation design for improved thermal stability and functionality in food systems.
</div>

<div class="home-links">
<a href="https://www.sciencedirect.com/science/article/pii/S0268005X25012561">🥛 Formulation Design</a>
<a href="https://drive.google.com/file/d/19Fji7tUMNef3ShETxnwBYv8d8hetUHEn/view?usp=sharing">🖼️ Poster</a>
</div>

</div>

<div class="home-card">

<div style="font-size:0.78rem;font-weight:800;letter-spacing:0.18em;text-transform:uppercase;color:#800020;margin-bottom:0.8rem;">
Grey-box Bayesian Optimization
</div>

<div class="home-name" style="font-size:2rem;margin-bottom:1rem;line-height:1.05;">
Function Networks & Partial Evaluations
</div>

<div class="home-text">
Developed Bayesian optimization methods that exploit internal objective-function structure and partial evaluations, substantially improving sample efficiency for expensive scientific optimization problems.
</div>

<div class="home-links">
<a href="https://proceedings.mlr.press/v235/buathong24a.html">🕸️ pKGFN</a>
<a href="https://drive.google.com/file/d/1kZAo7vP_NG7Jtup0JOsjOvGO-OUTZFRW/view?usp=sharing">🖼️ Poster</a>
</div>

</div>

<div class="home-card">

<div style="font-size:0.78rem;font-weight:800;letter-spacing:0.18em;text-transform:uppercase;color:#800020;margin-bottom:0.8rem;">
Kernel Methods
</div>

<div class="home-name" style="font-size:2rem;margin-bottom:1rem;line-height:1.05;">
Set-valued Input Functions
</div>

<div class="home-text">
Developed kernel methods and Bayesian optimization techniques for optimization problems where the inputs are sets rather than fixed-dimensional vectors, enabling black-box optimization over combinatorial and structured domains.
</div>

<div class="home-links">
<a href="https://arxiv.org/abs/1910.04086">🧩 Set-valued BO</a>
</div>

</div>

</div>
</div>
<div class="home-carousel-controls">
  <button type="button" class="home-carousel-btn" data-carousel-prev aria-label="Previous highlight">‹</button>
  <div class="home-carousel-dots" data-carousel-dots></div>
  <button type="button" class="home-carousel-btn" data-carousel-next aria-label="Next highlight">›</button>
</div>
</div>

<div class="home-text" style="text-align:right; margin-top:0.5rem;">
Last updated: <strong style="color:#800020;">November 23, 2026</strong>
</div>

</div>

<script src="{{ '/assets/js/home-carousels.js' | relative_url }}"></script>
