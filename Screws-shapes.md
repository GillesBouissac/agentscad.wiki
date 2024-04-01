# Tutorial for screws, bolts and nuts shapes and passages

## Prerequisites

[[See instructions here|Prerequisites]]

## Adapt the reading to the standard you need

This tutorial applies to all standards. The examples are given for metric coarse standard.

Changes to do in the reading to adapt to other standards are summarized in this table:
* MXC: Metric Coarse standard (International standard)
* MXF: Metric Fine standard (International standard)
* UNC: Unified National Coarse standard (US standard)
* UNF: Unified National Fine standard (US standard)
* BSW: British Standard Whitworth (UK standard)
* BSF: British Standard Fine (UK standard)

<table>
<tr>
<th>Tutorial code</th>
<th>MXC</th>
<th>MXF</th>
<th>UNC</th>
<th>UNF</th>
<th>BSW</th>
<th>BSF</th>
</tr>
<tr>
<td><pre>mx-screw.scad</pre></td>
<td><pre>mx-screw.scad</pre></td>
<td><pre>mxf-screw.scad</pre></td>
<td><pre>unc-screw.scad</pre></td>
<td><pre>unf-screw.scad</pre></td>
<td><pre>bsw-screw.scad</pre></td>
<td><pre>bsf-screw.scad</pre></td>
</tr>
<tr>
<td><pre>mxBolt</pre></td>
<td><pre>mxBolt</pre></td>
<td><pre>mxfBolt</pre></td>
<td><pre>uncBolt</pre></td>
<td><pre>unfBolt</pre></td>
<td><pre>bswBolt</pre></td>
<td><pre>bsfBolt</pre></td>
</tr>
<tr>
<td><pre>mxNut</pre></td>
<td><pre>mxNut</pre></td>
<td><pre>mxfNut</pre></td>
<td><pre>uncNut</pre></td>
<td><pre>unfNut</pre></td>
<td><pre>bswNut</pre></td>
<td><pre>bsfNut</pre></td>
</tr>
<tr>
<td><pre>mxClone</pre></td>
<td><pre>mxClone</pre></td>
<td><pre>mxfClone</pre></td>
<td><pre>uncClone</pre></td>
<td><pre>unfClone</pre></td>
<td><pre>bswClone</pre></td>
<td><pre>bsfClone</pre></td>
</tr>
<tr>
<td><pre>M3</pre></td>
<td><pre>M3</pre></td>
<td><pre>MF3</pre></td>
<td><pre>UNC_N5</pre></td>
<td><pre>UNF_N5</pre></td>
<td><pre>BSW5_32</pre></td>
<td><pre>BSF5_32</pre></td>
</tr>
</table>

Direct access to the code of the tutorial for each standard:
* [Metric Coarse tutorial code](https://github.com/GillesBouissac/agentscad/blob/master/test/screws/test-mx-screw-tutorial.scad)
* [Metric Fine tutorial code](https://github.com/GillesBouissac/agentscad/blob/master/test/screws/test-mxf-screw-tutorial.scad)
* [UNC tutorial code](https://github.com/GillesBouissac/agentscad/blob/master/test/screws/test-unc-screw-tutorial.scad)
* [UNF tutorial code](https://github.com/GillesBouissac/agentscad/blob/master/test/screws/test-unf-screw-tutorial.scad)
* [BSW tutorial code](https://github.com/GillesBouissac/agentscad/blob/master/test/screws/test-bsw-screw-tutorial.scad)
* [BSF tutorial code](https://github.com/GillesBouissac/agentscad/blob/master/test/screws/test-bsf-screw-tutorial.scad)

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
use &lt;agentscad/lib-screw.scad&gt;
use &lt;agentscad/mx-screw.scad&gt;
...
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
    translate( [0,0,-screwGetThreadL(screw)] )
        mxNutPassage (screw);
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-07-nut-passage.png" width="200"/></td>
</tr>
<tr>
<td>Hexagonal nut</td>
<td><pre>
...
translate( [0,0,-screwGetThreadL(screw)] )
    %mxNutHexagonal (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-08-nut-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Square nut</td>
<td><pre>
...
translate( [0,0,-screwGetThreadL(screw)] )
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
    translate( [0,0,-screwGetThreadL(screw)] )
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
    translate( [0,0,-screwGetThreadL(screw)+4] )
        mxNutSquarePassage (screw);
}
%mxBoltHexagonal (mxClone(screw,12));
translate( [0,0,-screwGetThreadL(screw)+4] )
    %mxNutSquare (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-11-nut-tight-square.png" width="200"/></td>
</tr>
</table>
