---
layout: page
permalink: /research/
title: Research
description: 
nav: true
nav_order: 1
---

<style>
/* ---------- Palette: one muted colour per dimension ---------- */
.research-page {
  --dim-scale: #9a6b22;   /* ochre */
  --dim-evo:   #2b6a6e;   /* teal  */
  --dim-appr:  #5f7236;   /* olive */
  --dim-evid:  #46668a;   /* slate */
  --diagram-line: var(--global-text-color-light, #828282);
}
html[data-theme="dark"] .research-page {
  --dim-scale: #d4a85a;
  --dim-evo:   #7fbcbd;
  --dim-appr:  #a7bb7c;
  --dim-evid:  #94afcf;
}

/* ---------- Intro ---------- */
.research-hero {
  text-align: center;
  margin-bottom: 2.5rem;
  padding: 1.5rem 0;
}
.research-hero .lead-text {
  font-size: 1.15rem;
  line-height: 1.8;
  color: var(--global-text-color);
  max-width: 700px;
  margin: 0 auto;
}

/* ---------- Diagram ---------- */
.research-diagram-wrapper {
  display: flex;
  justify-content: center;
  margin: 2rem auto 3rem;
  max-width: 780px;
}
.research-diagram-wrapper svg { width: 100%; height: auto; }

/* ---------- Dimension sections ---------- */
.bridge-section { margin: 3rem 0 2rem; }

.bridge-section .section-label {
  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  margin-bottom: 0.3rem;
  font-weight: 600;
  color: var(--dim-color);
}
.bridge-section h3 {
  font-size: 1.35rem;
  margin-bottom: 1rem;
  font-weight: 600;
}
.bridge-section .section-intro {
  margin-bottom: 1.2rem;
  color: var(--global-text-color-light);
  font-size: 0.95rem;
  line-height: 1.7;
}
.dim-scale { --dim-color: var(--dim-scale); }
.dim-evo   { --dim-color: var(--dim-evo); }
.dim-appr  { --dim-color: var(--dim-appr); }
.dim-evid  { --dim-color: var(--dim-evid); }

.bridge-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-bottom: 2rem;
}
.bridge-card {
  padding: 1.4rem 1.6rem;
  border-radius: 6px;
  border: 1px solid var(--global-divider-color);
  border-top: 3px solid var(--dim-color);
  background: var(--global-card-bg-color);
}
.bridge-card h4 {
  font-size: 1.05rem;
  font-weight: 600;
  margin-bottom: 0.4rem;
}
.bridge-card p {
  font-size: 0.92rem;
  line-height: 1.65;
  color: var(--global-text-color-light);
  margin-bottom: 0;
}

/* ---------- Keyword tags ---------- */
.approach-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-top: 0.6rem;
}
.approach-tag {
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-size: 0.78rem;
  font-weight: 500;
  border: 1px solid var(--global-divider-color);
  color: var(--global-text-color-light);
}

@media (max-width: 768px) {
  .bridge-cards { grid-template-columns: 1fr; }
}
</style>

<div class="research-page">


<!-- ═══════════════════════════════════════════════════════════════
     HERO
     ═══════════════════════════════════════════════════════════════ -->
<div class="research-hero">
  <p class="lead-text">
    My research asks how far natural selection reaches through the <strong>genotype–phenotype map</strong>: how the map structures genetic variation, and what the resulting genetic architecture reveals about selection, from gene expression and genome structure to organismal diversity.

  </p>
</div>

<!-- ═══════════════════════════════════════════════════════════════
     INTERACTIVE SVG DIAGRAM
     ═══════════════════════════════════════════════════════════════ -->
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
        fill="none" stroke="var(--dim-evo)" stroke-width="1.5" stroke-linecap="round"/>
  <text x="380" y="190" text-anchor="middle" font-size="13" font-weight="600" fill="var(--dim-evo)" letter-spacing="0.1em">EVOLUTIONARY TIME SCALE</text>

  <!-- Microevolution node -->
  <g>
    <rect x="60" y="215" width="190" height="54" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--dim-evo)" stroke-width="1.5"/>
    <text x="155" y="248" text-anchor="middle" font-size="15" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Microevolution</text>
    <text x="155" y="257" text-anchor="middle" font-size="10" fill="var(--global-text-color-light, #828282)"></text>
  </g>

  <!-- Macroevolution node -->
  <g>
    <rect x="510" y="215" width="190" height="54" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--dim-evo)" stroke-width="1.5"/>
    <text x="605" y="248" text-anchor="middle" font-size="15" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Macroevolution</text>
    <text x="605" y="257" text-anchor="middle" font-size="10" fill="var(--global-text-color-light, #828282)"></text>
  </g>

  <!-- ── Row 3: Two bridging dimensions side by side ── -->
  <!-- Statistical ↔ Mechanistic -->
  <path d="M 105,400 C 145,345 245,345 285,400"
        fill="none" stroke="var(--dim-appr)" stroke-width="1.5" stroke-linecap="round"/>
  <text x="195" y="348" text-anchor="middle" font-size="12" font-weight="600" fill="var(--dim-appr)" letter-spacing="0.08em">APPROACH</text>

  <g>
    <rect x="25" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--dim-appr)" stroke-width="1.5"/>
    <text x="105" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Statistical</text>
    <text x="105" y="421" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Quantitative Genetics</text>
    <text x="105" y="438" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Statistical Genetics</text>
  </g>

  <g>
    <rect x="205" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--dim-appr)" stroke-width="1.5"/>
    <text x="285" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Mechanistic</text>
    <text x="285" y="421" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Systems Biology</text>
    <text x="285" y="438" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Evo-Devo</text>
  </g>

  <!-- Empirical ↔ Theoretical -->
  <path d="M 475,400 C 515,345 615,345 655,400"
        fill="none" stroke="var(--dim-evid)" stroke-width="1.5" stroke-linecap="round"/>
  <text x="565" y="348" text-anchor="middle" font-size="12" font-weight="600" fill="var(--dim-evid)" letter-spacing="0.08em">EVIDENCE</text>

  <g>
    <rect x="395" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--dim-evid)" stroke-width="1.5"/>
    <text x="475" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Empirical</text>
    <text x="475" y="421" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Functional Genomics</text>
    <text x="475" y="438" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Population Genomics</text>
  </g>

  <g>
    <rect x="575" y="378" width="160" height="76" rx="6" fill="var(--global-card-bg-color, #fff)" stroke="var(--dim-evid)" stroke-width="1.5"/>
    <text x="655" y="403" text-anchor="middle" font-size="14" font-weight="600" fill="var(--global-text-color, #1c1c1d)">Theoretical</text>
    <text x="655" y="421" text-anchor="middle" font-size="11" fill="var(--global-text-color-light, #828282)">Quantitative Genetics</text>
    <text x="655" y="438" text-anchor="middle" font-size="10.5" fill="var(--global-text-color-light, #828282)">Individual-based Modeling</text>
  </g>

  <!-- ── Central anchor ── -->
  <circle cx="380" cy="300" r="7" fill="var(--global-text-color, #1c1c1d)"/>

  <!-- Lines from center to rows -->
  <line x1="380" y1="292" x2="380" y2="210" stroke="var(--diagram-line)" stroke-width="1" stroke-dasharray="4 3" opacity="0.6"/>
  <!-- <line x1="380" y1="292" x2="380" y2="130" stroke="var(--diagram-line)" stroke-width="1" stroke-dasharray="4 3" opacity="0.6"/> -->
  <line x1="374" y1="305" x2="222" y2="336" stroke="var(--diagram-line)" stroke-width="1" stroke-dasharray="4 3" opacity="0.6"/>
  <line x1="386" y1="305" x2="538" y2="336" stroke="var(--diagram-line)" stroke-width="1" stroke-dasharray="4 3" opacity="0.6"/>
</svg>
</div>

<!-- ═══════════════════════════════════════════════════════════════
     BRIDGING DIMENSIONS – Detailed Cards
     ═══════════════════════════════════════════════════════════════ -->

<div class="bridge-section dim-scale">
  <span class="section-label">Dimension 1</span>
  <h3>Biological Scale: From Molecules to Populations</h3>
  <p class="section-intro">
  </p>
  <div class="bridge-cards">
    <div class="bridge-card">
      <h4>Molecular</h4>
      <div class="approach-tags">
        <span class="approach-tag">Regulatory network</span>
        <span class="approach-tag">Genome structure</span>
        <span class="approach-tag">Pleiotropy</span>
      </div>
    </div>
    <div class="bridge-card">
      <h4>Organismal Phenotype</h4>
      <div class="approach-tags">
        <span class="approach-tag">Morphology</span>
        <span class="approach-tag">Development</span>
        <span class="approach-tag">G-to-P map</span>
        <span class="approach-tag">Complex trait</span>
      </div>
    </div>
    <div class="bridge-card">
      <h4>Population</h4>
      <div class="approach-tags">
        <span class="approach-tag">Allelic dynamic</span>
        <span class="approach-tag">Adaptive landscape</span>
        <span class="approach-tag">Variance maintenance</span>
      </div>
    </div>
  </div>
</div>

<hr>

<div class="bridge-section dim-evo">
  <span class="section-label">Dimension 2</span>
  <h3>Microevolution ↔ Macroevolution</h3>
  <p class="section-intro">
    Can the same principles that govern allele frequency change within populations explain the
    grand patterns of diversity, innovation, and disparity we observe across deep evolutionary time?
    My work seeks to connect population-genetic processes with macroevolutionary outcomes.
  </p>
  <div class="bridge-cards">
    <div class="bridge-card">
      <h4>Microevolution</h4>
      <p>Within-population processes — selection, drift, mutation, recombination — that drive short-term evolutionary change.</p>
      <div class="approach-tags">
        <!-- <span class="approach-tag">Population genetics</span>
        <span class="approach-tag">Quantitative traits</span>
        <span class="approach-tag">Standing variation</span> -->
      </div>
    </div>
    <div class="bridge-card">
      <h4>Macroevolution</h4>
      <p>Large-scale patterns of phenotypic diversity, evolutionary novelty, and clade-level dynamics across deep time.</p>
      <div class="approach-tags">
        <!-- <span class="approach-tag">Disparity</span>
        <span class="approach-tag">Innovation</span>
        <span class="approach-tag">Phylogenetics</span> -->
      </div>
    </div>
  </div>
</div>

<hr>

<div class="bridge-section dim-appr">
  <span class="section-label">Dimension 3</span>
  <h3>Statistical ↔ Mechanistic</h3>
  <p class="section-intro">
    Statistical and quantitative genetics provides powerful predictive frameworks, while systems biology
    and evo-devo reveal the mechanistic architecture that generates and constrains variation. My research
    integrates both paradigms to build a more complete understanding.
  </p>
  <div class="bridge-cards">
    <div class="bridge-card">
      <h4>Statistical / Quantitative Genetics</h4>
      <!-- <p>Variance decomposition, heritability, genetic correlations, and the breeder's equation — powerful tools for prediction without requiring mechanistic detail.</p> -->
      <div class="approach-tags">
        <span class="approach-tag">G-matrix</span>
        <span class="approach-tag">GWAS</span>
        <span class="approach-tag">Genetic architecture</span>
      </div>
    </div>
    <div class="bridge-card">
      <h4>Systems Biology / Evo-Devo</h4>
      <!-- <p>Gene regulatory networks, developmental constraints, and mechanistic models of how genotype maps to phenotype — explaining <em>why</em> variation looks the way it does.</p> -->
      <div class="approach-tags">
        <span class="approach-tag">GRNs</span>
        <span class="approach-tag">Developmental bias</span>
        <span class="approach-tag">G-to-P maps</span>
      </div>
    </div>
  </div>
</div>

<hr>

<div class="bridge-section dim-evid">
  <span class="section-label">Dimension 4</span>
  <h3>Empirical ↔ Theoretical</h3>
  <p class="section-intro">
    <!-- Theory without data is speculation; data without theory is stamp collecting. I combine functional
    genomics experiments with mathematical and computational modeling to generate testable predictions
    and validate them with real biological systems. -->
  </p>
  <div class="bridge-cards">
    <div class="bridge-card">
      <h4>Functional and Population Genomic Data</h4>
      <!-- <p>High-throughput genomics and transcriptomics - RNA-seq, QTL mapping, epigenetics.</p> -->
      <div class="approach-tags">
        <!-- <span class="approach-tag">RNA-seq</span>
        <span class="approach-tag">QTL mapping</span>
        <span class="approach-tag">Epigenetics</span> -->
      </div>
    </div>
    <div class="bridge-card">
      <h4>Quantitative and Population Genetics Theory</h4>
      <!-- <p>Mathematical frameworks — the multivariate breeder's equation, mutation-selection balance, and models of genetic architecture.</p> -->
      <div class="approach-tags">
        <!-- <span class="approach-tag">Analytical models</span>
        <span class="approach-tag">Individual-based simulation</span> -->
        <!-- <span class="approach-tag">Predictions</span> -->
      </div>
    </div>
  </div>
</div>
</div>
