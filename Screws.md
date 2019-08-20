<table>
<tr>
<th>Step</th>
<th>Code</th>
<th>Result</th>
</tr>
<tr>
<td>Some walls</td>
<td><pre>
use &lt;screw.scad&gt;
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
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-block.png" width="200"/></td>
</tr>
<tr>
<td>Passage</td>
<td><pre>
use &lt;screw.scad&gt;
$fn=100;
module showcaseWalls( wh1, wh2, ww=200, wp=20 ) {
   ...
}
screw = M3(10);
difference() {
    showcaseWalls (3,10,15);
    mxScrewPassage  (screw,3);
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-passage.png" width="200"/></td>
</tr>
<tr>
<td>Allen</td>
<td><pre>
#screwAllen  (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-in-place.png" width="200"/></td>
</tr>
<tr>
<td>Hexagonal</td>
<td><pre>
#mxScrewHexagonal  (screw);
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-in-place-hexa.png" width="200"/></td>
</tr>
<tr>
<td>Tight passage<br>allen</td>
<td><pre>
...
screw = M3(10);
difference() {
    showcaseWalls (3,10,15);
    mxScrewAllenPassage  (screw,3);
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-tight-allen.png" width="200"/></td>
</tr>
<tr>
<td>Tight passage<br>hexagonal</td>
<td><pre>
...
screw = M3(10);
difference() {
    showcaseWalls (3,10,15);
    mxScrewHexagonalPassage  (screw,3);
}
</pre></td>
<td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/mx-screw-tight-hexa.png" width="200"/></td>
</tr>
</table>
