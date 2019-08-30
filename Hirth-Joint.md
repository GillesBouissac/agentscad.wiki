
# Hirth Joint library

## Prerequisites

What you need:
  * Install [OpenSCAD](https://www.openscad.org/)
  * Install libraries (see below)
  * Create a new file in OpenSCAD and type samples listed here.

Folowing libraries must be installed in `%USERPROFILE%\Documents\OpenSCAD\libraries`
The folder `libraries` might not exist you have to create it yourself.

Download as ZIP and unzip in libraries:
* https://github.com/openscad/scad-utils
* https://github.com/GillesBouissac/agentscad

The result should be:
```
  %USERPROFILE%
    \__Documents
       \__ OpenSCAD
           \__ libraries
               \__ agentscad
               \__ scad-utils
```

## Tutorial

<table>
<tr>
<th>Step</th>
<th>Code</th>
<th>Result</th>
</tr>
<tr>
<td>Sinusoidal</td>
<td><pre>
use &lt;agentscad/hirth-joint.scad&gt;
$fn=100;
// Sinusoidal profile
//   Radius:       10 mm
//   Nb tooth:     21
//   Tooth height: 1.2 mm
hirthJointSinus( 10, 21, 1.2 );
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/hirth-joint-sinus.png" width="200"/></td>
</tr>
<tr>
<td>Shoulder</td>
<td><pre>
use &lt;agentscad/hirth-joint.scad&gt;
$fn=100;
// Sinusoidal profile with shoulder
//   Radius:          10 mm
//   Nb tooth:        21
//   Tooth height:    1.2 mm
//   Shoulder height: 2 mm
hirthJointSinus( 10, 21, 1.2, 2 );
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/hirth-joint-shoulder.png" width="200"/></td>
</tr>
<tr>
<td>Inlay</td>
<td><pre>
use &lt;agentscad/hirth-joint.scad&gt;
$fn=100;
// Sinusoidal profile with shoulder and inlay
//   Radius:          10 mm
//   Nb tooth:        21
//   Tooth height:    1.2 mm
//   Shoulder height: 2 mm
//   Inlay height:    1 mm
hirthJointSinus( 10, 21, 1.2, 2, 1 );
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/hirth-joint-inlay.png" width="200"/></td>
</tr>
<tr>
<td>Triangle</td>
<td><pre>
use &lt;agentscad/hirth-joint.scad&gt;
$fn=100;
// Triangle profile
//   Radius:          10 mm
//   Nb tooth:        21
//   Tooth height:    1.2 mm
//   Shoulder height: 1 mm
//   Inlay height:    1 mm
hirthJointTriangle( 10, 21, 1.2, 1, 1 );
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/hirth-joint-triangle.png" width="200"/></td>
</tr>
<tr>
<td>Rectangle</td>
<td><pre>
use &lt;agentscad/hirth-joint.scad&gt;
$fn=100;
// Rectangle profile
//   Radius:          10 mm
//   Nb tooth:        21
//   Tooth height:    1.2 mm
//   Shoulder height: 1 mm
//   Inlay height:    1 mm
hirthJointRectangle( 10, 21, 1.2, 1, 1 );
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/hirth-joint-rectangle.png" width="200"/></td>
</tr>
<tr>
<td>Passage</td>
<td><pre>
use &lt;agentscad/hirth-joint.scad&gt;
$fn=100;
// Inlay passage
//   Radius:          10 mm
//   Inlay height:    1 mm
difference() {
    translate( [0,0,-2] )
        cylinder( r=15, h=4, center=true );
    hirthJointPassage( 10, 1.2, 1, 1 );
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/hirth-joint-passage.png" width="200"/></td>
</tr>
</table>
