---
title: "Microfluidic Particle Separator"
excerpt: "A microfluidic device that uses enhanced pinch flow to separate particles of different sizes."
header:
  image: /assets/img/uFluidic/Casted Device.JPG
  teaser: /assets/img/uFluidic/CAD_Model.png
gallery:
  - image_path: /assets/img/Pliers_Closed.JPG
  - image_path: /assets/img/Pliers_Jaws.JPG
  - image_path: /assets/img/Pliers_Dovetail_It1.JPG
  - image_path: /assets/img/Pliers_Dovetail_It2.JPG
  - image_path: /assets/img/Pliers_It1.JPG

# Table of Conents
toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars
   
---

  
# Introduction 
When working with small particles of various sizes, it can often be difficult to separate these particles from each other. Pinch flow fractionation (or PFF) is a microfluidic principle that takes advantage of laminar flow to create separation between different sized particles. When a fluid is experiencing laminar flow, the different streams of the fluid don’t mix with each other, and stay is the same relative position, regardless of whether the stream widens or narrows if laminar flow is maintained. PFF uses carefully designed flow paths to leverage these properties of laminar flow to separate particles. PFF devices begin with two laminar flow inlets: one that contains the particles to be separated and one that contains a buffer liquid. These two inlets converge into a narrow pinch section where the laminar flow properties press the particles up against the wall. Once leaving the pinch section, the path instantaneously opens into the much wider broad section, and the particles spread out with the fluid, but maintain their relative positions. Since smaller particles can be pushed closer to the walls than the larger ones, their center of mass is in a higher layer of laminar flow. Because of this, when the broad section is reached, these particles are separated from each other. This separation can be further exaggerated by creating a secondary narrow section and wide section for the particles within the broad section of the device in a process called enhanced pinch flow fractionation (EPFF). This is achieved by using a snake divider in the broad section to split the flow into an enhancing segment and a sink segment.

![](/assets/img/uFluidic/EPFF_DIagram.png)

EPFF is incredibly useful for separating biological particles. This technique is being used to help diagnose cancers like leukemia by separating tumor cells from healthy blood cells. Traditionally, these are separated using a centrifuge or a filter, but these methods have lower separation accuracy, are more time consuming, and rely on a substantial difference in physical properties such as size. However, EPFF can create greater and more consistent separation between particles that are similar in size. Linked below is a 2024 paper on the use of PFF for biological particle separation.

[Biological particle separation techniques based on microfluidics](https://onlinelibrary.wiley.com/doi/full/10.1002/INMD.20240003)

[More on PFF](https://pubs.acs.org/ancham/article/76/18/5465/3446173/Pinched-Flow-Fractionation-Continuous-Size)

[More on EPFF](https://pubs.aip.org/aip/apl/article/93/20/203507/336137/Separation-enhancement-in-pinched-flow)


# Design 
EPFF is largely governed by one main equation. This equation describes how far a particle will be from the side opposite the buffer once it has passed through the snake divider, and to maximize separation, many parameters need to be either maximized or minimized.

![](/assets/img/uFluidic/YPFF_Comb.png)

For this project, the goal was to separate particles that ranged from 53-63 microns and 125-150 microns. The height was set to be 0.3 mm so that it would be twice the height of the largest particle to prevent any clogging if the roof of the device sagged slightly. Then, because 2:1 is the optimal width to height ratio for a pinch section, the width of the pinch was set to 0.6 mm. This microfluidic device was designed to be bonded to a 25x75 mm slide, and to successfully bond, a minimum perimeter of 3 mm was required. This limited the width of the broad section to 19 mm, and the total length of the device to 69 mm. To determine the positioning of the snake segment, the equation that determines the Y position of a particle for regular PFF was used. This equation measures from the buffer side of the broad segment. 

![](/assets/img/uFluidic/Drawing.png)

The snake was set at the YPFF value that corresponds with a particle with a diameter of 300 microns to provide clearance for any particles that were slightly off. This also set the width for the narrow section of the enhancing segment. Then, to find the best width to use for the wide section of the enhancing segment, the difference between the YEPFF values for the two different particle sizes were written as a function of the width of the wide section and their difference was maximized. This was important to do because while a wider wide section directly increases the YEPFF of the particle, it also increases the resistance of the sink segment which can decrease YEPFF. 

![](/assets/img/uFluidic/Res_Comb.png)

The width that corresponded to this maximum separation was 11.4 mm. The snake segment was then extended close to the outlets so that the particles wouldn’t revert to their PFF positions, but also not all the way to the outlets so that the pressure could readjust. The thickness of the snake was set at 1 mm. This was risky because typically a 1.5 mm minimum is required between channels for bonding but done anyway in order to achieve more separation between the particles. One critical component to this design is the triple syringe pump that allows for precise volumetric exit flow of the outlets. These outputs were set to correspond to the percentage of total fluid volume that would be exiting through each of the outlets. 
    
![](/assets/img/uFluidic/Outlet Flow.jpg)

  
# Instructions

This device was created by designing a mold out of resin and then using that to make the final product out of PDMS. To create this part using resin, there were some careful considerations that had to be taken into account. First of all, since the resin component acted as a mold, the microfluidic device had to be modeled negatively. This meant that instead of making a cut into the mold to create the channels, the channels were extruded outward so that there was a cut in the final product. Additionally, to ensure a smooth resolution along the channels, the mold was printed parallel to the print bed so that the base of the channels was all on the same layer. This is important because even though resin printing has great resolution, the bottom of the part must sit perfectly flat to bond with the glass slide. Once the part had been printing, the cleaning process also needed to be specific to prevent creating disturbances on the surfaces of the channels. All of the uncured resin needed to be removed using an Isopropyl Alcohol wash. The device could not be rubbed with a paper towel to assist in resin removal, or it would scratch the surface. However, the wash time couldn’t exceed 15 minutes either otherwise the mold would absorb some of the IPA. The mold then needed to be tipped and tried to remove and dry the IPA for at least 30 minutes. Once the IPA had dried, the part needed to be UV cured for no more than 1 minute. If the part were to be cured for too long after this, then there would be too much warping that would affect the channel dimensions. 

  
# Discussion
This part was modeled using resin printing because they have the narrowest tolerances of any additive manufacturing techniques. Because of how precise all the channel dimensions needed to be for this part to function, this print would not be feasible using other additive manufacturing techniques. It was modeled using parametric modeling so that the particle size ranges could be updated and the model would automatically adjust the snake and outlet locations to accommodate for this, making it easy to redesign. The device could also be scaled up by attaching it to a larger slide. This would allow for an increase in width and length of the broad section which could create greater separation as well. The lower limit on the particle sizes that can be separated using this approach is determined by the resolution of the resin printer. Since more separation occurs with narrower pinch sections and heights, these values should be close to the size of the largest particle. While the resin printer is detailed, it has a minimum z height of 25 microns, and a minimum pixel size (x and y) of 50 microns (although using different slicing settings this can be decreased to 25). Particles that are smaller than this will be harder to separate. 

  

  
# Image Gallery 

{% include gallery caption="In order (left to right, top to bottom): Final Iteration Pliers, Final Iteration Jaws, Dovetail Test 1, Dovetail Test 2, and Iteration 1 Pliers" %}
