@def title = "Felix Wechsler"
@def tags = ["syntax", "code"]

# About 

~~~
<style>
  .intro-row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 2rem;
    margin: 1.5rem 0;
  }
  .intro-photo {
    flex: 0 0 300px;
    text-align: center;
  }
  .intro-photo img {
    width: 100% !important;
    max-width: 300px !important;
    height: auto !important;
    border: none !important;
    padding: 0 !important;
    margin: 0 !important;
    background: none !important;
    box-shadow: none !important;
    border-radius: 0 !important;
  }
  .intro-text {
    flex: 1 1 350px;
  }
  @media (max-width: 700px) {
    .intro-photo { flex-basis: 100%; }
    .intro-photo img { max-width: 260px !important; }
  }
</style>

<div class="intro-row">
  <div class="intro-photo">
    <img src="assets/picture.jpeg" alt="Felix Wechsler">
  </div>
  <div class="intro-text">
    <p>Hi, I'm Felix Wechsler (he/him)! <b>I do sculpting with light</b>: I write code, preferably in <a href="https://julialang.org/">Julia</a>, that shapes light into objects via 3D printing.</p>

    <p>Since 2023, I've been a doctoral candidate in the <a href="https://www.epfl.ch/labs/lapd/">LAPD at EPFL</a>, led by Christophe Moser.
    I develop computational tools for <a href="https://www.youtube.com/watch?v=w6weg4noMIY">tomographic</a> and holographic 3D printing, which prints whole objects in seconds by shaping light inside resin.</p>

    <p><b>I'm also passionate about teaching.</b>
    I prepare pupils for physics competitions with <a href="https://www.orpheus-verein.de/de/">Orpheus e.V.</a> and teach at the <a href="https://jgw-ev.de/">sustainability camp</a>.
    The <a href="https://www.iypt.org/">International Young Physicists' Tournament (IYPT)</a> got me into physics, and I've taken part in it as a <b>participant</b>, a <b>team leader</b> and a <b>juror</b>.
    I also organized the <a href="https://www.gypt.org/">German selection tournament</a> for three years.</p>

    <p>I also help run the <a href="https://go.epfl.ch/julia">Julia EPFL community</a>. In my free time I go <a href="https://www.strava.com/athletes/100197734">cycling</a> (most recently the <a href="https://mallorca312.com/">Mallorca 312</a>), play <a href="https://www.flyhigh.ultimate.ch/">Ultimate Frisbee</a> and juggle. My favourite combination is <a href="https://en.wikipedia.org/wiki/Joggling">joggling</a>: juggling while jogging.</p>

    <p>Feel free to reach out (see bottom of this page)!</p>
  </div>
</div>
~~~


# News
* **[2027]** Our multiscale two-photon and single-photon TVAM printer is now published in [Light: Advanced Manufacturing](https://www.light-am.com/article/doi/10.37188/lam.2027.004)!
* **[December '26]** New preprint on overcoming oxygen depletion in high-cell-density TVAM bioprinting on [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.12.28.777081v1)!
* **[December '26]** Overcoming scattering in high-cell-density TVAM bioprinting is now published in [Advanced Science](https://advanced.onlinelibrary.wiley.com/doi/10.1002/advs.79326)!
* **[October '26]** Red-light TVAM for printing colorless structures in seconds is now published in [Advanced Materials Technologies](https://advanced.onlinelibrary.wiley.com/doi/10.1002/admt.71425)!
* **[August '26]** TVAM-in-a-chip got [published in Wiley Advanced Healthcare Materials](https://advanced.onlinelibrary.wiley.com/doi/full/10.1002/adhm.71504).
* **[July '26]** We released a dual color antagonistic TVAM [preprint](https://chemrxiv.org/doi/abs/10.26434/chemrxiv.15006647/v1).  
* **[July '26]** The Pandoro effect in Tomographic Volumetric Additive Manufacturing is accepted [in Biofabrication!](https://iopscience.iop.org/article/10.1088/1758-5090/ae8a84/meta)
* **[July '26]** I present Holographic printing at SIGGRAPH in LA in July 2026: [Single-View Holographic Volumetric 3D Printing with Coupled Differentiable Wave-Optical and Photochemical Optimization](https://dl.acm.org/doi/10.1145/3811332)
* **[June '26]** Overprinting with TVAM is now published in [Nature Communications](https://www.nature.com/articles/s41467-026-73477-3) in June 2026!
* **[May '26]** I am visiting Stanford from May until September!
* **[Jan '26]** I am looking for potential postdoctoral positions starting from summer 2027. I am interested in anything around physical & chemical modelling of VAM processes and/or potential bio applications.
* **[Sep '25]** I received the best talk award at [3DAM conference](https://3dam-conference.com/). However, I rejected it because of financial sponsorship by Elsevier. See [here](https://www.linkedin.com/posts/felix-wechsler_i-rejected-an-elsevier-sponsored-best-talk-activity-7431673941246603264-c3uK?utm_source=share&utm_medium=member_desktop&rcm=ACoAAA756JMBrITExbZ2L3rXb4EeHtFzhscC78c) my reasoning.


## Selected Publications


{{pubcard antagonistic_TVAM}}

{{pubcard SHVAM}}

{{pubcard overprinting}}

{{pubcard pandoro}}

{{pubcard TVAM_chip}}

~~~
<div style="margin-bottom: 1em;">
<div class="pub-preview" onclick="window.location='https://rgl.epfl.ch/publications/Nicolet2024Inverse'" style="max-width:100%; cursor:pointer;">
  <img src="/assets/drtvam.jpg" alt="preview" />
  <span class="pub-preview-text">
    <span class="pub-preview-title">Inverse Rendering for Tomographic Volumetric Additive Manufacturing (Dr.TVAM)</span>
    <span class="pub-preview-desc">
      Baptiste Nicolet, <b>Felix Wechsler</b>, Jorge Madrid-Wolff, Christophe Moser, Wenzel Jakob<br>
      <em>ACM Transactions on Graphics (SIGGRAPH Asia), 2024</em><br><br>
      Differentiable rendering framework for TVAM — simulates light scattering in arbitrary resins and computes optimized projection patterns for square vials and scattering media.
    </span>
    <span class="pub-preview-hint">↗ click to read more</span>
  </span>
</div>
</div>
~~~

{{pubcard wave_TVAM}}


## Current Projects 
* Holographic and Tomographic 3D printing
* Optical Wave Propagation
* Phase Microscopy 

##
~~~
<div class="row">
  <div class="container" align="center">
    <a target="_blank" href="https://www.github.com/roflmaostc"><i class="fab fa-github fa-fw fa-2x"></i></a>
    <a target="_blank" href="https://scholar.google.de/citations?user=Mc9KWkgAAAAJ&hl=de&oi=ao"> <i class="ai ai-google-scholar-square ai-2x"></i></a>
    <a target="_blank" href="https://www.linkedin.com/in/felix-wechsler-64319070/"><i class="fab fa-linkedin fa-2x fa-fw"></i></a>
    <a target="_blank" href="https://mailhide.io/e/Un5Rkdt7"><i class="fa fa-envelope fa-2x fa-fw"></i></a>
    <a target="_blank" href="https://matrix.to/#/@wechsler:epfl.ch"><i class="fa fa-matrix-org fa-2x fa-fw"></i></a>
    <a target="_blank" href="https://bsky.app/profile/felixwechsler.bsky.social"><i class="fa-brands fa-bluesky fa-2x fa-fw"></i></a>
  </div> 
</div>
~~~
