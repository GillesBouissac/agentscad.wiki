# Full functional bolts 3D printable

## Prerequisites

What you need:
  * Install [OpenSCAD](https://www.openscad.org/)
  * Install libraries (see below)
  * Create a new file in OpenSCAD and type samples listed here.

Folowing libraries must be installed in `%USERPROFILE%\Documents\OpenSCAD\libraries`
The folder `libraries` might not exist you have to create it yourself.

Download as ZIP and unzip in libraries:
Just download as ZIP and unzip in libraries:

  * https://github.com/openscad/scad-utils
  * https://github.com/openscad/list-comprehension-demos
  * https://github.com/GillesBouissac/agentscad

The result should be:

```
  %USERPROFILE%
    \__Documents
       \__ OpenSCAD
           \__ libraries
               \__ agentscad
               \__ list-comprehension-demos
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
<td>Hexagonal nut</td>
<td><pre>
use &lt;agentscad/mx-screw.scad&gt;
use &lt;agentscad/mx-thread.scad&gt;
<br>
$fn=50;
screw  = M6();
mxNutHexagonalThreaded(screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-thread-01-nut-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Square nut</td>
<td><pre>
use &lt;agentscad/mx-screw.scad&gt;
use &lt;agentscad/mx-thread.scad&gt;
<br>
$fn=50;
screw  = M6();
mxNutSquareThreaded(screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-thread-02-nut-square.png" width="200"/></td>
</tr>
<tr>
<td>Hexagonal bolt</td>
<td><pre>
use &lt;agentscad/mx-screw.scad&gt;
use &lt;agentscad/mx-thread.scad&gt;
<br>
// M6 bolt with 10mm thread length
$fn=50;
screw  = M6();
mxBoltHexagonalThreaded(screw,10);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-thread-03-bot-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Allen bolt</td>
<td><pre>
use &lt;agentscad/mx-screw.scad&gt;
use &lt;agentscad/mx-thread.scad&gt;
<br>
// M6 bolt with 20mm thread length
$fn=50;
screw  = M6();
mxBoltAllenThreaded(screw,20);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-thread-04-bot-allen.png" width="200"/></td>
</tr>
<tr>
<td>Internal Thread alone</td>
<td><pre>
use &lt;agentscad/mx-screw.scad&gt;
use &lt;agentscad/mx-thread.scad&gt;
<br>
// M6 bolt with 20mm thread length
$fn=50;
screw  = M6();
mxThreadInternal(screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-thread-05-thread-internal.png" width="200"/></td>
</tr>
<tr>
<td>External Thread alone</td>
<td><pre>
use &lt;agentscad/mx-screw.scad&gt;
use &lt;agentscad/mx-thread.scad&gt;
<br>
// M6 bolt with 20mm thread length
$fn=50;
screw  = M6();
mxThreadExternal(screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-thread-06-thread-external.png" width="200"/></td>
</tr>
</table>

