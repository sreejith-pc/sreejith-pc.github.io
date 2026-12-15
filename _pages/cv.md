---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Current position
======
* **Postdoctoral researcher**, Institut FOTON, INSA Rennes, France ([start year] – present)
  * Simulation of halide perovskite materials for optoelectronics and photovoltaics
  * Supervisor: Prof. Jacky Even

Education
======
* **Ph.D.**, INSA Rennes (Institut FOTON), University of Rennes, France, 2025
  * Thesis: DFT modelling of III-V semiconductor surfaces and interfaces on silicon
  * Defended 29 October 2025
* **[Master's degree]**, Central University of Punjab, India, 2021
* **[Bachelor's degree]**, University of Calicut, India, 2019

Research interests
======
* Hybrid halide perovskites: electronic structure, interfaces and heterostructures
#* Band alignment at interfaces with semi-empirical DFTB methods
* III-V semiconductors on silicon for photonics, energy harvesting and water splitting
* Electronic-structure methods beyond standard DFT

Skills
======
* First-principles simulations: DFT ([codes you use, e.g. VASP, Quantum ESPRESSO, CP2K])
* Semi-empirical simulations: DFTB ([code, e.g. DFTB+])
* [Programming / scripting: e.g. Python, Bash]
* [Languages: e.g. English, French]

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks and posters
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
