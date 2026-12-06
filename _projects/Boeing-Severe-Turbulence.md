---
layout: project
title: Boeing 737 MAX — Dynamic Flight Loads and Aeroelastic Flutter
description: Developing CG acceleration thresholds for critical dynamic loads due to turbulence
technologies: 
image: "/assets/images/737-10.jpg"
order: 1
---

<div class="project-wide">


## Boeing 737 MAX — Dynamic Flight Loads and Aeroelastic Flutter

**Role:** Loads and Dynamics Engineering Intern

**Team:** Dynamic Flight Loads | Boeing Commercial Airplanes

**Technical Skills:** Dynamic Loads Analysis, Finite Element Analysis (FEA), Frequency-Domain Signal Processing, PSD Analysis, Modal Analysis, Aeroelastic Flutter, Scientific Programming

**Tools:** MATLAB, Easy5, Patran, Linux HPC

---

## Project Overview

During my internship with Boeing's Loads and Dynamics group, I worked with the Dynamic Flight Loads team to develop structural inspection criteria following pilot-reported severe turbulence encounters on the 737 MAX 7, 8, 9, and 10.

The objective was to establish **center-of-gravity (CG) acceleration thresholds** that could be used to assess the severity of aircraft loading during a turbulence encounter. If the measured acceleration remained below a conservative, model-derived threshold, the associated structural inspection could potentially be waived.

The project involved aircraft-level dynamic loads simulation, frequency-domain signal processing, modal analysis, and automated processing of large engineering datasets.

## Aircraft Dynamic Loads Modeling

I developed a representative set of flight conditions spanning the CG and gross-weight envelopes of each 737 MAX variant. After evaluating hundreds of fuel vectors, I selected approximately 8–12 representative payload configurations per aircraft model and varied altitude, gross weight, and airspeed across each configuration.

Using existing **737 MAX finite element models, Easy5, and Boeing's internal dynamic loads tools**, I simulated aircraft response to over 10,000 discrete gust and continuous turbulence conditions. Simulations were executed using Linux high-performance computing (HPC) resources.

I developed MATLAB scripts to automate simulation input generation, modify model input files, and process simulation outputs. Each flight condition contained more than **600 response parameters**, including aircraft responses across approximately 250 continuous turbulence frequencies and 16 discrete gust gradients.

## Frequency-Domain Signal Processing

A central challenge was determining the frequency range over which aircraft CG acceleration should be measured to characterize the severity of a turbulence encounter.

Using MATLAB and simulated aircraft response data, I generated **cumulative root-mean-square (CRMS) acceleration curves as a function of cutoff frequency** across a wide range of flight conditions. These curves allowed me to evaluate how much of the overall acceleration response was captured within different frequency ranges.

I investigated the aircraft's low-frequency modes to distinguish rigid-body motion from higher-frequency elastic structural vibration. The dominant rigid-body response was concentrated below **2 Hz**, while higher-frequency contributions increasingly reflected structural bending.

Based on these findings, I selected a 2 Hz cutoff to capture the dominant rigid-body response while accounting for the sampling limitations of onboard flight recorders.

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/max10-lateral-frequency.png' | relative_url }}"
         alt="MAX 10 lateral cumulative RMS acceleration versus cutoff frequency"
         style="width: 100%;">
    <p style="font-size: 0.9em;">
      <strong>MAX 10 lateral cumulative RMS acceleration.</strong>
      Each curve represents a different simulated flight condition.
      The vertical line marks the selected 2 Hz cutoff, capturing the
      dominant rigid-body response while limiting contributions from
      higher-frequency structural vibration.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/max9-lateral-frequency.png' | relative_url }}"
         alt="MAX 9 lateral cumulative RMS acceleration versus cutoff frequency"
         style="width: 100%;">
    <p style="font-size: 0.9em;">
      <strong>MAX 9 lateral cumulative RMS acceleration.</strong>
      The analysis was repeated across aircraft gross weights,
      Mach numbers, and flight conditions to evaluate the
      applicability of the selected cutoff throughout the
      operating envelope.
    </p>
  </div>

</div>

## MATLAB Data Processing and Analysis Automation

The large number of simulated flight conditions and response parameters required an automated approach to data processing and analysis.

I developed MATLAB tools to convert raw Easy5 simulation outputs into structured datasets, extract relevant dynamic response quantities, and evaluate trends across several flight parameters:

- Aircraft variant and payload configuration
- Gross weight and center-of-gravity location
- Mach number, altitude, and impact pressure
- Gust direction, frequency, and gradient

Through this analysis, I identified relationships between aircraft operating conditions and CG acceleration. Impact pressure and gross weight emerged as useful parameters for characterizing aircraft dynamic response across the operating envelope.

<div style="display: flex; flex-wrap: wrap; gap: 24px; margin: 24px 0;">

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/max10-deltanz-qc.png' | relative_url }}"
         alt="MAX 10 vertical CG acceleration versus impact pressure"
         style="width: 100%;">
    <p style="font-size: 0.9em;">
      <strong>MAX 10 vertical dynamic response.</strong>
      Change in vertical CG acceleration as a function of impact
      pressure across representative aircraft gross weights.
    </p>
  </div>

  <div style="flex: 1; min-width: 250px;">
    <img src="{{ '/assets/images/max9-deltanz-qc.png' | relative_url }}"
         alt="MAX 9 vertical CG acceleration versus impact pressure"
         style="width: 100%;">
    <p style="font-size: 0.9em;">
      <strong>MAX 9 vertical dynamic response.</strong>
      Acceleration response increases with impact pressure,
      with additional variation attributable to aircraft gross
      weight and flight conditions.
    </p>
  </div>

</div>

## Time-Domain and PSD Dynamic Loads Analysis

Aircraft response to atmospheric turbulence was evaluated using two complementary dynamic loading methods:

- **Time Domain Gust (TDG):** Transient aircraft response to a prescribed discrete gust with a defined gust gradient.
- **Power Spectral Density (PSD):** Frequency-domain analysis of aircraft response to stochastic continuous turbulence.

A key objective was to determine whether both loading methods could be represented by a single conservative acceleration-based inspection criterion.

Using MATLAB, I extracted and compared critical CG acceleration responses from discrete gust and continuous turbulence simulations across the aircraft operating envelope.

I evaluated the ratio between the critical TDG and PSD responses to determine whether a threshold derived from continuous turbulence analysis could also account for discrete gust loading.

The results supported the development of a **unified PSD-based inspection threshold**, eliminating the need for separate inspection criteria for the two gust types.

<div style="margin: 24px 0;">

  <img src="{{ '/assets/images/max7-deltanz-ratio.png' | relative_url }}"
       alt="MAX 7 discrete gust to continuous turbulence acceleration response ratio"
       style="width: 100%;">

  <p style="font-size: 0.9em;">
    <strong>TDG-to-PSD response comparison for the MAX 7.</strong>
    Each point represents the ratio between the critical discrete
    gust acceleration and the corresponding continuous turbulence
    response evaluated at a 2 Hz cutoff. The comparison was used
    to assess the feasibility of a unified inspection threshold
    across different gross weights and flight conditions.
  </p>

</div>

I subsequently applied **convex-hull analysis** to consolidate individual flight-condition results into conservative threshold lines at each gross weight. This reduced the simulation dataset into a set of inspection criteria suitable for interpolation across the aircraft operating envelope.

## Aeroelastic Flutter and Modal Analysis

Alongside my primary dynamic flight loads project, I investigated the aeroelastic behavior of Boeing 737 horizontal stabilizers.

I conducted **aeroelastic flutter sensitivity studies** through parameter variation, generating plots of modal growth rates to characterize changes in aeroelastic stability.

I also investigated differences in modal characteristics between the **737 Next Generation (NG) and MAX aircraft families**. Using existing NASTRAN finite element model results and Patran, I visualized structural mode shapes and compared corresponding natural frequencies to identify differences in the dynamic behavior of the two aircraft families.

These investigations provided additional experience in structural vibration, modal analysis, aeroelastic stability, and the interpretation of finite element model results.

## Results and Engineering Impact

The project produced candidate severe-turbulence inspection thresholds for four 737 MAX aircraft variants and an automated engineering analysis workflow encompassing:

- Aircraft flight-condition modeling
- Dynamic loads simulation using finite element aircraft models
- Frequency-domain signal processing and cumulative RMS analysis
- Time-domain and PSD-based turbulence response analysis
- MATLAB data processing and analysis automation
- Conservative structural inspection threshold development

I presented the methodology, supporting analyses, and resulting thresholds in a **Technical Design Review (TDR)** to Boeing engineering managers and subject-matter experts for technical review and potential implementation into aircraft software.

This experience allowed me to apply structural dynamics, computational modeling, and signal processing methods to a practical aircraft structural integrity problem.


