---
layout: tilt-rotor
title: Eddy Current Braking System
description: Feedback control design for a variable-mass CUAir airdrop payload.
image: /assets/images/eddy-current-braking/physical-system.png
order: 4
permalink: /projects/2026-eddy-current-braking/
---
<div class="tilt-rotor-page ecb-page">
<div class="tr-project">
<style>
.ecb-page .ecb-metrics {display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:12px;margin:24px 0;}
.ecb-page .ecb-metric {background:#f3f6f9;border:1px solid #dce4eb;border-radius:8px;padding:16px;color:#152334;}
.ecb-page .ecb-metric strong {display:block;font-size:1.5rem;color:#2877a5;}
.ecb-page .ecb-equation {background:#f3f6f9;border-left:3px solid #2877a5;padding:12px 16px;margin:12px 0;overflow-x:auto;color:#152334;}
.ecb-page .tr-figure img {width:100%;height:auto;object-fit:contain;}
.ecb-page .ecb-table {width:100%;border-collapse:collapse;margin:16px 0;}
.ecb-page .ecb-table th,.ecb-page .ecb-table td {padding:9px;border-bottom:1px solid #dce4eb;text-align:left;}
.ecb-page .ecb-table th {color:#2877a5;}
.ecb-page pre {overflow-x:auto;}
</style>
<div class="tr-hero">
  <p class="tr-kicker">MAE 3260 · System Dynamics and Control · Fall 2026</p>
  <h1>Eddy Current Braking System</h1>
  <p>Designing a feedback controller for a variable-mass payload descent system for Cornell University Unmanned Air Systems (CUAir).</p>
</div>
<div class="ecb-metrics">
  <div class="ecb-metric"><strong>3 lb</strong>Maximum payload</div>
  <div class="ecb-metric"><strong>150 ft</strong>Drop height</div>
  <div class="ecb-metric"><strong>3 m/s</strong>Landing speed limit</div>
  <div class="ecb-metric"><strong>50 ft</strong>Target radius</div>
</div>
<section class="tr-section">
<h2>Project Overview</h2>
<p>CUAir must deliver a payload of unknown mass close to a target while limiting its landing velocity. A passive braking mechanism tuned for one payload weight may allow heavier payloads to descend too quickly, while lighter payloads may spend too much time in the air and drift away from the target. Our group investigated an actively controlled eddy current brake to address this tradeoff.</p>
<p><strong>My contribution:</strong> I translated the mission requirements into controller design criteria, derived the PID gain equations through pole matching, and used MATLAB to evaluate the theoretical closed-loop response.</p>
<figure class="tr-figure"><img src="{{ '/assets/images/eddy-current-braking/payload-distribution.png' | relative_url }}" alt="Assumed payload weight probability distribution"><figcaption>Assumed payload weight distribution centered at 1.5 lb (group report, p. 2).</figcaption></figure>
</section>
<section class="tr-section">
<h2>Physical System and Feedback Architecture</h2>
<p>A descending payload unwinds a spool connected to a conductive disk. An electromagnet induces eddy currents in the rotating disk, generating a braking torque that opposes its motion. An encoder measures angular velocity, and the controller adjusts electromagnet current to regulate descent speed. A current limiter is included in the proposed architecture to constrain aircraft power demand.</p>
<figure class="tr-figure"><img src="{{ '/assets/images/eddy-current-braking/physical-system.png' | relative_url }}" alt="Electromagnet, conductive disk, spool, encoder and suspended payload"><figcaption>Proposed actively controlled braking mechanism (group report, p. 3).</figcaption></figure>
<figure class="tr-figure"><img src="{{ '/assets/images/eddy-current-braking/block-diagram.jpeg' | relative_url }}" alt="PID feedback block diagram with current limiter and encoder"><figcaption>Closed-loop system architecture (group report, p. 3).</figcaption></figure>
</section>
<section class="tr-section">
<h2>System Dynamics and Linearization</h2>
<p>Taking downward payload motion as positive, the translational and rotational equations of motion are:</p>
<div class="ecb-equation">mg − T = mẍ<br>Tr − τ<sub>b</sub> = Jω̇<br>v = rω</div>
<p>Eliminating tension T gives the equivalent inertia J<sub>eq</sub> = J + mr². The electromagnetic braking model relates current and rotational speed to braking torque:</p>
<div class="ecb-equation">K<sub>b</sub> = k<sub>g</sub>σVR²(μ<sub>0</sub>N/l<sub>g</sub>)²<br>τ<sub>b</sub> = K<sub>b</sub>I²ω<br>J<sub>eq</sub>ω̇ + (b + K<sub>b</sub>I²)ω = mgr</div>
<p>Here r is the spool radius, J is hardware inertia, b is mechanical damping, and K<sub>b</sub> is the electromagnetic braking constant. Linearizing about the equilibrium current I<sub>0</sub> and speed ω<sub>0</sub> gives:</p>
<div class="ecb-equation">ω<sub>0</sub> = v<sub>ref</sub>/r<br>I<sub>0</sub> = √[(mgr/ω<sub>0</sub> − b)/K<sub>b</sub>]<br>A = b + K<sub>b</sub>I<sub>0</sub>²<br>C = 2K<sub>b</sub>I<sub>0</sub>ω<sub>0</sub><br>J<sub>eq</sub>δω̇ + Aδω = −CδI</div>
<p>The resulting plant transfer function is negative because increasing current reduces rotational speed.</p>
<div class="ecb-equation">G(s) = ΔΩ(s)/ΔI(s) = −C/(J<sub>eq</sub>s + A)</div>
</section>
<section class="tr-section">
<p class="tr-kicker">Individual Contribution</p>
<h2>PID Controller Design</h2>
<p>To account for the negative plant gain, we define the speed error as measured speed minus reference speed. The controller therefore increases braking current when the payload descends too quickly.</p>
<div class="ecb-equation">e(t) = ω(t) − ω<sub>ref</sub>(t)<br>D(s) = K<sub>p</sub> + K<sub>i</sub>/s + K<sub>d</sub>s</div>
<p>Combining the plant and controller yields the angular velocity closed-loop transfer function:</p>
<div class="ecb-equation">T(s) = C(K<sub>d</sub>s² + K<sub>p</sub>s + K<sub>i</sub>) / [(J<sub>eq</sub> + CK<sub>d</sub>)s² + (A + CK<sub>p</sub>)s + CK<sub>i</sub>]</div>
<p>Multiplying T(s) by the spool radius r gives the transfer function from reference angular velocity to payload translational velocity.</p>
<h3>Pole Placement</h3>
<p>I matched the characteristic polynomial to the standard second-order form s² + 2ζω<sub>n</sub>s + ω<sub>n</sub>². Because this provides two equations for three gains, I initially set K<sub>d</sub> = 0, resulting in a PI controller.</p>
<div class="ecb-equation">K<sub>p</sub> = (2ζω<sub>n</sub>J<sub>eq</sub> − A)/C<br>K<sub>i</sub> = ω<sub>n</sub>²J<sub>eq</sub>/C<br>ω<sub>n</sub> ≈ 4/(ζt<sub>s</sub>)</div>
<p>The design must settle before the payload reaches the ground. For the theoretical case, I selected ζ = 0.9 and a target settling time of 2 s. The nominal descent duration at 3 m/s from 45.72 m is 15.24 s; this is a constant-speed estimate rather than a simulated landing time.</p>
</section>
<section class="tr-section">
<h2>MATLAB Simulation</h2>
<table class="ecb-table"><thead><tr><th>Model parameter</th><th>Value</th></tr></thead><tbody>
<tr><td>Payload mass</td><td>1.361 kg</td></tr><tr><td>Spool radius</td><td>0.02 m</td></tr><tr><td>Hardware inertia</td><td>0.0002 kg·m²</td></tr><tr><td>Braking constant</td><td>0.005 N·m·s/A²</td></tr><tr><td>Mechanical damping</td><td>0</td></tr><tr><td>Reference descent speed</td><td>3 m/s</td></tr></tbody></table>
<p><a class="tr-code-link" href="{{ '/assets/code/eddy-current-controller.m' | relative_url }}" download>Download MATLAB Controller Code</a></p>
<h3>Controller Gains and Response</h3>
<div class="ecb-metrics"><div class="ecb-metric"><strong>0.001338</strong>Proportional gain</div><div class="ecb-metric"><strong>0.004107</strong>Integral gain</div><div class="ecb-metric"><strong>0</strong>Derivative gain</div></div>
<table class="ecb-table"><thead><tr><th>Response metric</th><th>Reported result</th></tr></thead><tbody><tr><td>Closed-loop poles</td><td>−2 ± 0.9686i</td></tr><tr><td>Closed-loop zero</td><td>−3.0700</td></tr><tr><td>Rise time</td><td>1.0090 s</td></tr><tr><td>Settling time</td><td>1.5655 s</td></tr><tr><td>Overshoot</td><td>0.3272%</td></tr><tr><td>DC gain</td><td>1</td></tr></tbody></table>
<p>The negative real parts of the poles indicate stability in the linearized model. The unit DC gain indicates zero steady-state error for a constant angular velocity reference in this model. The controller zero means the response differs from a standard second-order system with the same poles. These results describe a linearized step response, not a full nonlinear descent or hardware test.</p>
</section>
<section class="tr-section">
<h2>Comparison with Passive Braking</h2>
<p>Our group's passive braking analysis found that payloads at or below 1.58 lb met the landing speed criterion, while payloads at or above 0.9 lb met the target radius criterion. Only the range from 0.9 to 1.58 lb met both, corresponding to approximately 45% of the assumed weight distribution.</p>
<figure class="tr-figure"><img src="{{ '/assets/images/eddy-current-braking/passive-performance.png' | relative_url }}" alt="Passive braking landing speed, wind drift and successful payload weight range"><figcaption>Passive braking performance across payload weights (group report, p. 11).</figcaption></figure>
<p>Active feedback is intended to expand the feasible payload range; the report does not establish an active-system success percentage.</p>
</section>
<section class="tr-section">
<h2>Next Steps and Key Takeaways</h2>
<p>To assess robustness, the proposed next step is to hold nominal gains constant, simulate the nonlinear system across the payload mass range, record landing speed error, and tune the gains to minimize worst-case error while respecting current limits. The model must also be evaluated against wind drift and the actual landing-speed constraint before hardware feasibility can be established.</p>
<p>This project connected transfer functions, block diagrams, steady-state behavior, Bode plots, and feedback control laws to a real mechanical system with uncertain operating conditions.</p>
<h3>Group Contributions</h3>
<p>Andrea: passive and active controller comparison. Camille: feedback block diagram. Kate: transfer function derivation. Allison: controller gain derivation and simulation.</p>
<h3>References</h3>
<ol><li><a href="https://www.permag.com/understanding-eddy-currents-what-they-are-and-why-they-matter/">Permag — Understanding Eddy Currents</a></li><li><a href="https://acecoretechnologies.com/how-does-a-drone-payload-release-mechanism-work/">Acecore Technologies — How Does a Drone Payload Release Mechanism Work?</a></li></ol>
</section>
</div>
</div>
