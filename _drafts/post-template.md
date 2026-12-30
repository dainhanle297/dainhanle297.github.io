---
layout: post
title: Your post title
description: One sentence shown in the post list
tags: abaqus python
categories: notes
# toc:
#   sidebar: left
---

Copy this file to `_posts/YYYY-MM-DD-short-title.md` to publish it. Files in `_drafts/` never appear on the live site.

Inline maths: $$ \sigma = E \varepsilon $$. Display maths goes on its own line:

$$
\rho c \frac{\partial T}{\partial t} = \nabla \cdot (k \nabla T)
$$

```python
from abaqus import mdb
model = mdb.models["Model-1"]
```

Cite a paper from `papers.bib`: {% cite le2025curvespg %}

Add an image after saving it in `assets/img/`:

{% raw %}
{% include figure.liquid path="assets/img/my-figure.png" class="img-fluid rounded z-depth-1" zoomable=true %}
{% endraw %}
