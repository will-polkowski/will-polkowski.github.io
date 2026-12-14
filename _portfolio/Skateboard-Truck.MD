---
title: "Skateboard Truck"
excerpt: "An electric skateboard truck created using generative design."
header:
  image: /assets/img/generative
  teaser: /assets/img/generative
gallery:
  - image_path: /assets/img/generative
  - image_path: /assets/img/generative
  - image_path: /assets/img/generative
  - image_path: /assets/img/generative
  - image_path: /assets/img/generative

# Table of Conents
toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars
   
---

# CAD Models

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cff80d3ccb1b5c6bba?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>
Steel 17-4PH

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf18195d94a2d6a6bb?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>
Aluminum AlSi10Mg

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


  
# Image Gallery 

{% include gallery caption="" %}
