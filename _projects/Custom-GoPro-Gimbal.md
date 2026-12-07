---
layout: project
title: Custom GoPro Gimbal for UAS
description: Advanced CAD Project
technologies: SolidWorks, 3D Printing and Prototyping
image: /assets/images/Gimbal Explode Iso With Background.PNG
order: 3
---

<div class="project-wide">


<h2>Custom Two-Axis GoPro Gimbal for UAS</h2>

<p><strong>Role:</strong> Structures &amp; Payloads Engineer</p>

<p><strong>Team:</strong> Cornell University Unmanned Air Systems (CUAir)</p>

<p><strong>Technical Skills:</strong> Mechanical Design, CAD Assembly Modeling, Rotational Dynamics, Actuator Sizing, Design for Additive Manufacturing, Mechanical Load Testing, Hardware Integration</p>

<p><strong>Tools:</strong> SolidWorks, 3D Printing</p>

<p><strong>Key Results:</strong> 72% mass reduction, 57% calculated torque reduction, successful competition flight</p>

<hr>

<h2>Project Overview</h2>

<p>As a member of CUAir's Structures and Payloads subteam, I designed, fabricated, and tested a two-axis GoPro gimbal for our autonomous VTOL aircraft. During competition, the aircraft uses the GoPro to image the ground and identify targets for a payload airdrop. The gimbal maintains the camera's downward-facing orientation as the aircraft rolls and pitches in flight.</p>

<p>The primary design objectives were to <strong>minimize structural mass and actuator torque requirements</strong> while providing ±50° of rotation about both axes, maintaining structural integrity, and improving camera accessibility.</p>

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/Gimbal Assembly Iso.PNG' | relative_url }}"
       alt="Final two-axis GoPro gimbal CAD assembly"
       style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Final gimbal CAD assembly.</strong> Compact nested
    roll and pitch mechanisms integrating the GoPro, IMU,
    two digital micro servos, bearings, and aircraft
    mounting brackets.
  </p>

</div>

<h2>Mechanical Design and Component Integration</h2>

<p>I developed a nested two-axis mechanism in SolidWorks with <strong>100° of total angular travel in both roll and pitch</strong>. The inner cage houses the GoPro and IMU and rotates about the roll axis, while the outer frame provides pitch rotation.</p>

<p>Each axis is driven by an HS-5070MH digital micro servo and supported by a bearing on the opposite side. This configuration supports the rotating assembly at both ends while allowing independent actuation of each axis.</p>

<p>I designed six custom ASA 3D-printed components and integrated off-the-shelf servos, bearings, and fastening hardware. The assembly was designed around aircraft packaging constraints, component clearances, manufacturability, and ease of assembly.</p>

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/Gimbal Explode Iso With Background.PNG' | relative_url }}"
       alt="Exploded CAD assembly of the two-axis GoPro gimbal"
       style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Exploded assembly.</strong> Custom camera retention
    components, pitch frame, bearings, servos, and mounting
    brackets. Exploded assembly lines illustrate the
    mechanical interfaces between components.
  </p>

</div>

<h2>Mass and Rotational Inertia Optimization</h2>

<p>A major design consideration was minimizing the moment of inertia about each rotation axis. By reducing rotating mass and concentrating components near their respective axes, I reduced the torque required to accelerate the gimbal during aircraft attitude changes.</p>

<p>I positioned the center of mass of each rotating assembly as close to its rotation axis as possible, reducing gravitational torque and actuator demand. Unnecessary material was removed through reduced wall thicknesses and strategic cutouts.</p>

<p>Replacing the previous aluminum cage and gimbal arms with lightweight ASA components reduced the assembly mass from approximately <strong>750 g to 210 g</strong>, a 72% reduction.</p>

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/GoPro Cage Iso.PNG' | relative_url }}"
       alt="Lightweight ASA GoPro retention cage"
       style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Lightweight camera retention cage.</strong>
    Material-removal features reduce rotating mass while
    preserving the camera retention geometry and mechanical
    interfaces.
  </p>

</div>

<h2>Actuator Sizing and Mechanical Load Testing</h2>

<p>I calculated actuator torque requirements based on the rotational inertia of the moving assemblies and the required angular acceleration. The redesigned mechanism reduced the calculated torque requirement from <strong>0.0025 N·m to 0.00107 N·m</strong>.</p>

<p>I selected HS-5070MH digital micro servos with approximately 3–4 times the calculated torque requirement, providing operating margin for actuator performance degradation and additional loading.</p>

<p>To experimentally assess the printed structure and actuator performance, I fabricated a custom test stand and used a force probe to apply hand-calculated loads while operating the servos. This verified that the mechanism could operate under the expected mechanical loading.</p>

<h2>Iterative Prototyping and Controls Integration</h2>

<p>I manufactured and tested multiple prototypes, refining the geometry to improve bearing fits, fastener interfaces, rotational clearances, and camera retention. Iterative prototyping allowed me to resolve manufacturing tolerances and mechanical interference before aircraft integration.</p>

<p>I collaborated with the electrical subteam to integrate the mechanical assembly with an IMU and custom PCB. The attitude-sensing system detects changes in orientation and commands the servos to compensate for aircraft roll and pitch.</p>

<div style="margin: 24px 0;">

  <video
    controls
    playsinline
    preload="metadata"
    style="width: 100%; height: auto; display: block;">
    <source
      src="{{ '/assets/GimbalTesting.mp4' | relative_url }}"
      type="video/mp4">
    Your browser does not support the video tag.
  </video>

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Prototype controls-integration test.</strong>
    An early prototype mounted on the custom test stand.
    The IMU detects changes in orientation, and the servos
    compensate independently in roll and pitch.
  </p>

</div>

<p>The final camera retention mechanism also allows the GoPro to be removed and reinstalled in under 30 seconds, simplifying charging, data retrieval, and maintenance between flights.</p>

<h2>Aircraft Integration and Flight Validation</h2>

<p>The completed gimbal was integrated beneath the aircraft fuselage and flew successfully during competition in September 2026.</p>

<p>During flight, the gimbal actively compensated for aircraft attitude changes, maintaining the camera's downward-facing orientation. The assembly remained functional through banking maneuvers of up to <strong>3 g and airspeeds up to 100 mph</strong>.</p>

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/gimbal-installed.png' | relative_url }}"
       alt="Completed GoPro gimbal installed beneath the aircraft"
       style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Early iteration installation.</strong>
    This early prototype of the gimbal assembly integrates the camera,
    actuators, attitude-sensing electronics, and supporting
    structure beneath the carbon fiber fuselage.
  </p>

</div>

<div style="margin: 24px 0;">

  <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">

    <iframe
      src="https://www.youtube.com/embed/Ya-VY9S9qcU"
      title="CUAir GoPro gimbal flight test"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen
      style="
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
      ">
    </iframe> 

  </div>

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Gimbal flight testing.</strong>
    The completed two-axis mechanism actively compensates
    for aircraft attitude changes during flight.
  </p>

</div>

<h2>Final Results</h2>

<table style="width: 100%; border-collapse: collapse; margin: 20px 0;">
  <tbody>
    <tr>
      <td><strong>Previous Design Mass</strong></td>
      <td>750 g</td>
    </tr>
    <tr>
      <td><strong>Final Design Mass</strong></td>
      <td>210 g</td>
    </tr>
    <tr>
      <td><strong>Mass Reduction</strong></td>
      <td><strong>72%</strong></td>
    </tr>
    <tr>
      <td><strong>Calculated Torque Reduction</strong></td>
      <td><strong>57%</strong></td>
    </tr>
    <tr>
      <td><strong>Roll and Pitch Travel</strong></td>
      <td>±50° per axis</td>
    </tr>
    <tr>
      <td><strong>Camera Removal and Reinstallation</strong></td>
      <td>Under 30 seconds</td>
    </tr>
    <tr>
      <td><strong>Flight Maneuver Loading</strong></td>
      <td>Up to 3 g</td>
    </tr>
    <tr>
      <td><strong>Maximum Flight Speed</strong></td>
      <td>100 mph</td>
    </tr>
    <tr>
      <td><strong>Competition Flight</strong></td>
      <td>September 2026 — Successful</td>
    </tr>
  </tbody>
</table>

<p>This project took the gimbal from initial concept through mechanical design, actuator sizing, additive manufacturing, iterative prototyping, experimental load testing, and competition flight. The final design substantially reduced mass and actuator demand while improving camera serviceability and maintaining the required range of motion.</p>

<hr>

<p>
  <a href="{{ '/projects/' | relative_url }}">
    &larr; Back to Projects
  </a>
</p>

