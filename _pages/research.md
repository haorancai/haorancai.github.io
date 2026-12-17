---
layout: page
permalink: /research/
title: Research
description: 
nav: true
nav_order: 1
---

<style>
.research-page { --diagram-line: var(--global-text-color-light, #828282); }
.research-page .lead-text { font-size: 1.1rem; line-height: 1.75; max-width: 720px; margin: 1rem 0 2rem; }
.research-diagram-wrapper { display: flex; justify-content: center; margin: 1.5rem auto 3rem; max-width: 780px; }
.research-diagram-wrapper svg { width: 100%; height: auto; }

.sec { margin: 2.8rem 0; }
.sec h3 { font-size: 1.3rem; font-weight: 600; margin-bottom: .6rem; }
.sec h3 .num { color: var(--global-theme-color); margin-right: .5rem; }
.sec .intro { font-size: 1rem; line-height: 1.75; max-width: 720px; }

.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.25rem; margin: 1.2rem 0 1rem; }
.card2 { padding: 1.3rem 1.5rem; border-radius: 6px; border: 1px solid var(--global-divider-color);
         border-top: 3px solid var(--global-theme-color); background: var(--global-card-bg-color); }
.card2 h4 { font-size: 1.02rem; font-weight: 600; margin-bottom: .4rem; }
.card2 p { font-size: .92rem; line-height: 1.65; color: var(--global-text-color-light); margin: 0; }
.tags { display: flex; flex-wrap: wrap; gap: .4rem; margin-top: .6rem; }
.tag { padding: .2rem .6rem; border-radius: 4px; font-size: .78rem; border: 1px solid var(--global-divider-color);
       color: var(--global-text-color-light); }

.selected { font-size: .92rem; }
.selected .h { font-size: .78rem; font-weight: 600; color: var(--global-text-color-light); text-transform: uppercase; letter-spacing: .08em; }
.selected ul { margin: .3rem 0 0; padding-left: 1.1rem; }
.selected li { margin-bottom: .2rem; }
.selected .venue { color: var(--global-text-color-light); }

@media (max-width: 768px) { .cards { grid-template-columns: 1fr; } }
</style>

<div class="research-page">
<p class="lead-text">
My research asks how far natural selection reaches through the <strong>genotype–phenotype map</strong>: how the map structures genetic variation, and what the resulting genetic architecture reveals about selection, from gene expression and genome structure to organismal diversity.
</p>

<div class="research-diagram-wrapper">
<svg viewBox="0 140 760 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Research overview diagram showing bridging themes">

  <!-- ── Row 1: Biological Scale ── -->
  <!--
  <path d="M 130,95 C 250,20 510,20 630,95"
        fill="none" stroke="var(--global-text-color-light, #828282)" stroke-width="1.5" stroke-linecap="round"/>
  <text x="380" y="38" text-anchor="middle" font-size="11" font-weight="600" fill="var(--global-text-color-light, #828282)" letter-spacing="0.1em">BIOLOGICAL SCALE</text>

  <g>
    <rect x="40" y="70" width="180" height="54" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="#FED789" stroke-width="1.5"/>
    <text x="130" y="95" text-anchor="middle" font-size="13" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Molecule</text>
    <text x="130" y="112" text-anchor="middle" font-size="10" fill="var(--global-text-color-light, #828282)">Genome Structure · Regulatory Networks</text>
  </g>

  <g>
    <rect x="290" y="70" width="180" height="54" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="#72874E" stroke-width="1.5"/>
    <text x="380" y="95" text-anchor="middle" font-size="13" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Organism</text>
    <text x="380" y="112" text-anchor="middle" font-size="10" fill="var(--global-text-color-light, #828282)">Pleiotropy · G-P map</text>
  </g>

  <g>
    <rect x="540" y="70" width="180" height="54" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="#023743" stroke-width="1.5"/>
    <text x="630" y="95" text-anchor="middle" font-size="13" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Population</text>
    <text x="630" y="112" text-anchor="middle" font-size="10" fill="var(--global-text-color-light, #828282)">Genetic variance · Fitness landscape</text>
  </g>

  <line x1="220" y1="97" x2="290" y2="97" stroke="var(--global-divider-color, rgba(0,0,0,0.1))" stroke-width="1" stroke-dasharray="4 3"/>
  <line x1="470" y1="97" x2="540" y2="97" stroke="var(--global-divider-color, rgba(0,0,0,0.1))" stroke-width="1" stroke-dasharray="4 3"/>
  -->

  <!-- ── Row 2: Macro ↔ Micro ── -->
  <path d="M 155,240 C 260,175 500,175 605,240"
        fill="none" stroke="var(--global-theme-color)" stroke-width="1.5" stroke-linecap="round"/>
  <text x="380" y="178" text-anchor="middle" font-size="13" font-weight="600" fill="var(--global-theme-color)" letter-spacing="0.1em">EVOLUTIONARY TIME SCALE</text>

  <!-- Microevolution node -->
  <g>
    <rect x="60" y="215" width="190" height="54" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--global-theme-color)" stroke-width="1.5"/>
    <text x="155" y="248" text-anchor="middle" font-size="15" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Microevolution</text>
    <text x="155" y="257" text-anchor="middle" font-size="10" fill="var(--global-text-color-light, #828282)"></text>
  </g>

  <!-- Macroevolution node -->
  <g>
    <rect x="510" y="215" width="190" height="54" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--global-theme-color)" stroke-width="1.5"/>
    <text x="605" y="248" text-anchor="middle" font-size="15" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Macroevolution</text>
    <text x="605" y="257" text-anchor="middle" font-size="10" fill="var(--global-text-color-light, #828282)"></text>
  </g>

  <!-- ── Row 3: Two bridging dimensions side by side ── -->
  <!-- Statistical ↔ Mechanistic -->
  <path d="M 105,400 C 145,345 245,345 285,400"
        fill="none" stroke="var(--global-theme-color)" stroke-width="1.5" stroke-linecap="round"/>
  <text x="195" y="336" text-anchor="middle" font-size="12" font-weight="600" fill="var(--global-theme-color)" letter-spacing="0.08em">APPROACH</text>

  <g>
    <rect x="25" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--global-theme-color)" stroke-width="1.5"/>
    <text x="105" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Statistical</text>
    <text x="105" y="421" text-anchor="middle" font-size="12.5" fill="var(--global-text-color-light, #828282)">Quantitative Genetics</text>
    <text x="105" y="438" text-anchor="middle" font-size="12.5" fill="var(--global-text-color-light, #828282)">Statistical Genetics</text>
  </g>

  <g>
    <rect x="205" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--global-theme-color)" stroke-width="1.5"/>
    <text x="285" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Mechanistic</text>
    <text x="285" y="421" text-anchor="middle" font-size="12.5" fill="var(--global-text-color-light, #828282)">Systems Biology</text>
    <text x="285" y="438" text-anchor="middle" font-size="12.5" fill="var(--global-text-color-light, #828282)">Evo-Devo</text>
  </g>

  <!-- Empirical ↔ Theoretical -->
  <path d="M 475,400 C 515,345 615,345 655,400"
        fill="none" stroke="var(--global-theme-color)" stroke-width="1.5" stroke-linecap="round"/>
  <text x="565" y="336" text-anchor="middle" font-size="12" font-weight="600" fill="var(--global-theme-color)" letter-spacing="0.08em">EVIDENCE</text>

  <g>
    <rect x="395" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--global-theme-color)" stroke-width="1.5"/>
    <text x="475" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Empirical</text>
    <text x="475" y="421" text-anchor="middle" font-size="12.5" fill="var(--global-text-color-light, #828282)">Functional Genomics</text>
    <text x="475" y="438" text-anchor="middle" font-size="12.5" fill="var(--global-text-color-light, #828282)">Population Genomics</text>
  </g>

  <g>
    <rect x="575" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--global-theme-color)" stroke-width="1.5"/>
    <text x="655" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Theoretical</text>
    <text x="655" y="421" text-anchor="middle" font-size="12.5" fill="var(--global-text-color-light, #828282)">Quantitative Genetics</text>
    <text x="655" y="438" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Individual-based Modeling</text>
  </g>

  <!-- ── Central anchor ── -->

  <!-- Lines from center to rows -->
  <line x1="380" y1="287" x2="380" y2="192" stroke="var(--diagram-line)" stroke-width="1"/>
  <!-- <line x1="380" y1="292" x2="380" y2="130" stroke="var(--diagram-line)" stroke-width="1" stroke-dasharray="4 3" opacity="0.6"/> -->
  <line x1="350" y1="313" x2="195" y2="359" stroke="var(--diagram-line)" stroke-width="1"/>
  <line x1="410" y1="313" x2="565" y2="359" stroke="var(--diagram-line)" stroke-width="1"/>
  <rect x="338" y="287" width="84" height="26" rx="4" fill="var(--global-bg-color, #fff)" stroke="var(--global-theme-color)" stroke-width="1"/>
  <text x="380" y="305" text-anchor="middle" font-size="13" font-weight="600" fill="var(--global-theme-color)">G–P map</text>
</svg>
</div>

<div class="sec">
  <h3><span class="num">1</span>Biological scale: from molecules to populations</h3>
    <div class="cards">
    <div class="card2"><h4>Molecular</h4><div class="tags"><span class="tag">Regulatory networks</span><span class="tag">Genome structure</span><span class="tag">Pleiotropy</span></div></div>
    <div class="card2"><h4>Organismal phenotype</h4><div class="tags"><span class="tag">Morphology</span><span class="tag">Development</span><span class="tag">G-to-P map</span><span class="tag">Complex traits</span></div></div>
    <div class="card2"><h4>Population</h4><div class="tags"><span class="tag">Allelic dynamics</span><span class="tag">Adaptive landscape</span><span class="tag">Variance maintenance</span></div></div>
  </div>
  <div class="selected"><span class="h">Selected work</span>
    <ul>
      <li><a href="https://doi.org/10.1093/molbev/msag215">Consistent and idiosyncratic pleiotropy in shaping genetic correlations</a> <span class="venue">— Mol. Biol. Evol. 2026</span></li>
      <li><a href="https://academic.oup.com/gbe/article-pdf/18/4/evag077/68102883/evag077.pdf">Dynamics of expression variability contribute to retention of small-scale vs. whole-genome duplicates</a> <span class="venue">— Genome Biol. Evol. 2026</span></li>
    </ul>
  </div>
</div>

<div class="sec">
  <h3><span class="num">2</span>Microevolution ↔ macroevolution</h3>
  <p class="intro">Can the same principles that govern allele frequency change within populations explain the grand patterns of diversity, innovation, and disparity we observe across deep evolutionary time? My work seeks to connect population-genetic processes with macroevolutionary outcomes.</p>
  <div class="cards">
    <div class="card2"><h4>Microevolution</h4><p>Within-population processes — selection, drift, mutation, recombination — that drive short-term evolutionary change.</p></div>
    <div class="card2"><h4>Macroevolution</h4><p>Large-scale patterns of phenotypic diversity, evolutionary novelty, and clade-level dynamics across deep time.</p></div>
  </div>
  <div class="selected"><span class="h">Selected work</span>
    <ul>
      <li><a href="https://doi.org/10.1073/pnas.2612940123">Persistent selection on size explains micro- and macroevolutionary alignments in fly wings</a> <span class="venue">— PNAS 2026</span></li>
      <li>Leading eigenvector structure is associated with evolvability–divergence alignment strength <span class="venue">— 2026</span></li>
    </ul>
  </div>
</div>

<div class="sec">
  <h3><span class="num">3</span>Statistical ↔ mechanistic</h3>
  <p class="intro">Statistical and quantitative genetics provides powerful predictive frameworks, while systems biology and evo-devo reveal the mechanistic architecture that generates and constrains variation. My research integrates both paradigms to build a more complete understanding.</p>
  <div class="cards">
    <div class="card2"><h4>Statistical / quantitative genetics</h4><div class="tags"><span class="tag">G-matrix</span><span class="tag">GWAS</span><span class="tag">Genetic architecture</span></div></div>
    <div class="card2"><h4>Systems biology / evo-devo</h4><div class="tags"><span class="tag">GRNs</span><span class="tag">Developmental bias</span><span class="tag">G-to-P maps</span></div></div>
  </div>
  <div class="selected"><span class="h">Selected work</span>
    <ul>
      <li><a href="https://doi.org/10.1016/j.tig.2024.09.008">Disentangling variational bias: the roles of development, mutation, and selection</a> <span class="venue">— Trends Genet. 2025</span></li>
      <li><a href="https://doi.org/10.1111/nph.18720">Revisiting regulatory coherence: accounting for temporal bias in plant gene co-expression analyses</a> <span class="venue">— New Phytol. 2023</span></li>
    </ul>
  </div>
</div>

<div class="sec">
  <h3><span class="num">4</span>Empirical ↔ theoretical</h3>
    <div class="cards">
    <div class="card2"><h4>Functional and population genomic data</h4></div>
    <div class="card2"><h4>Quantitative and population genetics theory</h4></div>
  </div>
  <div class="selected"><span class="h">Selected work</span>
    <ul>
      <li><a href="https://doi.org/10.64898/2026.12.06.771808">Uneven mutational input lowers the effective dimensionality of stabilizing selection</a> <span class="venue">— bioRxiv 2026</span></li>
      <li><a href="https://academic.oup.com/g3journal/article-pdf/11/12/jkab334/41715185/jkab334.pdf">Diversity in nonlinear responses to soil moisture shapes evolutionary constraints in Brachypodium</a> <span class="venue">— G3 2021</span></li>
    </ul>
  </div>
</div>
</div>
