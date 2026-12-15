---
title: "Skateboard Truck"
excerpt: "An electric skateboard truck created using generative design."
header:
  image: /assets/img/generative/Loaded.PNG
  teaser: /assets/img/generative/Rendering.PNG
gallery:
  - image_path: /assets/img/generative/Model_on_Table.JPG
  - image_path: /assets/img/generative/Loaded.PNG
  - image_path: /assets/img/generative/Rendering.PNG

# Table of Conents
toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars
   
---
# Powder Bed Fusion and Generative Design

When designing parts in CAD, it’s most often desirable to create the lightest weight component that has the strength required for its purposes. Many engineers use finite element analysis to find the stress paths of a shape under specific load cases, and they simplify the shape to remove the places where stress isn’t transferred through in a process called topology optimization. However, this requires creating an initial design and redesigning the part. Another process that uses a similar approach is generative design. In generative design, the engineer tells the CAD program geometries that must be present, geometries that cannot be present, and defines load cases that a part must be able to withstand. The generative design program then uses these constraints to algorithmically iterate different versions of a design that optimize the stress paths that those load cases will create in the part, allowing for automatic shape optimization. This process can take a long time depending on the constraint complexities. While there are settings that can tailor this process towards specific manufacturing processes, powder bed fusion is the optimal way to create these parts. Generative design parts often have an organic look to them because they are all about stress path optimization, so being able to print any shape with little supports in the case of metals or none in the case of plastics is incredibly valuable. Creating strong but lightweight parts is important for the automative and aerospace industries, and generative design can help with this. One major commercial example of this is a partition wall created for an Airbus aircraft. Using generative design allowed airbus to make this partition wall 45% lighter without sacrificing any strength. 

[Airbus Partition Wall](https://adsknews.autodesk.com/en/news/autodesk-airbus-generative-design-aerospace-factory/)


# Load Case Designing

Because generative design uses stress paths to create a part, the load cases that the human designer creates ultimately determine how the part will turn out. The designer needs to consider the loads that a particular part will be subject to, and where these loads will be applied. The designer also needs to set fixed geometry so the applied forces can be treated as structural or mechanical loads. If these cases are not representative of what the part will actually be experiencing in use, then the part may either be larger than it needs to be or not strong enough for its intended use. In this project, I was tasked with combining an electric skateboard truck and motor mounting plate subassembly into a single generative design component. When creating the design for this project, I considered the function of the skateboard truck and considered the forces that would be subject to the skateboard truck portion and to the motor mounting portion. I then considered where these forces would need to be applied to be representative and used ChatGPT to come up with reasonable magnitude estimates for these forces. The load cases that I decided to include and their locations are included in the table below. If I were to improve upon these selected load cases, I would create a load at the bushing interface of the truck so that the piece that connects the pivot point to the bushing interface would be larger. 


# Table of Forces

| Load Case | Magnitude |  Location |  Rational   |
| ----------- | ----------- | ----------- | ----------- |
|   Rider's Weight   |   450 N Bearing Load    |   1 at each axle both pointed up   |   Designed for 1200 N person with 75% weight evenly distributed on back truck   |
|   Motor Torque   |   8 Nm Moment    |   Face of motor mount   |   Designed to counteract 8 Nm torque of the motor   |
|   Turning Left   |    350 N Bearing Load   |   1 pointed forward on right axle; 1 pointed backward on left axle   |   Represents force required to accelerate the opposite side to make a turn, and the shear experienced by the truck.   | 
|   Turning Right   |   350 N Bearing Load    |    1 pointed forward on left axle; 1 pointed backward on right axle   |  Represents force required to accelerate the opposite side to make a turn, and the shear experienced by the truck.    |
|  Brake Force   |   450 N Bearing Load    |   1 at each axle both pointed forward   |   Represents force experienced on truck during a sudden brake.   |
|   Motor Weight   |   8.2 N Remote Force    |   Rough center of mass of motor pointed down; applied to bottom screw faces   |   Represents the force required to hold up the motor   |
|   Belt Tension   |   500 N Remote Force    |   Rough center of motor pulley pointed towards wheel pulley; Applied to motor mount face   |   Represents the effect on the motor mount from the tension created in both sides of the belt   |


# CAD Models

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cff80d3ccb1b5c6bba?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>
Steel 17-4PH


<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf18195d94a2d6a6bb?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>
Aluminum AlSi10Mg


# Steel vs Aluminum

The Steel 17-4 PH and Aluminum AlSi10Mg used in this study were selected because they are compatible with powder bed fusion. The steel is much stronger, but it also heavier than the aluminum. The generative designs for the two materials have nearly identical shapes, however the stress that they experience is very different. In the stress analysis image below, blue represents low stress and green represents medium stress. For this design, the stress was not significant enough such that the aluminum model and the steel model needed to diverge in shape, but as seen below, the aluminum experiences more internal stress than the steel version because it’s weaker. In many cases with generative design, this can lead to an entirely different design shape. I chose to use the steel version of the design to create my powder printed nylon model. 

![](/assets/img/generative/Stress.png)


# Critique on Generative Design

Generative Design is cool and it can be useful in the right contexts, but it takes a lot of setup and consideration that makes it excessive for some applications. Because the AI must know where it must and cannot build material, it requires the designer to design very specific preserved and obstacle geometries. This combined with carefully curated load cases, the computing time that it takes to iterate generative design parts, and making form tool adjustments to fix creases can cause generative design to take much longer than creating a basic solid body design. When designing small components using generative design can just overcomplicate the design without substantially benefiting it. However, for high strength and low mass applications such as those demanded for aircraft design, this extra time is worth it to create the perfectly specific design. 


  
# Demonstration

![](/assets/img/generative/Pulley.GIF)
![](/assets/img/generative/Turning.GIF)


# Image Gallery

{% include gallery caption="" %}
