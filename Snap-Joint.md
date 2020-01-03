
# Snap Joint library

## Prerequisites

[[See instructions here|Home]]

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
use &lt;agentscad/snap-joint.scad&gt;
$fn=100;
// Simple internal part
//   All parameters uses default values
joint = newSnapCircleInt ();
snapJoint( joint );
</pre>
    </td>
    <td><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-01-int.png" width="200"/></td>
</tr>

</table>
