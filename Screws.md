# Metric bolts and nuts placeholders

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
<td>Some walls</td>
<td><pre>
use &lt;agentscad/mx-screw.scad&gt;
module showcaseWalls( wh1, wh2, ww=200, wp=20 ) {
    translate ( [0,wp/2,0] )  {
        color( "LightSkyBlue" )
        translate ( [0,0,-(wh2+wh1)/2] )
            cube( [ww,wp,wh2], center=true );
        color( "DodgerBlue" )
        translate ( [0,0,0] )
            cube( [ww,wp,wh1], center=true );
    }
}
showcaseWalls (3,10,15);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-01-walls.png" width="200"/></td>
</tr>
<tr>
<td>Bolt passage</td>
<td><pre>
...
screw = M3(10,3);
difference() {
    showcaseWalls (3,10,15);
    mxBoltPassage (screw);
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-02-bolt-passage.png" width="200"/></td>
</tr>
<tr>
<td>Allen bolt</td>
<td><pre>
#mxBoltAllen  (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-03-bolt-allen.png" width="200"/></td>
</tr>
<tr>
<td>Hexagonal bolt</td>
<td><pre>
#mxBoltHexagonal  (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-04-bolt-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Tight passage<br>allen</td>
<td><pre>
...
screw = M3(10,3);
difference() {
    showcaseWalls (3,10,15);
    mxBoltAllenPassage (screw);
}
%mxBoltAllen (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-05-tight-allen.png" width="200"/></td>
</tr>
<tr>
<td>Tight passage<br>hexagonal</td>
<td><pre>
...
screw = M3(10,3);
difference() {
    showcaseWalls (3,10,15);
    mxBoltHexagonalPassage (screw);
}
%mxBoltHexagonal (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-06-tight-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Nut passage</td>
<td><pre>
...
difference() {
    showcaseWalls (3,10,15);
    mxBoltHexagonalPassage (screw);
    translate( [0,0,-mxGetThreadL(screw)] )
        mxNutPassage (screw);
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-07-nut-passage.png" width="200"/></td>
</tr>
<tr>
<td>Hexagonal nut</td>
<td><pre>
...
translate( [0,0,-mxGetThreadL(screw)] )
    %mxNutHexagonal (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-08-nut-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Square nut</td>
<td><pre>
...
translate( [0,0,-mxGetThreadL(screw)] )
    %mxNutSquare (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-09-nut-square.png" width="200"/></td>
</tr>
<tr>
<td>Hexagonal nut passage</td>
<td><pre>
...
difference() {
    showcaseWalls (3,10,15);
    mxBoltHexagonalPassage (screw);
    translate( [0,0,-mxGetThreadL(screw)] )
        mxNutHexagonalPassage (screw);
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-10-nut-tight-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Square nut passage</td>
<td><pre>
...
difference() {
    translate ( [0,-3,0] )
        showcaseWalls (3,10,15);
    mxBoltPassage (screw);
    translate( [0,0,-mxGetThreadL(screw)+4] )
        mxNutSquarePassage (screw);
}
%mxBoltHexagonal (mxClone(screw,12));
translate( [0,0,-mxGetThreadL(screw)+4] )
    %mxNutSquare (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-11-nut-tight-square.png" width="200"/></td>
</tr>
</table>
