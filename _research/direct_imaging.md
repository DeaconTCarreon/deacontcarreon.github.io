---
title: "Predicting the Orbits of Directly Imaged Exoplanets using orbitize!"
excerpt: "(Fall 2026 - Present). An ongoing research project I am working on with Courtney Dressing that creates a mock data set with exoplanet parameters, and uses the orbitize! package to predict it's orbit. (A star's light being blocked out to observe the faint reflected light of an orbiting planet to the right. Image Credit: NASA's Goddard Space Flight Center Conceptual Image Lab)<br/><img src='/images/Direct Imaging.png'>"
collection: research
type: "research"
permalink: /research/exoplanet-direct-imaging
venue: "Astronomy"
location: "UC Berkeley"
---

<img src="/images/Direct Imaging.png" alt="Direct Imaging" style="display: block; margin: 0 auto; width: 100%; max-width: 1200px; border-radius: 10px; margin-bottom: 20px;">

NOTE: This project is active and ongoing, so this page will be subject to change and updates in the future as my work progresses.

This project was started when I was part of an exoplanet journal club in Fall 2026, led by Courtney Dressing. Starting off, I was introducted to the [orbitize!](https://orbitize.readthedocs.io/en/orbitize-manual/#) package, which was created by [Sarah Blunt et al (2019)](https://ui.adsabs.harvard.edu/abs/2019arXiv191001756B/abstract) It takes in separation and position, and uses these to run an MCMC which plots fitted orbits of the exoplanet data.

Separation, measured in miliarcseconds, is the angular separation between the exoplanet and star viewed
from Earth, and position, measured in degrees, is the angular position of the exoplanet around its host star.

My current progress is that I am creating a pipeline that takes in exoplanet parameters and generates a mock data separation vs position data table. The goals of this project is to predict what the orbits of directly
imaged exoplanets could look like, and compare this to how they might actually appear from observations.