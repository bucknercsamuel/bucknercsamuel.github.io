---
layout: about
title: About
permalink: /
subtitle: Researcher & Engineer in Autonomous Systems

profile:
  align: right
  image: prof_pic.JPEG
  image_circular: true # crops the image to make it circular

news: false # includes a list of news items
selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

I am currently a GNC engineer working at [Starfish Space](https://www.starfishspace.com/) on guidance techniques for satellite rendezvous, docking and servicing, and am formerly a Ph.D. candidate (graduated) with the [Aeronautics & Astronautics Department at the University of Washington](https://www.aa.washington.edu/) [Autonomous Controls Laboratory](https://uwacl.com/) working under Dr. Behçet Açıkmeşe (now at UC Berkeley).

My doctoral research concerned developing real-time numerical algorithms and applying them to relevant problems in autonomous systems. Some of my core focus areas included:

* **Convex Optimization** *(Convex Approximation Methods, Sequential Convex Programming)*
* **Real-Time Trajectory Optimization** 
* **Interaction-Aware Planning** *(Contact-Rich, Perception-In-The-Loop)*
* **Application Domains:**
    * **Robotics:** Multibody Systems, Legged Locomotion
    * **Spaceflight:** Powered Descent Guidance, Relative Orbital Maneuvers
    * **Aeronautics:** Multirotors, eVTOLs

I also graduated *Summa Cum Laude* from the University of Florida with a B.S. in Aerospace Engineering (2020), and am the recipient of both the NSF GRFP and ARCS fellowships for graduate research. My internship experience is divided between [NASA](https://www.nasa.gov/) as a [Pathways Co-Op](https://www.nasa.gov/careers/pathways/) (6x), [Blue Origin](https://www.blueorigin.com/) (2x), and [Mitsubishi Electric Research Laboratories](https://www.merl.com/) (1x). Have a look through my website to learn more!
<br/><br/>

## Dissertation Slides
My Ph.D. dissertation is hosted on the UW digital library at [this link](https://digital.lib.washington.edu/researchworks/items/2177965d-22f5-4d20-b698-7f2aca4b72c4). Below are my defense slides.

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
  <iframe
    src="https://bucknercsamuel.github.io/DefenseSlides/?controls=true&amp;history=false"
    title="Samuel Buckner's Ph.D. defense slides"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 1px solid rgba(128, 128, 128, 0.4); border-radius: 6px;"
    loading="lazy"
    allow="autoplay; fullscreen"
    allowfullscreen
  ></iframe>
</div>
<p style="text-align: center; font-size: 80%; margin-top: 0.5rem;">
  Use the on-screen arrows, or click the slides and use your arrow keys (F for full screen). You can also <a href="https://bucknercsamuel.github.io/DefenseSlides/" target="_blank" rel="noopener">open them in a new tab</a>.
</p>


## Ph.D. Research Showcase

{% include research_card.liquid
    title="CI-SCvx: Contact-Implicit Successive Convexification"
    project_url="/projects/ciSCvx/"
    description="A new approach to contact-implicit trajectory optimization (CITO) using integrator states to exactly encode contact modalities on sparse optimization time grids, developed partially during my internship at MERL. This includes a general-purpose Python toolbox customized for CITO problems with GPU acceleration using the JAX library, and has been deployed on notable locomotion challenge problems in high-fidelity physics simulators."
    media_path="assets/media/projects/research/ciSCvx/demo.mp4"
    paper_url="https://arxiv.org/pdf/2604.09993"
    video_height="300"
%}

{% include research_card.liquid
    title="ACT-SLAM: Active Continuous-Time SLAM"
    project_url="/projects/actslam/"
    description="An extension on the well-known active SLAM problem to continuous-time optimal control using stochastic trajectory optimization modeling, with demonstrated reliability and improvements over benchmark methods on a lunar landing challenge problem. This work received Best Paper in the GNC Graduate Student Paper Competition at SciTech 2026—[read here](https://www.aa.washington.edu/news/article/2026-02-17/grad-student-samuel-buckner-wins-aiaa-gnc-best-paper-award) to learn more."
    media_path="assets/media/projects/research/ACTSLAM/demo.mp4"
    manuscript_path="assets/media/projects/research/ACTSLAM/manuscript.pdf"
    video_height="300"
%}

{% include research_card.liquid
    title="Graph-SCvx: Graph Successive Convexification"
    project_url="/projects/graphSCvx/"
    description="A general-purpose method for constructing graphs of trajectory optimization problems, leading to a tractable formulation for contingency planning under unknown multimodal uncertainty. The resulting technique demonstrates substantial solve-time improvements relative to its predecessor, along with improved success rates for quadrotor landing in hazardous terrain conditions and hardware experiments to further validate the approach (manuscript not yet approved for distribution)."
    media_path="assets/media/projects/research/GraphSCvx/flight_test_results.mp4"
    video_height="300"
%}

{% include research_card.liquid
    title="Perceptive Set Containment for Powered Descent Guidance"
    project_url="/projects/set_containment/"
    description="A novel approach to modeling terrain scanning constraints for powered landing maneuvers using a new theory of constrained conic intersections. The work spans both a high-fidelity 6-DoF formulation via sequential convex programming and a 3-DoF formulation via lossless convexification, developed in part during work rotations at NASA Johnson Space Center."
    media_path="assets/media/projects/research/set_containment/demo.mp4"
    manuscript_path="assets/media/projects/research/set_containment/manuscript.pdf"
%}

{% include research_card.liquid
    title="HALO: Hazard-Aware Landing Optimization"
    project_url="https://haynec.github.io/papers/halo/"
    description="A combined perception (HALSS) and trajectory planning (Adaptive-DDTO) solution for contingency planning in landing maneuvers with multiple candidate landing sites. This was an equal-contribution project with Chris Hayner, published and presented at ICRA 2023, where I led the development of the Adaptive-DDTO algorithm."
    media_path="assets/media/projects/research/HALO/demo.mp4"
    paper_url="https://arxiv.org/abs/2304.01583"
    video_height="300"
%}

<!-- {% include research_card.liquid
    title="Branch-SCvx: Branched Trajectory Optimization"
    project_url="/projects/BranchSCvx/"
    description="A general-purpose method for constructing graphs of trajectory optimization problems, leading to a tractable formulation for contingency planning under unknown multimodal uncertainty. Solved with continuous-time successive convexification (CT-SCvx) for continuous-time constraint satisfaction guarantees, and validated via hardware experiments on quadrotors in a netted cage. Pending submission to T-RO 2025."
    media_path="https://www.youtube.com/embed/Ak2Vc9rGHHw?&autoplay=1&mute=1&loop=1&playlist=Ak2Vc9rGHHw"
    video_height="300"
%} -->

{% include research_card.liquid
    title="ROS-Based Flight Software for the D3 CubeSat Mission"
    project_url="/projects/D3Sat/"
    description="The first flight-ready ROS (Robot Operating System) based flight software for a CubeSat, developed as the lead flight software engineer for the D3 (Drag De-orbit Device) mission. The software supports radio telemetry, GPS navigation, finite-state handling, command processing, onboard updates, and failsafe reboots; D3 was successfully launched in July 2022 and completed all mission requirements in April 2023."
    media_path="assets/media/projects/research/D3Sat/SmallSat_Poster.png"
    paper_url="https://digitalcommons.usu.edu/smallsat/2020/all2020/241/"
    image_max_height="300px"
%}

<br/>