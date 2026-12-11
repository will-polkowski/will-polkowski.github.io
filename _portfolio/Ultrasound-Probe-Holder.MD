---
title: "Ultrasound Probe Holder"
excerpt: "A device that allows a one handed nurse to easily control an ultrasound probe."
header:
  image: /assets/img/Ultrasound
  teaser: /assets/img/Ultrasound
gallery:
  - image_path: /assets/img/Ultrasound
  - image_path: /assets/img/Ultrasound
  - image_path: /assets/img/Ultrasound
  - image_path: /assets/img/Ultrasound
  - image_path: /assets/img/Ultrasound

# Table of Conents
toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars
   
---

# Background
Ellie is a nurse at Vanderbilt University Medical Center who doesn’t have a left hand, but she hasn’t let that stop her from having a successful nursing career. However, there is one task that has given her some trouble. Nurses can use an ultrasound machine to locate veins when running IVs, and it can make it easier to find a good vein. However, doing this requires one hand to hold the ultrasound probe, and another to hold the needle for the IV. Ellie’s current work around is to tape the probe to her left nub, but she’s looking for a solution that provides better stability and looks more professional to reassure her patients. She needs this device to be compatible with two different probe sizes, and it needs to be able to be cleaned using germicide wipes. 


<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf339b3df712b06302?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>


# Design Specifications
I toyed around with several different ideas for designs but ultimately landed on my final design to make something that was simple, compact, and prioritized stability over unique degrees of freedom. To create good stability for both probe sizes, I decided to design an individual clip for each probe out of TPU 95A. I chose TPU because it would create substantial friction against the probe, and it would be able to flex around it. I then decided that imbedding magnets into the parts would be an easy and quick way to change out the clips. I designed the mount that attaches to Ellie’s wrist with the band so that it has a rim that extends around the clip to prevent the magnetic connection from shearing off. This interface was designed to be square so that the probe orientation could be rotated 90 degrees. The mount also has a curved end that follows the contour of her wrist. I decided to make this component out of Nylon because I wanted to use powder bed fusion to create the part, and it was also a skin-safe and easily cleanable material. I imbedded the magnets into the clips by pausing the filament printer at a specific layer and the resuming to seal them in. Because of the nature of powder printing, this was not possible for the mount, so I designed a magnet access hole it and an additional PLA press fit component to hold the magnet in place. While testing my device using the cast of Ellie’s hand and probe models, I observed that I needed to make the inner surface of the clips have a much more dramatic interference fit than I initially anticipated. When Ellie tested my device, she attached it to her palm instead of her wrist which gave her better mobility control over the probe. The device gave her sturdy control over the probe. 


# Top-down Modeling
This device was designed using Top-down or hybrid modeling, which is a CAD technique where individual parts can be designed in a single assembly file. This allows for much quicker component modeling because parts can reference each other without having to derive parameters between different files. It also saves time because components can be changed without having to constantly update the assembly. In this design, I leveraged top-down modeling by creating all of parts for the design in the same file. I imported separate part files for the two probes and Ellie’s hand, but all the custom components were made in Fusion’s hybrid modeling mode. This allowed me to project geometries between different components in a neat and organized way. This was especially helpful when I was designing the PLA p Using top-down modeling also allows for use of an as built joint that defines a components motion constraints by its sketch planes and feature directions. 

# Design Limitations
The major limitations of my design were that mounting it to the wrist doesn’t utilize Ellie’s full range of motion for her nub, doesn’t allow the probe to rotate around its axis, and the clips are susceptible to fail over time because of creep in the TPU. If I had more time and were to continue iterate on the design, I would change the mount to follow the contour of Ellie’s palm more than her wrist, use a thumb screw to assist in securing the probes in the clips to account for any changes in the parts from creep, and use Velcro straps instead of the silicone watch bands to make it quicker to put on (although also harder to clean). Using the thumb screw to attach the probe would allow the design to contain just one clip. Simplifying to a single clip would also make it easier to incorporate a detent wheel that can be concentric with the clip to allow for rotation about the axis of the probe. 
  

# Image Gallery 

{% include gallery caption="In order (left to right, top to bottom): Final Iteration Pliers, Final Iteration Jaws, Dovetail Test 1, Dovetail Test 2, and Iteration 1 Pliers" %}
