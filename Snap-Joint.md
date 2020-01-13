
# Snap Joint library

## Prerequisites

[[See instructions here|Prerequisites]]

## Cheat Sheet

![Snap Joint Cheat Sheet](https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/cheatsheet-snap-joint.svg)


## Tutorial

<table>
<tr>
<th>Step</th>
<th>Code</th>
</tr>

<tr>
    <td rowspan="2">Internal</td>
    <td><pre>
use &lt;agentscad/snap-joint.scad&gt;
$fn=100;

// Simple internal part
//   with default values
joint = newSnapCircleInt ();
snapJoint(joint);

</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-01-int.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">External</td>
    <td><pre>
// Same with external part
//   copy of internal one

joint   = newSnapCircleInt ();
snapJoint(joint);
joint_e = newSnapCircleExt ( source=joint );
snapJoint(joint_e);

</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-02-int-ext.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Gap</td>
    <td><pre>
// Change gap between int and ext
//   with $gap

$gap = 1;

joint   = newSnapCircleInt ();
snapJoint(joint);
joint_e = newSnapCircleExt ( source=joint );
snapJoint(joint_e);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-03-gap.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Springs</td>
    <td><pre>
// Activates springs on internal part
// Defaults to 5 leaves

joint   = newSnapCircleInt ( springs=true );
snapJoint(joint);
joint_e = newSnapCircleExt ( source=joint );
snapJoint(joint_e);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-04-cut.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Polygon</td>
    <td><pre>
// Makes a polygonal joint
// Defaults to 5 edges/leaves

joint   = newSnapPolygonInt(springs=true);
snapJoint(joint);
joint_e = newSnapPolygonExt(source=joint);
snapJoint(joint_e);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-05-poly-5.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Polygon 4</td>
    <td><pre>
// Makes a polygonal joint
// Forces 4 edges/leaves

joint   = newSnapPolygonInt (
    leaves=4,
    springs=true );
snapJoint(joint);
joint_e = newSnapPolygonExt(source=joint);
snapJoint(joint_e);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-06-poly-4.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">One Time Joint</td>
    <td><pre>
// Activates springs on external
//   part which makes a one time
//   joint (cannot be removed)

joint   = newSnapCircleInt ();
snapJoint(joint);
joint_e = newSnapCircleExt (
    source=joint,
    springs=true );
snapJoint(joint_e);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-07-cut-ext.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Height/Thickness</td>
    <td><pre>
// Tunes joint height/thickness

joint   = newSnapCircleInt (
    height    = 10,
    thickness = 3,
    springs   = true );
snapJoint(joint);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-08-height-thickness.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Hook</td>
    <td><pre>
// Tunes hook height/width

joint   = newSnapCircleInt (
    height    = 10,
    springs   = true,
    hook_h    = 5,
    hook_w    = 1.6 );
snapJoint(joint);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-09-hook.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Spring w</td>
    <td><pre>
// Tunes spring width

joint   = newSnapCircleInt (
    height    = 10,
    springs   = true,
    hook_h    = 5,
    hook_w    = 1.6,
    spring_w  = 5 );
snapJoint(joint);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-10-spring_w.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Spring a</td>
    <td><pre>
// Tunes spring inclinaison angle

joint   = newSnapCircleInt (
    height    = 10,
    springs   = true,
    hook_h    = 5,
    hook_w    = 1.6,
    spring_w  = 5,
    spring_a  = 33 );
snapJoint(joint);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-11-spring_a.png" width="200"/></td>
</tr>

<tr>
    <td rowspan="2">Cut</td>
    <td><pre>
// Tunes cutter width/distance

joint   = newSnapCircleInt (
    springs     = true,
    cutwidth    = 2,
    cutdistance = 7
);
snapJoint(joint);
</pre>
    </td>
</tr>
<tr>
    <td align="center"><img src="https://raw.githubusercontent.com/wiki/GillesBouissac/agentscad/img/snap-joint-12-cut-prms.png" width="200"/></td>
</tr>

</table>
