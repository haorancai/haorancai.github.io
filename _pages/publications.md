---
layout: page
permalink: /publications/
title: Publications
description: .
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">preprints &amp; under review</h2>

{% bibliography --group_by none --query @*[status=preprint] %}

{% bibliography --query @*[status!=preprint] %}

</div>
