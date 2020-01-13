
# Canvas and Lithophane library

## Prerequisites

[[See instructions here|Prerequisites]]

## Cheat Sheet

![Canvas Sheet](https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/cheatsheet-canvas.svg)

## Tutorial

<table>
<tr>
<th>Step</th>
<th>Code</th>
</tr>

<tr>
    <td rowspan="2">Prepare</td>
    <td><pre>
Use <a href="https://github.com/JustinSDK/img2gray">img2gray</a> to convert your image to a scad file:
$ pip install opencv-python
$ python img2gray.py <a href="http://clipart-library.com/clipart/709738.htm">clipart-library-penguin.jpg</a> clipart-library-penguin.scad
The output scad file contains a single function derived from the file name:
            levels_clipartlibrarypenguin()
</br>
Then in a new file, import required libraries before we start:
</br>
use &lt;agentscad/extensions.scad&gt;
use &lt;agentscad/mesh.scad&gt;
use &lt;agentscad/canvas.scad&gt;
use &lt;clipart-library-penguin.scad&gt;
</br>
// We use $fn for number of pixels to be able to have fast rendering
//   during design. We can set $fn to higher value for final rendering.
$fn=50;
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-01-prepare.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Flat</td>
    <td><pre>
// Creates an empty canvas with dimension and number of pixels
empty      = newCanvas( [200,100], [2*$fn,$fn] );
// Load image levels
penguin    = levels_clipartlibrarypenguin();
// Draw the image in the canvas
canvas     = drawImage ( penguin, empty );
// Makes a 3D mesh with canvas
flat       = canvas2mesh( canvas );

// Render the mesh
meshPolyhedron ( flat );
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-02-simple-flat.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Resize</td>
    <td><pre>
...
// Draw the image resized
// preserves aspect ratio is on, these 3 method gives same result:
// canvas     = drawImage ( penguin, empty, size=[40,40] );
// canvas     = drawImage ( penguin, empty, size=[40,undef] );
// canvas     = drawImage ( penguin, empty, size=[40,&lt;any number&gt;] );
// canvas     = drawImage ( penguin, empty, size=[40] );
// canvas     = drawImage ( penguin, empty, size=[&lt;any number&gt;,40] );
// The missing or incorrect value is ignored and recomputed
canvas     = drawImage ( penguin, empty, size=[150,40] );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-03-resize.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Ratio</td>
    <td><pre>
...
// Draw the image resized, preserve aspect ratio is off
// Now the image is squashed to fit the dimension specified
canvas     = drawImage ( penguin, empty, size=[150,40], preserve=false );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-04-aspect-ratio.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Move</td>
    <td><pre>
...
// Draw the image moved, preserve aspect ratio is on
// Now the image is moved in the canvas at specified position
canvas     = drawImage ( penguin, empty, size=[40], start=[150,10] );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-05-move.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Crop</td>
    <td><pre>
...
// Gets a small part of the image
// Remember image 'y' goes from top to bottom
// Note: this is faster to crop the image using image tools :)
eyes       = imageCrop( penguin, size=[60,30], start=[20,15]);
canvas     = drawImage ( eyes, empty );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-06-crop.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">First layer</td>
    <td><pre>
...
// Specify a first layer thickness
flat       = canvas2mesh( canvas, minlayer=10 );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-07-first-layer.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Thickness</td>
    <td><pre>
...
// Specify image thickness
flat       = canvas2mesh( canvas, thickness=10 );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-08-thickness.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Skin</td>
    <td><pre>
...
// If we don't need base plate
flat       = canvas2mesh( canvas, skin=true );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-09-skin.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Negative</td>
    <td><pre>
...
// Negative image
flat       = canvas2mesh( canvas, positive=false );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-10-negative.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Cylinder</td>
    <td><pre>
...
// The canvas MUST have size [2,1] for correct projection on cylinder
empty      = newCanvas( [2,1], [2*$fn,$fn] );
...
// Projection of the points on a cylinder
// The cylinder can modify aspect ration as well
// To prevent this must height=3.14*radius
//    This is done by default if we don't give either radius or height
projected  = projectCylinder( getMeshVertices(flat), radius=50 );
bent       = newMesh( projected, getMeshFaces(flat) );
meshPolyhedron ( bent );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-11-cylinder.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Sphere</td>
    <td><pre>
...
// The canvas MUST have size [2,1] for correct projection on sphere
empty      = newCanvas( [2,1], [2*$fn,$fn] );
...
// Reduce image to avoid ugly triangles on top of sphere
// Everything we've seen (crop/scale/move/negative...) works
//   works here as well
canvas     = drawImage ( penguin, empty, [undef,0.5] );

// The sphere is a closed volume we only need the surface
flat       = canvas2mesh( canvas, skin=true );

// Projection of the points on a sphere
projected  = projectSphereCylindrical( getMeshVertices(flat), radius=100 );
bent       = newMesh( projected, getMeshFaces(flat) );
meshPolyhedron ( bent );
...
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/canvas-12-sphere.png" width="200"/></td>
</tr>

</table>
