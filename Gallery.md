The difference between Blender's built in distributions and this addon can clearly be seen.

Neither random nor jittered particles ensure reasonable spacing between particles, 
and the jittered pattern forms clear repetitions.

![](images/planar_demo.png)

Even with my horrible programmer art, the addon makes forests look more forest-y. 
Trees often don't leave random patches of grass, or overlap each other.
Note the particle density is the same on both cases.

![](images/forest.png)

The addon can also evenly distribute less particles than there are faces - Blender's Jittered Particles have problems with this.

![](images/pretzel.png)

Using the density option, you can control where particles appear more tightly.

![](images/density_demo.png)

You can fill volumes with particles as well. None of these balls overlap, thanks to the addon.

![](images/volume.png)

Using the "Patchy" noise type, you can encourage the the particles to clump together.

![](images/patchiness.png)