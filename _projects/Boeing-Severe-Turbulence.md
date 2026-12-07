---
layout: project
title: Boeing Loads & Dynamics Project
description: Developing CG acceleration thresholds for critical dynamic loads due to turbulence
technologies: 
image: "/assets/images/737-10.jpg"
order: 1
---

<div class="project-wide">


<h2>Boeing 737 MAX — Dynamic Flight Loads and Aeroelastic Flutter</h2>

<p><strong>Role:</strong> Loads and Dynamics Engineering Intern</p>

<p><strong>Team:</strong> Dynamic Flight Loads | Boeing Commercial Airplanes</p>

<p><strong>Technical Skills:</strong> Dynamic Loads Analysis, Finite Element Analysis (FEA), Frequency-Domain Signal Processing, PSD Analysis, Modal Analysis, Aeroelastic Flutter, Scientific Programming</p>

<p><strong>Tools:</strong> MATLAB, Easy5, Patran, Linux HPC</p>

<hr>

<h2>Project Overview</h2>

<p>During my internship with Boeing's Loads and Dynamics group, I worked with the Dynamic Flight Loads team to develop structural inspection criteria following pilot-reported severe turbulence encounters on the 737 MAX 7, 8, 9, and 10.</p>

<p>The objective was to establish <strong>center-of-gravity (CG) acceleration thresholds</strong> that could be used to assess the severity of aircraft loading during a turbulence encounter. If the measured acceleration remained below a conservative, model-derived threshold, the associated structural inspection could potentially be waived.</p>

<p>The project involved aircraft-level dynamic loads simulation, frequency-domain signal processing, modal analysis, and automated processing of large engineering datasets.</p>


<h2>Aircraft Dynamic Loads Modeling</h2>

<p>I developed a representative set of flight conditions spanning the CG and gross-weight envelopes of each 737 MAX variant. After evaluating hundreds of fuel vectors, I selected approximately 8–12 representative payload configurations per aircraft model and varied altitude, gross weight, and airspeed across each configuration.</p>

<p>Using existing <strong>737 MAX finite element models, Easy5, and Boeing's internal dynamic loads tools</strong>, I simulated aircraft response to over 10,000 discrete gust and continuous turbulence conditions. Simulations were executed using Linux high-performance computing (HPC) resources.</p>

<p>I developed MATLAB scripts to automate simulation input generation, modify model input files, and process simulation outputs. Each flight condition contained more than <strong>600 response parameters</strong>, including aircraft responses across approximately 250 continuous turbulence frequencies and 16 discrete gust gradients.</p>


<h2>Frequency-Domain Signal Processing</h2>

<p>A central challenge was determining the frequency range over which aircraft CG acceleration should be measured to characterize the severity of a turbulence encounter.</p>

<p>Using MATLAB and simulated aircraft response data, I generated <strong>cumulative root-mean-square (CRMS) acceleration curves as a function of cutoff frequency</strong> across a wide range of flight conditions. These curves allowed me to evaluate how much of the overall acceleration response was captured within different frequency ranges.</p>

<p>I investigated the aircraft's low-frequency modes to distinguish rigid-body motion from higher-frequency elastic structural vibration. The dominant rigid-body response was concentrated below <strong>2 Hz</strong>, while higher-frequency contributions increasingly reflected structural bending.</p>

<p>Based on these findings, I selected a 2 Hz cutoff to capture the dominant rigid-body response while accounting for the sampling limitations of onboard flight recorders.</p>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img
      src="{{ '/assets/images/max10-lateral-frequency.png' | relative_url }}"
      alt="MAX 10 lateral cumulative RMS acceleration versus cutoff frequency"
      style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>MAX 10 lateral cumulative RMS acceleration.</strong>
      Each curve represents a different simulated flight condition.
      The vertical line marks the selected 2 Hz cutoff, capturing
      the dominant rigid-body response while limiting contributions
      from higher-frequency structural vibration.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img
      src="{{ '/assets/images/max9-lateral-frequency.png' | relative_url }}"
      alt="MAX 9 lateral cumulative RMS acceleration versus cutoff frequency"
      style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>MAX 9 lateral cumulative RMS acceleration.</strong>
      The analysis was repeated across aircraft gross weights,
      Mach numbers, and flight conditions to evaluate the
      applicability of the selected cutoff throughout the
      operating envelope.
    </p>
  </div>

</div>


<h2>MATLAB Data Processing and Analysis Automation</h2>

<p>The large number of simulated flight conditions and response parameters required an automated approach to data processing and analysis.</p>

<p>I developed MATLAB tools to convert raw Easy5 simulation outputs into structured datasets, extract relevant dynamic response quantities, and evaluate trends across several flight parameters:</p>

<ul>
  <li>Aircraft variant and payload configuration</li>
  <li>Gross weight and center-of-gravity location</li>
  <li>Mach number, altitude, and impact pressure</li>
  <li>Gust direction, frequency, and gradient</li>
</ul>

<p>Through this analysis, I identified relationships between aircraft operating conditions and CG acceleration. <strong>Impact pressure and gross weight</strong> emerged as useful parameters for characterizing aircraft dynamic response across the operating envelope.</p>

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img
      src="{{ '/assets/images/max10-deltanz-qc.png' | relative_url }}"
      alt="MAX 10 vertical CG acceleration versus impact pressure"
      style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>MAX 10 vertical dynamic response.</strong>
      Change in vertical CG acceleration as a function of
      impact pressure across representative aircraft gross
      weights.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img
      src="{{ '/assets/images/max9-deltanz-qc.png' | relative_url }}"
      alt="MAX 9 vertical CG acceleration versus impact pressure"
      style="width: 100%; height: auto;">
    <p style="font-size: 0.9em; margin-top: 8px;">
      <strong>MAX 9 vertical dynamic response.</strong>
      Acceleration response increases with impact pressure,
      with additional variation attributable to aircraft
      gross weight and flight conditions.
    </p>
  </div>

</div>


<h2>Time-Domain and PSD Dynamic Loads Analysis</h2>

<p>Aircraft response to atmospheric turbulence was evaluated using two complementary dynamic loading methods:</p>

<ul>
  <li>
    <strong>Time Domain Gust (TDG):</strong>
    Transient aircraft response to a prescribed discrete gust
    with a defined gust gradient.
  </li>
  <li>
    <strong>Power Spectral Density (PSD):</strong>
    Frequency-domain analysis of aircraft response to
    stochastic continuous turbulence.
  </li>
</ul>

<p>A key objective was to determine whether both loading methods could be represented by a single conservative acceleration-based inspection criterion.</p>

<p>Using MATLAB, I extracted and compared critical CG acceleration responses from discrete gust and continuous turbulence simulations across the aircraft operating envelope.</p>

<p>I evaluated the ratio between the critical TDG and PSD responses to determine whether a threshold derived from continuous turbulence analysis could also account for discrete gust loading.</p>

<p>The results supported the development of a <strong>unified PSD-based inspection threshold</strong> rather than maintaining separate inspection criteria for the two gust types.</p>

<div style="margin: 24px 0;">

  <img
    src="{{ '/assets/images/max7-deltanz-ratio.png' | relative_url }}"
    alt="MAX 7 discrete gust to continuous turbulence acceleration response ratio"
    style="width: 100%; height: auto;">

  <p style="font-size: 0.9em; margin-top: 8px;">
    <strong>TDG-to-PSD response comparison for the MAX 7.</strong>
    Each point represents the ratio between the critical discrete
    gust acceleration and the corresponding continuous turbulence
    response evaluated at a 2 Hz cutoff. The comparison was used
    to assess the feasibility of a unified inspection threshold
    across different gross weights and flight conditions.
  </p>

</div>

<p>I subsequently applied <strong>convex-hull analysis</strong> to consolidate individual flight-condition results into conservative threshold lines at each gross weight. This reduced the simulation dataset into a set of inspection criteria suitable for interpolation across the aircraft operating envelope.</p>


<h2>Aeroelastic Flutter and Modal Analysis</h2>

<p>Alongside my primary dynamic flight loads project, I investigated the aeroelastic behavior of Boeing 737 horizontal stabilizers.</p>

<p>I conducted <strong>aeroelastic flutter sensitivity studies</strong> through parameter variation, generating plots of modal growth rates to characterize changes in aeroelastic stability.</p>

<p>I also investigated differences in modal characteristics between the <strong>737 Next Generation (NG) and MAX aircraft families</strong>. Using existing NASTRAN finite element model results and Patran, I visualized structural mode shapes and compared corresponding natural frequencies to identify differences in the dynamic behavior of the two aircraft families.</p>

<p>These investigations provided additional experience in structural vibration, modal analysis, aeroelastic stability, and the interpretation of finite element model results.</p>


<h2>Results and Engineering Impact</h2>

<p>The project produced candidate severe-turbulence inspection thresholds for four 737 MAX aircraft variants and an automated engineering analysis workflow encompassing:</p>

<ul>
  <li>Aircraft flight-condition modeling</li>
  <li>Dynamic loads simulation using existing finite element aircraft models</li>
  <li>Frequency-domain signal processing and cumulative RMS analysis</li>
  <li>Time-domain and PSD-based turbulence response analysis</li>
  <li>MATLAB data processing and analysis automation</li>
  <li>Conservative structural inspection threshold development</li>
</ul>

<p>I presented the methodology, supporting analyses, and resulting thresholds in a <strong>Technical Design Review (TDR)</strong> to Boeing engineering managers and subject-matter experts for technical review and potential implementation into aircraft software.</p>

<p>This experience allowed me to apply structural dynamics, computational modeling, and signal processing methods to a practical aircraft structural integrity problem.</p>

<hr>

<p>
  <a href="{{ '/projects/' | relative_url }}">
    &larr; Back to Projects
  </a>
</p>
