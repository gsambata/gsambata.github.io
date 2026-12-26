---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

<div class="home-hero">
  <p class="home-hero__eyebrow">Chargée de Recherche, Inria &amp; University of Strasbourg</p>
  <h1 class="home-hero__title">Giulia Sambataro</h1>
  <p class="home-hero__tagline">Numerical analysis, model order reduction, and scientific computing</p>
</div>

I am a permanent researcher (*Chargée de Recherche*) at [Inria Nancy Grand Est](https://www.inria.fr/fr/centre-inria-universite-lorraine) and the [IRMA laboratory](https://irma.math.unistra.fr) of the University of Strasbourg, in the [MACARON](https://www.inria.fr/fr/macaron) team.

I hold a PhD in Applied Mathematics and Scientific Computing from the University of Bordeaux (2019–2022), under the supervision of [Prof. A. Iollo](https://www.math.u-bordeaux.fr/~aiollo/Home.html) and [Dr. T. Taddei](https://www.math.u-bordeaux.fr/~ttaddei/). Before my current position I was a postdoctoral associate at École Nationale des Ponts et Chaussées (CERMICS, MATHERIALS team, with [Prof. V. Ehrlacher](https://team.inria.fr/matherials/team-members/virginie-ehrlacher-galland/)) and at Friedrich-Alexander-Universität Erlangen-Nürnberg (Chair for Dynamics, Control, Machine Learning and Numerics, with [Prof. E. Zuazua](https://dcmln.de)).

<div class="home-links">
  <a class="home-links__btn" href="{{ base_path }}/files/cv.pdf"><i class="fas fa-file-lines" aria-hidden="true"></i> Curriculum Vitae</a>
  <a class="home-links__btn" href="{{ base_path }}/publications/"><i class="fas fa-book" aria-hidden="true"></i> Publications</a>
  <a class="home-links__btn" href="mailto:giulia.sambataro@inria.fr"><i class="fas fa-envelope" aria-hidden="true"></i> Email</a>
</div>

## Research interests

<div class="home-interests">
  <div class="home-interests__item">
    <i class="fas fa-wave-square" aria-hidden="true"></i>
    <h4>Numerical methods for PDEs</h4>
    <p>Projection-based and component-based model order reduction for parametrized, nonlinear systems.</p>
  </div>
  <div class="home-interests__item">
    <i class="fas fa-diagram-project" aria-hidden="true"></i>
    <h4>Multi-physics &amp; domain decomposition</h4>
    <p>Schwarz coupling of heterogeneous and multi-physics problems, thermo-hydro-mechanical systems.</p>
  </div>
  <div class="home-interests__item">
    <i class="fas fa-people-group" aria-hidden="true"></i>
    <h4>Variational inequalities</h4>
    <p>Contact mechanics and crowd motion problems with non-smooth constraints.</p>
  </div>
  <div class="home-interests__item">
    <i class="fas fa-brain" aria-hidden="true"></i>
    <h4>Scientific machine learning</h4>
    <p>Multi-fidelity coupling with neural operators, invertible and neural networks for reduced models.</p>
  </div>
</div>

## Current research

- Projection-based model order reduction for contact problems with V. Ehrlacher (ENPC)
- Schwarz coupling for heterogeneous and multi-physics problems with I. Tezaur (Sandia)
- Multi-fidelity coupling (finite elements and neural operators) with I. Tezaur (Sandia), S. Goswami (Johns Hopkins University)
- Invertible neural networks for efficient reduced numerical models (INFERNO ANR project) with J. Aghili (University of Strasbourg), E. Frank (Inria Nancy Grand Est)
- Neural Galerkin and neural parametrizations with D. Lombardi (Inria Paris), C. Pagliantini (University of Pisa), V. Ehrlacher (ENPC)

## Selected research

<div class="home-research">

<div class="home-research__block">
<h3>Multi-physics problems: component-based model order reduction</h3>

My doctoral thesis was motivated by the storage of high-level radioactive waste in geological media — I collaborated with [Andra](https://www.andra.fr), the French National Agency for Radioactive Waste Management. The Thermo-Hydro-Mechanical (THM) equations model the behaviour of temperature, interstitial water pressure and solid displacement in the proximity of geological repositories. From a mathematical perspective the THM system is coupled, time-dependent and highly nonlinear, and its solution depends on several parameters — geometric configuration (number, distance and size of repositories) or material properties of the medium. The need to solve the model many times for design and assessment justifies component-based parametric model order reduction (CB-pMOR).

In [Iollo et al. 2023](https://www.sciencedirect.com/science/article/pii/S0045782522007423) I proposed a CB-pMOR formulation for stationary problems in nonlinear elasticity. In [Iollo et al. 2023b](https://api.semanticscholar.org/CorpusID:265356225) and in my [PhD thesis](https://theses.hal.science/tel-04006932/document) I extended the CB formulation to time-dependent nonlinear problems with internal variables, solving the THM problem of interest.

<div class="home-figures">
  <figure>
    <img src="files/radioactive_gif.gif" alt="Time evolution of the temperature field in a two-repository configuration" loading="lazy">
    <figcaption>Time evolution of temperature <em>T</em> [K] for a two-repository configuration.</figcaption>
  </figure>
  <figure>
    <img src="files/schwarz.png" alt="Comparison of optimization-based coupling strategies" loading="lazy">
    <figcaption>Our optimization-based method (red) with Gauss–Newton, quasi-Newton and overlapping Schwarz.</figcaption>
  </figure>
</div>
</div>

<div class="home-research__block">
<h3>Multi-particle systems: model order reduction and machine learning</h3>

During my postdoc I adapted recent approaches in nonlinear model reduction to predict solutions of time-dependent, parameterized discrete contact problems, taking crowd motion in the presence of obstacles as the model problem. I explored numerical approaches that combine the reduced-basis method with supervised machine learning techniques. In [Ehrlacher &amp; Sambataro](https://hal.science/hal-04936941v2) I developed a hybrid method that predicts particle velocities and contact forces more accurately and efficiently than traditional approaches.

<figure class="home-figures home-figures--single">
  <video muted loop playsinline preload="metadata" aria-label="Comparison between nonlinear reduced basis reconstruction and high-fidelity solutions">
    <source src="files/nlRBvideo.mp4" type="video/mp4">
  </video>
  <figcaption>Nonlinear reduced-basis (nlRB) reconstruction of positions, with hyper-reduction via the Empirical Interpolation Method (EIM), compared with the high-fidelity (HF) solution.</figcaption>
</figure>
</div>

<div class="home-research__block">
<h3>Schwarz coupling and acceleration for heterogeneous problems</h3>

With I. Tezaur (Sandia National Laboratories) I study relaxation and acceleration strategies in non-overlapping Schwarz alternating methods for coupling heterogeneous and multi-physics problems. See the preprint [On the role of relaxation and acceleration in the non-overlapping Schwarz alternating method for coupling](https://arxiv.org/abs/2603.17143).

</div>

</div>

## Supervision

- PhD student **R. Vivant**, started 1 October 2026, on invertible neural networks for efficient reduced numerical models (INFERNO ANR project), with J. Aghili (University of Strasbourg) and E. Frank (Inria Nancy Grand Est).
- Master (M2) student **N. Mock**, 1 May – 30 July 2025, on nonlinear model order reduction based on deep learning for parametrized transport problems, at Friedrich-Alexander-Universität Erlangen-Nürnberg.

## Selected publications

- G. Gigante, G. Sambataro, C. Vergara (2020). *Optimized Schwarz methods for spherical interfaces with application to fluid-structure interaction*. SIAM Journal on Scientific Computing 42(2), A751–A770.
- A. Iollo, G. Sambataro, T. Taddei (2022). *An adaptive projection-based model reduction method for nonlinear mechanics with internal variables: application to thermo-hydro-mechanical systems*. International Journal for Numerical Methods in Engineering.
- A. Iollo, G. Sambataro, T. Taddei (2023). *A one-shot overlapping Schwarz method for component-based model reduction: application to nonlinear elasticity*. Computer Methods in Applied Mechanics and Engineering 404, 115786.
- V. Ehrlacher, G. Sambataro (2026). *A nonlinear reduced-order model for parametrized variational inequalities: application to crowd motion*. Preprint, [HAL](https://hal.science/hal-04936941v2).
- G. Sambataro, I. Tezaur (2026). *On the role of relaxation and acceleration in the non-overlapping Schwarz alternating method for coupling*. Preprint, [arXiv](https://arxiv.org/abs/2603.17143).

[All publications →]({{ base_path }}/publications/)

## Awards

I received funding through the [SIAM C.H. Robinson Postdoctoral Support Program](https://www.siam.org/publications/siam-news/articles/congratulations-to-the-2025-siam-postdoctoral-support-program-recipients/) for two years (2025–2027), mentored by [Dr. Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur/) (Sandia National Laboratories, Livermore, California).

## Contact

- Email: [giulia.sambataro@inria.fr](mailto:giulia.sambataro@inria.fr)
- Office: UFR de mathématique et d'informatique, 7 rue René Descartes, 67084 Strasbourg Cedex, France
- More on my [CV]({{ base_path }}/files/cv.pdf), [Google Scholar](https://scholar.google.com/citations?user=PURR46sAAAAJ), and [ResearchGate](https://www.researchgate.net/profile/Giulia-Sambataro-2).
