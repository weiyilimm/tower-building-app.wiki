The process of modelling the terrain and buildings in blender

[[_TOC_]]

# Terrain
## Sculpting terrain
The aesthetic of the app is to be very friendly, minimalistic and low poly (simplistic geometry). There were a few iterations of the terrain during its development. Out first attempt at a low poly triangular landscape was too simplistic and jagged. To compensate for this we tried a very smooth curvy surface, with rolling hills, however this looked too smooth and perfect, like plastic. Finally we settled on low poly design with much more detail, on a bigger map.

![image](uploads/91741aceeb9f796697dc916888e5e9d0/image.png)

To sculpt the terrain we just use Blenders sculpt mode utilising Dynamic Topology which modified the actual mesh of the object, appose to just moving around the existing vertices. This allows us to add and remove detail to create bigger and smaller triangles for a good low poly design.

Another advantage of using a low poly design, is it is very simple and puts a lot less load on a computer to render it compared with a very smooth mesh with many more vertices.

## Trees
To scatter trees across the map it is a lot of effort to model a tree and manually duplicate and move it across the map. Fortunately, blender is built in with a hair particle system. This system can randomly distribute duplicates of an object across the plane of an object. Initially these objects will perpendicular (parallel to the normal) of the plane.  
To modify this we need to set the objects velocity in the upwards direction (z) to a reasonable value e.g 0.4m/s.

![image](uploads/dbf2d38c1d8f21c6b35ee1b6be9afcd7/image.png)

Now we have our objects distributed across the map, however is the objects will be uniformly distributed. Ideally we want the objects to be less dense around the middle, where the buildings will be, and more dense around the edges of the map on the hills. The way we modify the density is by using a feature called weight painting. Weight painting allows you to create a heat map which specifies the density of the objects. 0 (blue) means no trees at all, 1 (red) means use the maximum density.

![image](uploads/6f47d9e5e231129537afbd109504892e/image.png)

## Baking in the shadows
The lighting in most game engines (including Unity) tends to be very limited. The shadows cast tend to be minimal if there at all. You can see this demonstrated using Blenders real time render engine Eevee.  
![image](uploads/ec0e0cf6c70d05375b170c923d2a94c6/image.png)

Blender however, has a ray traced renderer, Cycles. Using this render you can *bake* in "real" lighting and shadows into an image. Using this technique we can apply the image to the mesh to have fake shadows that look good. To apply an image to an objects material you need to do something called *unwrapping* the model. When you unwrap a mesh it essentially flattens it out so the image can be mapped onto the mesh. Here is an example of unwrapping a cube:  
![image](uploads/2e758776028ff076f44a4d993665ceab/image.png)  
[Reference ^](https://www.google.com/url?sa=i&url=https%3A%2F%2Fblender.stackexchange.com%2Fquestions%2F35203%2Fwhy-does-blender-warp-uv-pelt-when-unwrapping-tight-geometry&psig=AOvVaw0d_SbBsrfMjCIl-uXGMPNo&ust=1608033022466000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCJinvPmzze0CFQAAAAAdAAAAABAD)

You can then bake in the shadows to an image and this image can then be applied to a material in blender and/or Unity. In the image below you can see the baked in material in the top left and the image applied as a material to the mesh on the right hand side  
<!-- 4k baked lighting![baked_lighting](uploads/c0f1f2fef93afea5dd87132aecda5eab/baked_lighting.png) -->
![image](uploads/7fd06306475a3802468cc491187552ee/image.png)

# Buildings
## Gathering reference images - Using [PureRef](https://www.pureref.com/)
Firstly, It is important to gather reference images. If you base a design off of something existing, whether its real or some concept art, you will be able to achieve more accurate or interesting details in your design. It is also important to keep your images in view whilst you work. Having a second monitor is one solution but a better solution (and cheaper) is to use PureRef. This application overlays an art board (a canvas which you can add multiple images to) on top of any other application. This way, on the same screen, you can view multiple images whilst you work.

![image](uploads/bc180dfbb738fa95598d8e3992e8f107/image.png)

## Modelling
When confronted with a complicated model it can be a little overwhelming to start with. The trick to creating a complex object is to break it down into a series of primitive shapes. Shapes such as cubes, spheres or planes. You can then combine these shapes into the general shape of the object you are trying to model. Once you have the general shape you can start adding detail such as bevelling the edges or emboss/deboss the surface.

![image](uploads/e04b90665d3f9e6d37d8cbb508c085c1/image.png)

After modelling the objects, the next task is to assign materials to the surfaces. As a convention the primary and secondary materials are labelled "1 Primary" and "2 Secondary". These will appear as the first two materials in the list followed by any other materials the object uses. This means in unity we only have to change the first two materials rather than search through for the correct material for each object. Only the primary and secondary materials will be changeable to the user.

## Optimisation 
Some models, directly after being detailed up, will contain many vertices with many faces. If there is too much geometry in a model. On lightweight hardware like mobile devices, a lot of geometry can slow down a device. I sort of learnt the rough limit of detail when developing some early building models. To reduce the load on mobile devices the buildings need to be optimised. This means deleting any unnecessary faces and combining objects together (boolean) to simplify the overall model. Deleting the faces is very straightforward; any faces hidden within a mesh should go, any faces the camera will not see (e.g the underside of overhangs or underneath the building) should also go.