Visualisation of geometry queries:

Exaples you can find in this scenes:

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/2.0%20queries%20foldery.png)

What you need to know about geometry queries:

1. What are geometry queries?

https://blogs.msdn.microsoft.com/rezanour/2014/03/02/introduction-to-geometric-queries/

2. More information about queries in unity from Nvidia PhysX documentation:

http://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/guide/3.3.4/Manual/GeometryQueries.html

3. What main kinds of geometry queries we will use:

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/1.%20Queries.png)

4. What methods I visualized:

For Physics3D:

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/fizyka%203d%20zapytania.png)

For Physics2D:

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/fizyka2d%20zapytania.png)

5. What more we need to know about geometry queries:

Every method have 3 parts (I show you that on examples of raycasts):

- returned information about hit colliders

- shape and position in space of query

- filtering parameters

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/11.2.1%20Raycast%20filtrowanie.png)

How many objects queries returning?

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/11.%20Ilo%C5%9B%C4%87%20zwracanych%20element%C3%B3w.png)

How much memory those methods allocate(on Raycast example)?

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/11.3.%20Raycast%20Allokacje.png)

How we filtering colliders which we hit or overlap?

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/11.4.%20Filtrowanie.png)


IMPORTANT NOTE!
I created two main overload for all of methods for visualize geometry queries.
In first group we define all parameters like in in original method and result we set to first parametr in drawing method. Those overload are save because we get value from original method so if we define query in wrong way we will know that when we hit in nothing.

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/version2.png)

Also I created simpler version were define again query. So result in drawing method are independent from orginal query.

![alt tag](https://github.com/uvivagabond/Visualization-of-physics-in-Unity/blob/master/Wiki/Queries%20basic/version1.png)


SECOND IMPORTANT NOTE:
Always depends on result which you gain from query not visualizing methods. They could have errors (mostly in case of weird scales and rotation like minus values).



ERRORS (Queries in unity are not perfect)
... 
Some sweeps don't detect some kinds of colliders like edgeColliders2D, polygon2D and CompositeColliders2D.

