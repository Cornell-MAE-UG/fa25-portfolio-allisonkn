---
layout: tilt-rotor
title: Wind Turbine Blade Design
description: Aerodynamic design and wind-tunnel testing of a three-blade rotor.
image: /assets/images/blade-design/blade-cad.jpg
order: 6
permalink: /projects/2026-blade-design/
---

<div class="tilt-rotor-page">
<div class="tr-project">

<h1>Wind Turbine Blade Design</h1>
<p><strong>Cornell University · MAE 4272 · Fall 2026</strong></p>

<p><strong>Project Overview</strong></p>
<p>Our team designed a three-blade wind turbine rotor for a benchtop wind tunnel. We aimed to produce as much mechanical power as possible at a wind speed of 5.3 m/s while staying within the test rig’s 2 W brake capacity and 2,000 rpm speed limit. We targeted about 1,420 rpm, which gives a tip-speed ratio of 5 (the blade tips travel five times as fast as the incoming wind).</p>

<p><strong>Design Process</strong></p>
<p>We selected the NACA 4412 airfoil using results from an earlier lab and tapered the chord from 25 mm at the root to 8 mm at the tip. We reduced the design angle of attack from about 5° to 2° after our model predicted that the initial design would exceed the brake’s power capacity. We twisted the blade along its span to maintain the 2° target at the design speed and used a MATLAB blade-element model to estimate power and check bending stress.</p>

<p><strong>Personal Contribution</strong></p>
<p>I helped translate the operating target into blade geometry by working through the spanwise velocity triangles, twist distribution, and linear chord taper. I also prepared velocity-triangle diagrams to show why the blade needs more pitch near the hub than near the tip.</p>

<p><strong>Testing Summary</strong></p>
<p>In the wind tunnel, we increased brake load in steps at each wind speed, recorded steady torque and rpm in LabVIEW, and calculated mechanical power as torque times angular speed. In the run nearest our design wind speed, the highest measured power was <strong>0.533 W at 1,859 rpm</strong> (tip-speed ratio 6.4). The model predicted 1.95 W at the design point, but the rotor stalled during the load sweep before reaching that operating speed.</p>

<figure class="tr-figure">
  <img class="img-fluid" src="{{ '/assets/images/blade-design/blade-cad.jpg' | relative_url }}" alt="CAD view of the tapered and twisted wind turbine blade">
  <figcaption>Final blade CAD. The blade spans 6 in from root to tip, and the hub brings the rotor radius to 7 in.</figcaption>
</figure>

<figure class="tr-figure">
  <img class="img-fluid" src="{{ '/assets/images/blade-design/power-vs-tsr.jpg' | relative_url }}" alt="Power versus tip-speed ratio, showing a measured maximum of 0.533 watts at 6.4 and a predicted design point of 1.95 watts at 5.0">
  <figcaption>Measured mechanical power versus tip-speed ratio for the run nearest the design wind speed, with the predicted design point marked for comparison.</figcaption>
</figure>

{% assign blade_photo = site.static_files | where: 'path', '/assets/images/blade-design/rotor-test.jpg' | first %}
{% if blade_photo %}
<figure class="tr-figure">
  <img class="img-fluid" src="{{ blade_photo.path | relative_url }}" alt="The assembled three-blade rotor mounted in the wind-tunnel test fixture">
  <figcaption>The assembled rotor mounted in the wind-tunnel test fixture.</figcaption>
</figure>
{% endif %}

</div>
</div>
