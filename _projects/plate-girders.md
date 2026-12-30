---
layout: page
title: Steel plate girders under patch loading
description: Predicting resistance, response curves and stress fields
importance: 2
---

Patch loading is a concentrated load applied over a short length of a girder flange, as happens when a bridge is launched over its supports. This work, which includes my MEng thesis at Chulalongkorn University, uses machine learning to predict how plate girders respond to it. It started with models for the resistance alone, then moved to generating full structural curves (CurveSPG) and reconstructing the stress field (GRASP).

## Publications

<div class="publications">
{% bibliography --group_by none --query @*[topic=girders] %}
</div>
