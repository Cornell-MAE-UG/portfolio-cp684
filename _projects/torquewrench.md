---
layout: project
title: MAE3270 Final HW
description: class project

image: /assets/improvedcad-1.png
---


#### Constraints/Objectives
We are tasked with designing a torque wrench that fulfills requirements of having a 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf. It also must sustain a fully reversed torque of T = 600 in-lbf for 100000 cycles, attain atleast a deflection of 1 inch, have safety factors of 2 for both yield or brittle failure and crack growth, and have a fatigue stress safety factor of 1.5. This must be done while balancing cost, weight, and environmental concerns.

#### Baseline Calculations
P = T/L = 600/16 = 37.5 lbf  
I = bh^3/12 = (0.5)(0.45^3)/(12) = 0.003797 in^4  
maximum normal stress = T(h/2)/I = 6T/bh^2 = 6(600)/(0.5)(0.45^2) = 35556 psi = 35.56 ksi  
deflection = PL^3/3EI = TL^2/3EI = (600)(16^2)/3(32*10^6)(0.003797) = 0.421 in

#### Baseline FEM
![Baseline Deformation]({{ '/assets/baselinedeformation-1.png' | relative_url }})

![Baseline Stress]({{ '/assets/baselinestress-1.png' | relative_url }})

#### Baseline Reflection
The simulated maximum normal stress was higher than calculated, with a value of 47.4 ksi. Sharp corners at the square drive-to-handle junction and localized fixed-support constraints create steep stress concentrations that inflate peak FEA stress well above nominal beam theory. In addition, mesh discretization around those corners—or unintended load, moment-arm, or unit mismatches—can push the solver's peak stress significantly higher than hand calculations.
The simulated deformation was 0.460 inches, which is slightly larger than the calculated value of 0.421 in. A slightly larger FEA maximum deflection can occur because the 3D model includes compliance and local deformation around the square drive junction and support boundary that idealized cantilever beam equations neglect. In addition, slight differences in the exact moment arm, load application point, or coarse/tetrahedral element stiffness in the mesh can add a small amount of extra deflection.

#### Improved Design Calculations
I changed the design to have a height of 0.4 in and a width of 20 in.
P = T/L = 600/20 = 30.0 lbf  
I = bh^3/12 = (0.5)(0.40^3)/(12) = 0.002667 in^4  
maximum normal stress = T(h/2)/I = 6T/bh^2 = 6(600)/(0.5)(0.40^2) = 45000 psi = 45.00 ksi
deflection = PL^3/3EI = TL^2/3EI = (600)(20^2)/3(28.57*10^6)(0.002667) = 1.050 in

#### Improved Design Details
![Improved CAD Design]({{ '/assets/improvedcad-1.png' | relative_url }})

I chose the material to be 17-4 PH stainless steel, as it allows the deformation to be greater than 1 in without failure occurring. The Young's modulus is 197 GPa with a Poisson's ratio of 0.272.

#### Improved Design FEM
I had the fixed support be placed on the drive post, while the force of 37.5 lbf was applied to the end of the handle.

![Improved Deformation]({{ '/assets/improveddeformation-1.png' | relative_url }})

![Improved Stress]({{ '/assets/improvedstress-1.png' | relative_url }})

Total volume is around 4.07 in^3 with a weight of 1.14 lb. This results in an estimated cost of $4.00 - $6.85 USD. The material is extremely recyclable, is easy to machine, and has very good corrosion resistance.

#### Improved Reflection
When manufacturing and selling a torque wrench, I would consider life-cycle emissions, packaging waste, and energy use alongside tooling, heat-treatment, inspection, and warranty costs. I would also account for pinch points, slippery grips, and sudden snap-back hazards during overloading, while shaping ergonomics, surface finish, and legible markings so the tool feels intuitive and trustworthy in hand.
To fully design, cost, and manufacture the wrench, I would need deeper knowledge of GD&T, precision machining, heat-treatment distortion control, and surface finishing or corrosion treatments. I would also need practical skills in tooling setup, cycle-time and scrap estimation, calibration standards, and quality inspection to turn a part drawing into a reliable commercial product.
If my job depended on it, I would consult relevant engineering standards (such as ASME/ISO torque tool standards), ASM/machinery handbooks, and raw material or tooling datasheets while speaking directly with machinists, heat-treaters, and quality engineers. I would also run test cuts, prototype builds, and calibration trials on the shop floor to verify real-world manufacturability and performance.
Lifelong learning is essential for engineers because materials, manufacturing processes, standards, and design tools continually evolve, and real-world constraints often reveal gaps in textbook assumptions. I envision approaching continuous learning by pairing hands-on project retrospectives and mentorship from experienced practitioners with structured technical reading, standards updates, and targeted skill building whenever a new problem demands it.