---
title: /voxel-physics-engine
layout: page
permalink: /voxel-physics-engine
---

# Voxel Physics Engine
<hr>

*For a technical explanation of the physics go to* <a href="./voxel-physics">*Physics Explained →*</a>

## Inspiration
I wanted to work on a physics project because it has always been interesting to me. I also wanted to try something different than the norm, so I remembered Teardown which has voxel physics with destruction, and I really wanted to recreate it. Altough it didn't really seem reasonable to get a result close to the physics in Teardown, I still wanted to see how close I could get. So I started this project as a school project where the goal was to make 3D box physics, so no interesting shapes, just boxes. Then I worked on this project for a bit more than half a year. With result I'm very happy with.

## Physics

started off struggeling a lot because of source, when I switched views and looked into box 2d, and used itteretive constraint solving from 2d source. then converting to basic voxel collision detection was easy. a lot of time and ideas for different optimizing techniqes for detection. A lot of itterations to create the current engine.

## Destruction

destruction is very satisfying and works well, but I take the easy way out by doing a basic flood fill over time. System for destroying can still be improved alot.

## Kudzu

Creation of kudzu engine based on my project. Working in team, center of mass, voxel renderer instead of mesh renderer. Integration with kudzu. my contributions to kudzu. Kudzu shown to work as an engine becasue of Zentera.