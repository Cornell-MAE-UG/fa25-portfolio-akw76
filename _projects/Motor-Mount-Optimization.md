---
layout: project
title: UAV Motor Mount Optimization
description: 
technologies: 
image: "/assets/images/motor_mount_final_stress.png"
order: 2
---

<div class="project-wide">


<h2>UAV Motor Mount — Structural Optimization and Modal Analysis</h2>

<p><strong>Project:</strong> Cornell University | MAE 4700 – Finite Element Analysis for Mechanical and Aerospace Design</p>

<p><strong>Technical Skills:</strong> Finite Element Analysis (FEA), Mesh Convergence, Structural Optimization, Stress Analysis, Modal Analysis</p>

<p><strong>Tools:</strong> ANSYS Mechanical, DesignModeler, Workbench</p>

<p><strong>Key Result:</strong> 70.7% reduction in structural mass</p>

<hr>

<h2>Project Overview</h2>

<p>Working in a three-person engineering team, I analyzed and optimized a horizontal motor mount for Cornell Unmanned Air Systems (CUAir). The mount supports a brushless motor at the nose of the aircraft and transfers propeller thrust into the carbon fiber fuselage.</p>

<p>Our objective was to <strong>minimize structural mass while maintaining sufficient margins of safety</strong> under maximum motor thrust. We conducted finite element discretization studies, mesh convergence analysis, and iterative geometry optimization, followed by modal analysis of the final design.</p>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_baseline.png' | relative_url }}"
         alt="Baseline motor mount geometry"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Baseline geometry.</strong> Original rectangular plate
      with motor and fuselage mounting interfaces.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_final.png' | relative_url }}"
         alt="Final optimized motor mount"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Optimized geometry.</strong> Final design achieving
      a 70.7% reduction in structural mass.
    </p>
  </div>

</div>

<h2>Finite Element Model Setup</h2>

<p>The baseline geometry consisted of a 152.4 × 88.9 mm Aluminum 6061 plate with a thickness of 3.175 mm (1/8 inch). Aluminum 6061 was selected for its favorable strength-to-weight ratio and machinability. Using manufacturer data for the MAD X7215 brushless motor, we established a maximum thrust of 129.2 N and applied a load factor of 1.5, resulting in a <strong>design thrust load of 193.8 N</strong>.</p>

<p>Thrust was distributed across the four central motor mounting holes, while fixed boundary conditions were applied at the four fuselage mounting holes. Bracket contact regions and mounting interfaces were preserved throughout optimization. The static analysis considered thrust loading alone.</p>

<p>Given the plate's small thickness relative to its in-plane dimensions, we initially used shell elements to reduce computational expense during geometry iteration.</p>

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/motor_mount_boundary_conditions.png' | relative_url }}"
       alt="Static structural loads and boundary conditions"
       style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Static structural model.</strong> Distributed motor
    thrust and fixed fuselage mounting interfaces.
  </p>

</div>

<h2>Shell Discretization and Mesh Convergence</h2>

<p>Before optimizing the geometry, we conducted a discretization study comparing <strong>linear SHELL181 and quadratic SHELL281 elements</strong>, using both triangular and quadrilateral-dominant meshes.</p>

<p>Each configuration was evaluated at global element sizes of 5, 2, 1, and 0.5 mm, producing 16 simulations. We compared stress, displacement, degrees of freedom, mesh quality, and computational time.</p>

<p>Quadratic elements demonstrated substantially faster stress convergence due to their higher-order interpolation and improved representation of curved hole boundaries. Linear elements continued to underestimate peak stress even at finer mesh sizes.</p>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_coarse_mesh.png' | relative_url }}"
         alt="Coarse 5 mm shell mesh"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Coarse discretization (5 mm).</strong>
      Initial mesh used to evaluate sensitivity to element size.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_fine_mesh.png' | relative_url }}"
         alt="Refined 1 mm SHELL281 mesh"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Selected discretization (1 mm).</strong>
      Quadrilateral-dominant quadratic SHELL281 mesh selected
      based on stress convergence and computational efficiency.
    </p>
  </div>

</div>

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/motor_mount_shell_convergence.png' | relative_url }}"
       alt="Peak stress convergence versus degrees of freedom"
       style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Mesh convergence study.</strong> Quadratic elements
    approach the converged peak stress at substantially fewer
    degrees of freedom than linear elements.
  </p>

</div>

<p>Based on these results, we selected a <strong>quadrilateral-dominant SHELL281 mesh with a 1 mm global element size</strong> for subsequent design iterations.</p>

<h2>Iterative Structural Optimization</h2>

<p>We used von Mises stress and strain energy contours to identify regions contributing relatively little to structural load transfer. Material was progressively removed using ANSYS DesignModeler while preserving primary load paths and mounting interfaces.</p>

<p>Each geometry modification was followed by a static structural analysis to evaluate mass, stress distribution, and remaining structural margins. Fillets were introduced at highly stressed corners to reduce stress concentrations.</p>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_baseline_stress.png' | relative_url }}"
         alt="Baseline equivalent stress distribution"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Equivalent stress contours.</strong> Identification
      of structural load paths and low-stress regions.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_strain_energy.png' | relative_url }}"
         alt="Baseline strain energy distribution"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Strain energy contours.</strong> Identification
      of material removal opportunities while preserving stiffness.
    </p>
  </div>

</div>

<div style="display: flex; flex-wrap: wrap; gap: 20px; margin: 24px 0;">

  <div style="flex: 1; min-width: 200px;">
    <img src="{{ '/assets/images/motor_mount_early_iteration.png' | relative_url }}"
         alt="Early optimization iteration"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Early iteration.</strong> Initial material removal
      from low-stress regions.
    </p>
  </div>

  <div style="flex: 1; min-width: 200px;">
    <img src="{{ '/assets/images/motor_mount_intermediate_iteration.png' | relative_url }}"
         alt="Intermediate optimization iteration"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Intermediate iteration.</strong> Geometry refined
      around primary structural load paths.
    </p>
  </div>

  <div style="flex: 1; min-width: 200px;">
    <img src="{{ '/assets/images/motor_mount_iteration9.png' | relative_url }}"
         alt="Final optimization iteration"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Iteration 9.</strong> Final optimized geometry
      with preserved mounting interfaces.
    </p>
  </div>

</div>

<p>A 2 mm exclusion region around the motor mounting holes allowed us to separately evaluate localized stresses sensitive to load application and the stress distribution throughout the remainder of the plate.</p>

<p>After nine design iterations, the mass decreased from <strong>114.59 g to 33.564 g</strong>, achieving a 70.7% reduction.</p>

<h2>3D Solid Discretization and Structural Verification</h2>

<p>The optimized shell geometry was extruded to its full thickness and discretized using <strong>20-node quadratic hexahedral elements (SOLID186)</strong> with a swept mesh.</p>

<p>Maintaining a 1 mm global element size, we compared two, three, and four element divisions through the plate thickness to better resolve bending stresses. Increasing the through-thickness discretization produced higher stress estimates while increasing solution time by only approximately two seconds.</p>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_solid_mesh.png' | relative_url }}"
         alt="Swept SOLID186 hexahedral mesh"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>3D swept mesh.</strong> Quadratic solid elements
      discretized through the plate thickness.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_final_stress.png' | relative_url }}"
         alt="Final solid model equivalent stress distribution"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Final stress distribution.</strong> Maximum
      equivalent stress of 143.14 MPa, with 116.79 MPa
      outside the mounting-hole exclusion region.
    </p>
  </div>

</div>

<p>The solid model provided an additional numerical check of the optimized shell geometry and a more detailed representation of the through-thickness stress distribution.</p>

<h2>Modal Analysis and Resonance Assessment</h2>

<p>Following structural optimization, I independently conducted a <strong>modal analysis of the final 3D geometry</strong> to identify natural frequencies, structural mode shapes, and potential resonance conditions.</p>

<p>To represent the installed assembly, I applied fixed supports at the fuselage mounting holes and introduced a 0.593 kg remote mass at the motor's center of gravity. The remote mass included the motor's mass moments of inertia and was rigidly coupled to the four motor mounting holes, accounting for both translational and rotational inertia.</p>

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/motor_mount_modal_setup.png' | relative_url }}"
       alt="Modal analysis boundary conditions and remote motor mass"
       style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>Modal analysis setup.</strong> Fixed mounting
    interfaces and remote motor mass with rotational inertia.
  </p>

</div>

<p>I extracted the first ten natural frequencies and visualized their corresponding mode shapes. The first four modes are shown below.</p>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_mode1.png' | relative_url }}"
         alt="First mode shape at 87.84 Hz"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Mode 1 — 87.84 Hz.</strong>
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_mode2.png' | relative_url }}"
         alt="Second mode shape at 178.42 Hz"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Mode 2 — 178.42 Hz.</strong>
    </p>
  </div>

</div>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_mode3.png' | relative_url }}"
         alt="Third mode shape at 292.39 Hz"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Mode 3 — 292.39 Hz.</strong>
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/motor_mount_mode4.png' | relative_url }}"
         alt="Fourth mode shape at 1182.60 Hz"
         style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>Mode 4 — 1182.60 Hz.</strong>
    </p>
  </div>

</div>

<p>The motor's maximum rotational speed of 8,246 RPM corresponds to a fundamental excitation frequency of 137.43 Hz. The first predicted natural frequency of 87.84 Hz falls within this range, identifying a <strong>potential resonance condition at approximately 5,270 RPM</strong>.</p>

<p>Periodic excitation from motor imbalance or propeller loading could produce dynamic amplification near this frequency. Further harmonic response analysis would be necessary to quantify vibration amplitudes and dynamic stresses, accounting for excitation magnitude, modal participation, and structural damping.</p>

<h2>Final Results</h2>

<table style="width: 100%; border-collapse: collapse; margin: 20px 0;">
  <tbody>
    <tr>
      <td><strong>Baseline Mass</strong></td>
      <td>114.59 g</td>
    </tr>
    <tr>
      <td><strong>Optimized Mass</strong></td>
      <td>33.564 g</td>
    </tr>
    <tr>
      <td><strong>Mass Reduction</strong></td>
      <td><strong>70.7%</strong></td>
    </tr>
    <tr>
      <td><strong>Design Iterations</strong></td>
      <td>9</td>
    </tr>
    <tr>
      <td><strong>Applied Thrust Load</strong></td>
      <td>193.8 N</td>
    </tr>
    <tr>
      <td><strong>Maximum Equivalent Stress</strong></td>
      <td>143.14 MPa</td>
    </tr>
    <tr>
      <td><strong>Stress Outside Exclusion Region</strong></td>
      <td>116.79 MPa</td>
    </tr>
    <tr>
      <td><strong>First Natural Frequency</strong></td>
      <td>87.84 Hz</td>
    </tr>
  </tbody>
</table>

<p>This project demonstrated how finite element discretization, mesh convergence, and stress-driven geometry optimization can significantly reduce the mass of an aerospace structural component. The modal analysis also highlighted the importance of evaluating dynamic performance alongside static structural strength before flight qualification.</p>

<hr>

<p>
  <a href="{{ '/projects/' | relative_url }}">
    &larr; Back to Projects
  </a>
</p>
