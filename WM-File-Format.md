The .WM files can be found in `G03_GDATA\D07_GWORLD`
 
It is safe to think of them as World Mesh files.
They contain the walkable area in the form of triangles that are all joined up.
It also contains a form of a QuadTree which seems to be split serialized into the file.

https://www.youtube.com/watch?v=FX1b2OpoCFE

Anywhere on a XZ coord that does not have a Y on a triangle under it is not walkable.


These files have quite a detailed structure. @LiamKarlMitchell or @Ane2 can write about it more later.


We load the mesh from these files for pathfinding.
However we have exported it to an OBJ and optimized with a program called [Atangeo Balancer](http://www.atangeo.com/products)

Please see our document here on polygon reduction.
https://docs.google.com/document/d/1TLX8mAcPRLdz4WIq_lkbNQckFZxQG-KLsaIV8wr-CxU/edit?usp=sharing


Path Finding is another topic we can go into later when @Ane2 has coded it.

Look at:
http://www.arongranberg.com/astar/docs/graph_types.php
http://gamedev.stackexchange.com/questions/68302/how-does-the-simple-stupid-funnel-algorithm-work
A*
http://www.ai-blog.net/archives/000152.html




# Structure


```C++
struct Vec3  {
  float x, y, z;
}

struct QuadtreeNode {
  Vec3 boxMin;
  Vec3 boxMax;
  unsigned int trisNumber;
  byte useTris; // maybe this was unsigned int....
  // some gaps 
  unsigned int * trisIndex; // 1 for each trisNumber if useTris is set to true
  unsigned int childNodes[4]; // Only 4 children can be had for each node in quad tree they divide by factor of 2.

}
```