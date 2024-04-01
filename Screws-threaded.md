# Full functional threads 3D printable

## Prerequisites

[[See instructions here|Prerequisites]]

## Adapt the reading to the standard you need

This tutorial applies to all standards. The examples are given for metric coarse standard.

Changes to do in the reading to adapt to other standards are summarized in this table:
* MXC: Metric Coarse standard (International standard)
* MXF: Metric Fine standard (International standard)
* UNC: Unified National Coarse standard (US standard)
* UNF: Unified National Fine standard (US standard)
* BSW: British Standard Whitworth standard (UK standard)
* BSF: British Standard Fine standard standard (UK standard)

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
<td><pre>mx-thread.scad</pre></td>
<td><pre>mx-thread.scad</pre></td>
<td><pre>mxf-thread.scad</pre></td>
<td><pre>unc-thread.scad</pre></td>
<td><pre>unf-thread.scad</pre></td>
<td><pre>bsw-thread.scad</pre></td>
<td><pre>bsf-thread.scad</pre></td>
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
<td><pre>mxThread</pre></td>
<td><pre>mxThread</pre></td>
<td><pre>mxfThread</pre></td>
<td><pre>uncThread</pre></td>
<td><pre>unfThread</pre></td>
<td><pre>bswThread</pre></td>
<td><pre>bsfThread</pre></td>
</tr>
<tr>
<td><pre>M6</pre></td>
<td><pre>M6</pre></td>
<td><pre>MF6</pre></td>
<td><pre>UNC1_4</pre></td>
<td><pre>UNF1_4</pre></td>
<td><pre>BSW5_32</pre></td>
<td><pre>BSF5_32</pre></td>
</tr>
</table>

This very simple code shows differences between standards:
* [Thread comparison code](https://github.com/GillesBouissac/agentscad/blob/master/test/threads/test-thread-comparison.scad)

<img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/thread-comparison.png" width="600"/>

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

