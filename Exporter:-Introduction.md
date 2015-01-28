## Install exporter

### Install exporter

* STEP 1 – Look for A_Exporter.dle in the provided package

Download the plugin from the Github repository.

In the 3D Exporter folder you will find a file called A_Exporter.dle. Select it and copy it.

* STEP 2 – Install the plugin in 3Ds Max

You need to paste the file (A_Exporter.dle) inside the stdplugs folder in the installation directory of 3ds Max.

Start 3ds Max (restart it in case it was already opened) and you’ll now be able to export scenes into .EAD format from the Export menu.

## General Guidelines

There are several known limitations or advises that you should have in mind when creating 3D POIs.

* Objects with **more than 50.000** triangles might work, but it is possible that they cause glitches or behave
    strangely with the mesh vertices. If you have an object heavier than that, it is
    recommended to break it into pieces.

* There is not a determined polygons number limit in the Engine, since it depends mainly on the hardware. We have  
    tried very heavy scenes, having more than **1.000.000 triangles** in the scene and it caused problems over several
    devices. In addition, it depends a lot on the kind of scene you are working with. Animations and lights reduce
    performance substantially with large amounts of polygons. It is recommended that you make some performance tests
    in your device before planning your scene.

* There is a currently a limitation over lights. Only **four** in the same scene are supported.
     
* Currently, in some devices, only up to 50 bones deforming a mesh are allowed. Keep that in mind when building
    your characters or deforming objects. Deleting all the “helper” bones from the scene, and keeping only the ones
    that are actually deforming the mesh reduces the amount of bones importantly. Make sure to **Bake Animations**
    first.
     
* In some devices, only **power of two textures** are allowed. This means squared images of 128, 256, 512, 1024, 2048,
    4096 pixels each side, and so on. **Keep textures small to increase performance**.

* If you want to export separately two objects from the same scene, do not hide them, instead, delete them and
    save the scene as a different one before exporting.

## Naming Conventions

Some of the features and functions in the Browser use naming conventions in order to allow the engine to recognize those objects in a certain way. Here we will see some advices on how to organize correctly your scene, and the special naming conventions for the specific engine features.

### Organising your scene with names

It is always important to have your scene organized, so here you have some suggestions that you can adapt into your workflow to keep the names organized:

* It’s recommended not to use spaces, better use underscores.

* Use of prefixes that describe the type of object, followed by an underscore, and the object’s name. This way, when displayed in a list, all objects would be shown in alphabetical order, so all meshes together, all bones together, all lights together… _Example: mesh_rock_.

* If names length become too long, you can abbreviate it, and use “m” instead of “mesh”. Example: m_rock.
    When you have several objects into the scene, include the name of the object after the object’s type and before the specific part’s name. _Example: mesh_car01_wheel._

* If you are working with a character, for example, usually it will have the same object for the left and right parts of the body. You can use abbreviations to define the side to which each object belongs, like l for left and r for right. _Example: mesh_character01_hand_r (so just looking at the name, we know that we’re talking about the right hand model of the character01)._

* If you have a chain of objects or bones, like a finger or a tail, you can name all of them the same, with a number at the end. _Example: bone_character01_tail_01, bone_character01_tail_02, and so on…_

* Finally, when naming objects, use everything that helps you identifying that object by the name itself.

### Naming conventions

As mentioned before,** some features in the engine need an specific naming in the 3D scene’s objects so the engine** **can recognize them**. Some of them are **controllers, meshes and billboards**. This naming conventions are based in a specific prefix, and the name of the given object after that prefix. **Remember to always add an underscore after the prefix.**

**CONTROLLERS**

Controllers are the bones or structures that control the scene. In the Browser the controller will hold the animation.

   `ctl_objectname`

**MESHES**

The Browser will be able to change the alpha, texture and set click listener over the mesh object.

   `mesh_objectname`

**BILLBOARDS**

A billboard is an object, usually a plane, that is always facing the camera. It can be used for many purposes: lens flares, visible icons that are unaffected by the perspective, pois, smoke and fog effects, labels, sprites etc.

   `bb_objectname`