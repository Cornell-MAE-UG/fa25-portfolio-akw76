---
layout: default
title: "MAE 4272 - Wind Turbine Blade Design Project"
permalink: /bladedesign/
---

## Project Overview

For this project, my team designed, manufactured, and experimentally tested a three-bladed, small-scale wind turbine rotor. Our objective was to maximize power extraction at a design wind speed of 5 m/s while satisfying geometric, structural, manufacturing, and operational constraints. The final blade design featured a NACA 4412 airfoil, a 6-inch span, a linear chord taper, and a variable pitch distribution along the span.

<figure style="text-align: center;">
  <img src="{{ '/assets/images/windturbineblade.png' | relative_url }}"
       alt="Wind turbine blade CAD model"
       style="width: 75%;">
  <figcaption>CAD model of the final wind turbine blade.</figcaption>
</figure>

## Design and Modeling

My primary contribution was developing a MATLAB script using Blade Element Momentum (BEM) theory to predict rotor performance. The script modeled aerodynamic loading along the blade span to predict torque, power output, and runaway speed as functions of wind speed and rotational speed. We used these predictions to inform the blade geometry and operating conditions. Additionally, we performed a bending stress analysis to verify structural integrity before manufacturing the blades through SLA printing.

## Experimental Testing and Results

We tested the turbine in a wind tunnel at wind speeds of 4.5, 5.0, and 5.5 m/s, measuring torque and rotational speed under varying brake loads. The turbine exhibited the expected qualitative performance trends and achieved power coefficients comparable to similar rotor designs. However, the experimental optimal tip-speed ratio of 6.43 exceeded our design target of 5, and the MATLAB model significantly overpredicted power output. These discrepancies highlighted the importance of representative low-Reynolds-number aerodynamic data, accounting for aerodynamic and mechanical losses, and experimentally validating computational models.