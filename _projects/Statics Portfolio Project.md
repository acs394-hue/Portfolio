---
layout: project
title: Pedestrian Bridge Truss Design 
description: Statics Final Project 
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/statics-final-design.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---
This project focuses on the design and structural analysis of a lightweight pedestrian bridge spanning a 12 m gorge in Ithaca, New York. The objective was to develop a simple steel truss configuration that minimizes material usage while satisfying prescribed loading, strength, and deflection requirements.

The design was evaluated through static equilibrium, axial stress analysis, and the unit-load method for vertical deflection.

**Design Requirements**

![Statics Design Requirements Table](/Portfolio/assets/images/statics-design-requirements.png)

**Initial Idea Sketch**

![Statics Sketch](/Portfolio/assets/images/statics-initial-idea-sketch.png)

**Initial Setup - Truss Geometry and Pedestrian Load Calculations** 

The total pedestrian load of 30 kN was divided equally between the two longitudinal trusses. The resulting uniformly distributed load was converted into equivalent concentrated loads at the lower joints, consistent with the idealized pin-jointed truss model.

![Statics Sketch](/Portfolio/assets/images/statics-calcs1.png)

**Initial FBDs & Equilibrium Calculations**

The support reactions were determined using static equilibrium. The method of joints was used to determine the axial forces in each member under pedestrian loading. Symmetry was used to simplify the analysis, and members were classified as either tension or compression members.

![Statics Sketch](/Portfolio/assets/images/statics-calcs2.png)
![Statics Sketch](/Portfolio/assets/images/statics-calcs3.png)

The maximum axial force of 8.39 kN occurs in members AD and CD and was used for preliminary cross-sectional sizing.

**Material Selection and Design Iteration**

Structural steel was selected for its high strength, stiffness, and widespread use in structural applications. A square hollow cross section was chosen to limit material usage and simplify fabrication through standardized member dimensions.

![Statics Sketch](/Portfolio/assets/images/statics-calcs4.png)

Two square hollow cross sections were considered based on the minimum required cross-sectional area.

![Statics Sketch](/Portfolio/assets/images/statics-calcs5.png)

Design Justification:

Although Design 2 (right) satisfies the initial factor of safety requirement, its cross-sectional area is only slightly above the minimum required area. Design 1 (left) was selected to provide greater axial stiffness and additional margin for member self-weight and deflection.

**Self-Weight Analysis**

Following cross-sectional selection, the self-weight of each member was calculated using its volume and material density. Half of each member's weight was assigned to each connecting joint and combined with the existing pedestrian loads.

![Statics Sketch](/Portfolio/assets/images/statics-calcs6.png)
![Statics Sketch](/Portfolio/assets/images/statics-calcs7.png)
![Statics Sketch](/Portfolio/assets/images/statics-calcs8.png)

Final Table of Values:

![Statics Sketch](/Portfolio/assets/images/statics-graph1.png)

**Final Stress Analysis and Factor of Safety**

The member forces were recalculated under the combined pedestrian and self-weight loading conditions. Axial stresses and corresponding factors of safety were then determined to verify the selected cross section.

![Statics Sketch](/Portfolio/assets/images/statics-calcs9.png)

**Total Structural Mass**

The total structural mass was determined using the calculated self-weight of both longitudinal trusses.

![Statics Sketch](/Portfolio/assets/images/statics-calcs10.png)

The combined mass of the two longitudinal trusses is approximately 135.82 kg, excluding the walkway and connections.

**Vertical Deflection**

The unit-load method was used to determine the vertical deflection at the midpoint of the pedestrian walkway. A virtual unit load was applied at joint B, and the corresponding virtual member forces were determined using static equilibrium.

![Statics Sketch](/Portfolio/assets/images/statics-calcs11.png)

The calculated vertical midpoint deflection of 4.10 mm is below the maximum allowable deflection of 25 mm.

**Final Design and Engineering Recommendations**

![Statics Sketch](/Portfolio/assets/images/statics-final-design.png)

Engineering Recommendations:

The king-post truss configuration was selected for its simple geometry, symmetry, and limited number of members. Using identical square hollow structural steel sections simplifies fabrication and assembly. The final design achieves a minimum axial yield factor of safety of 8.64 and a vertical midpoint deflection of 4.10 mm under combined pedestrian loading and member self-weight, satisfying the analyzed strength and deflection requirements.

Further analysis of member buckling, connection strength, and lateral stability is recommended before physical construction.

AI Disclosure:

ChatGPT was used to organize numerical values for the member-force graph and assist with rapidly iterating through different cross-sectional dimensions and their corresponding calculations.