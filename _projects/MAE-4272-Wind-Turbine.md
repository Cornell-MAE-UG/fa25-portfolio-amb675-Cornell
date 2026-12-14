---
layout: project
title: Wind Turbine Design
description: Design for Fluids and Heat
image: /assets/images/turbinecad.png
---
As part of MAE 4272, my team designed, manufactured, and experimentally tested a small-scale wind turbine rotor to maximize power extraction. Our primary objective was to improve upon an existing NACA 4412 blade design in both power output and aerodynamic efficiency.

## 1. Design Process

We selected the HAM-STD HS1-708 airfoil based on its 28.1% higher maximum lift-to-drag ratio at a Reynolds number of 50,000. Using blade element momentum (BEM) theory, we developed a tapered and twisted six-inch blade geometry to maintain a target angle of attack of 7.25° along the span. We integrated our google colab and Excel-based design calculations with a parameterized Fusion 360 CAD model and manufactured the blades using Accura 25 resin. The blades had to survive the aerodynamic and centrifugal loads without exceeding the material's strength. Each blade was modeled as a cantilever beam fixed at the root, where bending stress would be the highest. We predicted the maximum stress as 2.94 MPa. When we compared this value with the allowable 55 MPa, we obtained a safety factor of about 18.7. 
<div style="text-align:center; margin:20px 0;">
  <img src="{{ '/assets/images/wind-turbine-hamstd.png' | relative_url }}"
       style="max-width: 600px; width: 100%; display:block; margin:auto;" />
</div> 
## 2. Testing Process and Results

We characterized rotor performance in a suction wind tunnel using a B5Z magnetic-particle brake, pitot tube, and LabVIEW data acquisition system. By varying the applied torque, we generated power curves across multiple wind speeds. Our design produced more than twice the baseline blade's peak power at a slightly lower wind speed and increased the maximum power coefficient from 6.99% to 22.43%. An initial failure at the hub attachment resulted in a catestrophic explosion and highlighted a limitation of our simplified structural model and the importance of accounting for localized stress concentrations. Luckily, we got our turbines re-printed (with no fillet in the hub connection point unfortunately) and could test further, ensuring we stayed under high rotational speeds by applying prelimiary torque break values when running at higher wind speeds.

<div style="text-align:center; margin:20px 0;">
  <img src="{{ '/assets/images/turbinegraph.png' | relative_url }}"
       style="max-width: 600px; width: 100%; display:block; margin:auto;" />
</div> 


<div style="text-align:center; margin:20px 0;">
  <img src="{{ '/assets/images/brokenblades.png' | relative_url }}"
       style="max-width: 600px; width: 100%; display:block; margin:auto;" />
</div> 

## 3. My Contribution. 

I contributed to the team's aerodynamic design decisions, experimental testing, and performance analysis. I helped evaluate the rotor's performance against our baseline design and assess the limitations of our structural assumptions and experimental equipment.

<div style="text-align:center; margin:20px 0;">
  <img src="{{ '/assets/images/turbinecad.png' | relative_url }}"
       style="max-width: 600px; width: 100%; display:block; margin:auto;" />
</div> 


<a href="{{ '/assets/Files/MAE_4272_Final_Report.pdf' | relative_url }}"
style="
display:inline-block;
padding:10px 18px;
background:#b31b1b;
color:white;
text-decoration:none;
border-radius:6px;
font-weight:600;
margin-top:10px;">
Download Report PDF
</a>
