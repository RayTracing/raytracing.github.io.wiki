# Ray Tracing in One Weekend

- [Turner Whitted's seminal 1980 ray tracing paper](https://dl.acm.org/doi/10.1145/358876.358882#sec-comments)
### Chapter 1: Overview
  - [Fundamentals of Computer Graphics, 4th Ed, Marschner and Shirley](https://www.amazon.com/gp/product/1482229390/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=1482229390&linkCode=as2&tag=inonwe09-20&linkId=FYWORJLWAJOLB3L5)
  - [The Graphics Codex, Mcguire](http://graphicscodex.com/)
  - [Real-Time Rendering, 4th Ed, Akenine-Möller et al.](https://www.realtimerendering.com/)
  - [Computer Graphics: Principles and Practice_, 3rd Ed, Hughes et al.](https://www.amazon.com/gp/product/0321399528/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=0321399528&linkCode=as2&tag=inonwe09-20&linkId=HQRNNI5TVG2IVRMT)

### Chapter 2: Output an image
  - [stb_image](https://psgraphics.blogspot.com/2015/06/a-small-image-io-library-stbimageh.html)
  - [High Dynamic Range Imaging: Acquisition, Display, and Image-Based Lighting_, 2nd Ed, Reingard et al.](https://www.amazon.com/gp/product/012374914X/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=012374914X&linkCode=as2&tag=inonwe09-20&linkId=B74UC2G6HHKT3SSU)

### Chapter 3: The vec3 class
  - Create separate classes for points, displacements, colors, etc. [Example](https://gamedevelopment.tutsplus.com/tutorials/lets-build-a-3d-graphics-engine-points-vectors-and-basic-concepts--gamedev-8143)
  - Using the compiler to do dimensional analysis: velocity, length, time are different types
    - Found to be too cubersome in the 1990s
    - [Researchers at Dartmouth making a serious effort](https://github.com/ouj/safegi)

### Chapter 4: Rays, a simple camera, and background
  - Add an environment map to your background function
  - [A terrific history of environment mapping](http://www.pauldebevec.com/ReflectionMapping/)
  - The easiest mapping is to use a single image for the entire sphere of directions
  - [Example probes for use](http://www.pauldebevec.com/Probes/)

### Chapter 5: Adding a sphere
  - [Adding triangles using Barycentric methods](https://gamedev.stackexchange.com/questions/23743/whats-the-most-efficient-way-to-find-barycentric-coordinates)
  - Ellipses
  - Instancing
  - [Composite objects using CSG methods](http://xrt.wdfiles.com/local--files/doc%3Acsg/CSG.pdf)

### Chapter 6: Surface Normals and multiple objects
  - [Use a BVH](https://web.archive.org/web/20160329204935/http://www.vadimkravcenko.com/bvh-tree-building/)

### Chapter 8: Antialiasing
  - Implementation in the book is called "Box filtering" ("Good enough" for most situations)
  - [Use a Gaussian-like filter instead](http://www.reedbeta.com/blog/antialiasing-to-splat-or-not/)
  - Can either:
    - Uniformly sample the screen and weight the samples
    - Non-uniformly sample

### Chapter 9: Diffuse Materials
  - "Ideal" diffuse is also called "[Lambertian](https://en.wikipedia.org/wiki/Lambert's_cosine_law)" and are used 99% of the time in graphics
  - Real diffuse objects are not exactly Lambertian
    - e.g. become specular at grazing angle

### Chapter 10: Metal
  - Have the color of the metal go to white at grazing angle
    - Schlick Approximation works for this
  - Can use the exact Fresnel equations. But [normal incident](https://interplayoflight.files.wordpress.com/2013/12/fresnelcolours.png) is usually adequate.

### Chapter 11: Dielectrics
  - [Filtering of light within a dielectric](http://www.prestoimages.net/imagecapture/images/rd10335/10335_1980187.jpeg)
  - Can be modeled by exponential decay, covered well in the [Beer's Law section](https://www.flipcode.com/archives/Raytracing_Topics_Techniques-Part_3_Refractions_and_Beers_Law.shtml)

### Chapter 12: Positionable camera
  - Replace the camera parameter setting in the book with a [camera matrix](https://en.wikipedia.org/wiki/Camera_matrix).

### Chapter 13: Defocus Blur
  - [Match a real camera](https://people.eecs.berkeley.edu/~barsky/VisRendPapers/survey1.pdf)
  - [Match a real lens](http://groups.csail.mit.edu/graphics/classes/CompPhoto06/html/lecturenotes/21_Lenses_6.pdf)

### Chapter 14: Where next?
  - Make it physically accurate
    - Use spectra instead of RGB
    - [Confirm your results with a color checker](http://www.babelcolor.com/colorchecker-2.htm#CCP2_data): X-Rite ColorChecker Classic (MSCCC)
  - Generate animations
    - Lots of movies use a ray traced system (most, actually)
    - [Disney](http://www.disneyanimation.com/technology/innovations/hyperion)
    - [Pixar](http://graphics.pixar.com/library/)
    - [Solid Angle](https://www.arnoldrenderer.com/arnold/research/)
  - [Make it fast!](https://www.highperformancegraphics.org)


<br />

# Ray Tracing the Next Week
### Chapter 2: Motion Blur
  - [Introduced in 1984 by Rob Cook](https://artis.inrialpes.fr/Enseignement/TRSA/CookDistributed84.pdf)

### Chapter 3: A Bounding Volume Hierarchy (BVH)
  - Use the Surface Area Heuristic (SAH)
    - When choosing among potential partitions, the partition that minimizes the surface area of the sum of the volumes of the sub-trees is almost always good (and naively best)
    - [SAH-Build that cuts on the longest axis](http://psgraphics.blogspot.com/2016/03/a-simple-sah-bvh-build.html)


### Chapter 5: Perlin Noise
  - [Fantastic tool by Andrew Kensler that explains how it works](http://eastfarthing.com/blog/2015-04-21-noise/)


### Chapter 7: Lights
  - More efficient direct lighting can be implemented by 
    - Sending shadow rays
    - Importance sample by sending more rays toward lights

### Chapter 8: Instances
  - The more general implementation is transformation matrices
    - Collapse all composite transforms into one matrix
  - Surface normal scaling is a well-known gotcha

### Chapter 9: Volumes
  - [A derivation of the ray-constant-medium intersection](http://psgraphics.blogspot.com/2013/11/scattering-in-constant-medium.html)
  - [Add nonuniform densities](http://psgraphics.blogspot.com/2009/05/neat-trick-for-ray-collisions-in.html)


<br />


# Ray Tracing The Rest of Your Life

### Chapter 2: A Simple Monte Carlo Program
  - [Paper on how jittering changes convergence rates](http://mentallandscape.com/Papers_siggraph96.pdf)

### Chapter 8: Ortho-normal bases
  - [Quickly generate ortho-normal bases](https://orbit.dtu.dk/en/publications/building-an-orthonormal-basis-from-a-3d-unit-vector-without-norma)

### Additional Resources:
  - [Physically Based Rendering_ Pharr et al.](http://www.pbr-book.org/)
  - [Advanced Global Illumination_, 2nd Ed, Dutre et al](https://www.amazon.com/Advanced-Global-Illumination-Philip-Dutre/dp/1568813074)
  - [Principles of Digital Image Synthesis, Glassner](http://www.realtimerendering.com/blog/principles-of-digital-image-synthesis-now-free-for-download/)
  - [An Introduction to Ray Tracing, Glassner](http://www.realtimerendering.com/blog/an-introduction-to-ray-tracing-is-now-free-for-download/)
  - [Realistic Image Synthesis Using Photon Mapping, Jensen](https://www.amazon.com/Realistic-Image-Synthesis-Photon-Mapping/dp/1568811470)
