---
title: /voxel-physics-engine
layout: page
permalink: /voxel-physics-engine
---

# Voxel Physics Engine
<hr>

*For a technical explanation of the physics go to* <a href="./voxel-physics">*Physics Explained →*</a>

## Inspiration
For school we had make a custom engine feature. So I wanted to work on a physics project because it has always been interesting to me. I also wanted to try something different than the norm, so I remembered [Teardown](https://teardowngame.com/) which has voxel physics with destruction, and I really wanted to recreate it. Altough it didn't really seem reasonable to get a result close to the physics in [Teardown](https://teardowngame.com/), I still wanted to see how close I could get. So I started this project as a school project where the goal was to make 3D box physics, so no interesting shapes, just boxes. Then I worked on this project for a bit more than half a year. With result I'm very happy with.

## Physics

When I started this project I already had the goal in mind of creating voxel physics, but because it was my first 3D physics project I started out by working on 3D physics with OBB's (Oriented Bounding Boxes). This step was crucial for me to find out more about different types of collision detection and resolution methods. I started off using a Direct Impulse Resolution method, but I could not get a stable simulation. That was until I found out about Sequential Impulses. Because of [Box2D](https://box2d.org/) and their excelent documentation, and some other sources I was able to quickly implement Sequential Impulses for my OBB's.

<video controls src="media/126boxes.mp4" title="OBB Video"></video>

After getting physics in an acceptable state for OBB's I change the collision detection and contact generation to support voxel objects. The OBB's are still used for the early out, but not for creating contacts. The contacts are generated per voxel. It didn't take me a long time to implement this, but using a brute force approach has horible performance and has a few other differences. Another new issue that was introduced was mulitple voxels penetration which I solved by storing an 5 bit lookup number for the normal so it would not get inverted, the other 3 bits where used to determine what type of voxel it was, which is used to reduce the number of voxel to voxel checks. So the voxel physics data is only 1 byte per voxel.

So with some optimizations which include: basic sleep states, SAT early out, only checking overlapping areas and voxel types. My proof of concept looked like this.

<video controls src="media/final_product_demo.mp4" title="Title"></video>

## Kudzu

Creation of kudzu engine based on my project. Working in team, center of mass, voxel renderer instead of mesh renderer. Integration with kudzu. my contributions to kudzu. Kudzu shown to work as an engine becasue of Zentera.

## Destruction

destruction is very satisfying and works well, but I take the easy way out by doing a basic flood fill over time. System for destroying can still be improved alot.

