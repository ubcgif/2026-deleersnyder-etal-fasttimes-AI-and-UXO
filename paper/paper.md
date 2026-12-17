---
title: When can AI decide what to dig? Toward acceptance criteria for machine learning in UXO classification
short_title: When can AI decide what to dig?
abstract: |
  Machine learning can detect and classify unexploded ordnance (UXO) in electromagnetic data, but under what conditions can we trust it? We argue that AI must meet the same remediation objectives as physics-based classification. Because its failures are less transparent, it must also demonstrate this through workflow-level testing before field use. Drawing on a neural network applied to marine data, we outline a digital testing framework and invite the community to provide extra stress tests.
---

## Introduction

Advanced geophysical classification (AGC) lets practitioners use multicomponent electromagnetic induction (EMI) data to separate targets of interest (TOI) from clutter. It suits machine learning well: datasets are large, munition signatures are physically understood [@pasion2001], and labeled training data can be simulated [@heagy2020].

Yet, in general, the best-performing ML models are often the least transparent. The question is thus not whether AI can classify UXO, but when does it perform well enough to inform dig decisions, and how we would know. Our position is this: We should accept AI for UXO classification when it can demonstrate that it meets the same standards as physics-based classification. Because its failure modes are less transparent, that demonstration requires a dedicated workflow-level testing before field use.

In U.S. munitions-response practice, AGC projects manage uncertainty through a set of safeguards. For example, an instrument verification strip (IVS) checks the sensor at the start and end of each day. Blind seeds are used to test the entire process; a missed seed triggers root-cause analysis, including auditing the data processing and analysis. The analyst’s stop-dig threshold is checked with verification and validation digs beyond the last TOI, and items that cannot be classified confidently are dug [@itrc2015].

For each anomaly selected for classification, the analyst estimates the object’s polarizabilities by inversion and compares them with a library of known munitions. The library match and data misfit do not guarantee a correct answer, but they provide evidence the analyst can examine and document. When an item is left in the ground, a qualified person must be able to explain why. An AI classification can weaken that chain if the result depends on training data, processing choices, and thresholds that the person signing off cannot inspect or defend. Responsibility may then blur among the AI model developer, contractor, or geophysicist. If AI informs a decision to leave a hazardous item in the ground, who is accountable?

## What Changes with AI

The objective stays the same: no TOI left behind and a defensible false-positive rate. What changes is the evidence needed, because AI is less transparent in two ways. First, its failures must be discovered rather than predicted. Physics tells us where inversion will struggle, for instance with overlapping objects; a neural network offers no such map, so its weak spots must be found by probing. Second, its reliability is bounded by its training data, so the most informative failure tests lie outside that range.

Two questions determine how much scrutiny a use of AI needs ([](#fig-roles)): can it result in an object being left off the dig list, and would an independent check pick up that error? Using AI as an add-only second opinion carries little risk: an AI classifier can run alongside inversion, or an AI detector can add candidates to conventional anomaly picks. More ambitious uses are attractive. AI may appear more objective than human decisions, though its training data and thresholds also embody human choices. Once trained, it can classify quickly enough to offer near-real-time feedback and may reduce analysis or field costs. These potential benefits make AI replacement for inversion worth investigating. They also demand stricter testing, because it could “independently” exclude an object from excavation. Validation digs could sample performance, but what if the anomaly detection failed? Blind seeds may become more important to probe missed detections.

:::{figure} FastTimes-Fig1.png
:label: fig-roles
:alt: Workflow diagram of the AGC steps (survey, preprocessing, anomaly selection, inversion and library match, ranked dig list, dig and QC) with possible AI roles A to H below them, colored green, orange or red by the testing they need.

Possible roles for AI in the AGC workflow, colored by the testing they would need. Gray boxes show the conventional workflow.
:::

## An Example from Sequim Bay

Here, we demonstrate a convolutional neural network (CNN) workflow that classifies UXO directly from marine EMI data collected with the UltraTEMA-4 system at the Sequim Bay test site [@billings2024; @lopezalvis2026]. The network was trained on simulated responses from targets from the known polarizability library.

All UXO were detected on the 2022 calibration grid ([](#fig-sequim)) and the 2021 blind grid. On the 2021 blind grid (18 UXO, 17 clutter items), the workflow reached five false positives at full UXO recovery, matching physics-based inversion. Where two objects fell within one processing window, on the 2022 blind grid, accuracy was lower than with inversion; the network had never seen such scenes. Although the results are very promising, what about confidence? Our experience with the field data informed the CNN’s training and design, as is common in research. Building on these results, the next step toward wider use and acceptance is independent evaluation through a structured testing framework.

:::{figure} FastTimes-Fig2.png
:label: fig-sequim
:alt: Sequim Bay calibration grid. Top panel shows measured EMI data with true object types; bottom panel shows the object types assigned by the CNN.

Sequim Bay calibration grid, 2022. Top: measured EMI data with true object types. Bottom: types assigned by the CNN; two anchors are labeled as munitions. Modified from @billings2024.
:::

## A Digital Testing Framework

Research results like these show what a model can do; acceptance requires showing where it holds up, using tests kept separate from development. Because field data with known truth are scarce, we propose a structured testing framework built on synthetic data, which can provide thousands of independent test windows with known truth. Each test varies one condition (noise level, soil response, positioning, instrument calibration) and records performance as that condition is pushed beyond anything in the training data. The resulting degradation curves outline the model’s operating envelope: the range of conditions in which it performs acceptably. Tests fall into four groups ([](#tbl-stress)): diagnostics on data like the training set; shifts in noise; geological conditions; and instrument and acquisition artifacts. The first two test internal validity: does the model do what it was trained to do? The last two test external validity: does that performance hold under real-site conditions?

An initial round of synthetic tests on the CNN design on terrestrial data was already informative. The network tolerated far more random noise than it was trained on, and gain errors of up to about 20%. However, an offset calibration error collapsed performance, and magnetically viscous soil, which never appeared in the training data, triggered false alarms in more than 50% of cases. Each weakness found feeds back into the design of the training data, after which the full suite is rerun; the operating envelope should grow without the model being trained to the test.

:::{table} Stress scenarios for a digital testing framework.
:label: tbl-stress

| Test group                 | Stress scenario                                          | Purpose of the test                            |
|----------------------------|----------------------------------------------------------|------------------------------------------------|
| Diagnostic training checks | Retraining with another random seed                      | Assess stability across retraining             |
|                            | Confidence calibration                                   | Do scores match observed frequencies?          |
| Noise                      | Noise unlike the training data                           | Scope statement; site validation               |
| Geology and targets        | Varying seawater, sediment, or soil, e.g., magnetic soil | Performance across different backgrounds       |
|                            | Small, deep, or dipping objects                          | Detection rate vs. size, depth, and tilt       |
|                            | Two objects in one processing window                     | Detection rate in dense areas                  |
|                            | Objects just outside the footprint                       | False positives near objects                   |
|                            | Unseen clutter types                                     | Discrimination of unseen clutter               |
| Instrument                 | Positioning error or survey speed variation              | Robustness to survey variability               |
|                            | Calibration drift or sensor saturation                   | Breakdown threshold per error type             |
|                            | Dead receiver channel                                    | Faults flagged instead of detecting “nothing”. |
:::

## Outlook and Invitation

AI could play a meaningful role at many stages in AGC, but roles that can exclude an item from the dig list require extra care. We propose a dedicated testing framework that visualizes what a model knows and what it does not, and helps decide when a model is ready for AGC. We do not claim our framework is complete; we believe the community should set it, and we invite you to send us scenarios that worry you so they can become part of [](#tbl-stress) and join us in working through them at SAGEEP.

+++ {"part": "acknowledgments"}

This work was funded by ESTCP project MR25-8796: “Demonstration of Physics-based and Machine Learning Tools for Delineation of Saturated Response Areas”

+++

## Author Bios

**Wouter Deleersnyder** is a postdoctoral researcher at the University of British Columbia, Department of Earth, Ocean and Atmospheric Sciences. He completed his PhD in physics and geology at KU Leuven and Ghent University, working on electromagnetic data inversion for hydrogeophysical applications and airborne EM. He now applies machine learning to UXO classification from electromagnetic data. Email: <wdls@eoas.ubc.ca>. Profile: <https://www.linkedin.com/in/wouter-deleersnyder/>. ORCID: <https://orcid.org/0000-0003-4481-1801>

**Lindsey J. Heagy** is an Assistant Professor in the Department of Earth, Ocean and Atmospheric Sciences and Director of the Geophysical Inversion Facility at UBC. Her research combines computational methods in numerical simulations, inversions, and machine learning for using geophysical data to characterize the subsurface. Primary applications of interest include mineral exploration, carbon sequestration, groundwater, and UXO. Email: <lheagy@eoas.ubc.ca>. Profile: <https://www.eoas.ubc.ca/people/lindseyheagy>. ORCID: <https://orcid.org/0000-0002-1551-5926>

**Jorge Lopez-Alvis** is an Assistant Professor in the Institute for Geosciences at Universidad Nacional Autónoma de México (UNAM). His research focuses on inversion and machine learning for geophysical and hydrogeological problems. Email: <lopez.alvis@geociencias.unam.mx>. ORCID: <https://orcid.org/0000-0001-8626-117X>

**Laurens Beran** is a Senior Geophysicist at Black Tusk Geophysics. His current work focuses on identification of saturated areas and processing of borehole data for identification of deeply buried unexploded ordnance. Email: <laurens.beran@btgeophysics.com>
