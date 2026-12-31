---
title: 'Self-Guided Lectures for Introductory Materials Science: Stepped Worked Problems with Immediate Feedback'
tags:
  - materials science
  - engineering education
  - worked examples
  - immediate feedback
  - interactive HTML
authors:
  - name: Deborah Glosser
    orcid: 0000-0001-8085-5129
    affiliation: 1
affiliations:
  - name: Western Washington University, Bellingham, WA, USA
    index: 1
date: 31 December 2026
bibliography: paper.bib
---

# Summary

This repository provides ten interactive, self-guided lectures for an introductory course in materials science and engineering. The topics are bond energy, theoretical density, Miller indices, polymer molecular weight, vacancy concentration, carburizing, stress–strain behavior, Hall–Petch strengthening, fracture toughness and the lever rule. The lectures were developed for ENGR 170 at Western Washington University, where students use them as a supplement between class meetings and problem sets. Each lecture is a single standalone HTML file that runs in any current browser with no installation, account or server. The collection is published through GitHub Pages, an index page rebuilds automatically when a lecture is added, and a template is included for instructors who want to write their own. The topics, sequence and notation largely follow a standard introductory text [@callister], with notation changed in a few places for clarity, so the lectures can be used alongside courses built on that book. The problems themselves are original.

# Statement of need

Students often believe they understand a concept because they can follow an example solved in class. When they face a problem set or an exam, many find they cannot set the problem up on their own, and once it is set up they struggle to march through the steps of the solution. These lectures are an intermediary between fully solved examples and fully independent work. They teach the science and engineering concepts, and they also teach students how to organize their work and how to figure out the mechanics of setting up a solution. This follows the research on fading worked examples, in which support is withdrawn step by step as a learner moves from studying a solution to producing one [@renkl2002]. Related work found that this transition is strengthened further when students are prompted to explain their reasoning [@atkinson2003]. The response checkpoints in these lectures share the goal of keeping the student actively engaged at each stage of the solution, although they ask for a value rather than a written explanation.

# Learning objectives

Each lecture opens with two to four explicit objectives, and across the series they follow a consistent progression. Students first identify the relevant quantity or feature, then calculate it, then explain or predict how it changes when a condition is varied. This progression serves the organizing framework of materials science, the tetrahedron linking structure, processing, properties and performance [@callister]. The early lectures build the structural vocabulary at increasing length scales, from the bond-energy curve between two atoms, to atomic packing and theoretical density in a unit cell, to crystallographic planes, to the distribution of chain lengths in a polymer and the equilibrium population of vacancies in a crystal. Two lectures address processing directly: diffusion during carburizing shows how a heat treatment changes composition below a steel's surface over time, and the lever rule shows how the phases present in an alloy evolve as it cools. The remaining lectures connect structure to properties and performance. The depth and curvature of the bond-energy well predict melting temperature and stiffness. Grain size, itself a product of processing, sets yield strength through the Hall–Petch relationship. The stress–strain curve condenses a metal's response to load into four engineering numbers. Fracture toughness and flaw size together decide whether a part is safe at a given stress. The "explain" and "predict" objectives are where the edges of the tetrahedron are made explicit: a lecture does not stop at a computed number, but closes by discussing what that number means for how a material is made or how it will behave.

# Content

The ten lectures follow the order of a first course in materials science. Each one works a single problem from start to finish.

| Lecture | Topic | Central relationship |
|---|---|---|
| Bond energy | Interatomic forces and the bond-energy curve | $E_N = -A/r + B/r^n$ |
| 3s | Theoretical density of an FCC metal | $\rho = nA/(V_C N_A)$, with $a = 2R\sqrt{2}$ |
| 3bs | Miller indices and interplanar spacing | $d_{hkl} = a/\sqrt{h^2+k^2+l^2}$ |
| 4s | Polymer molecular weight | $\bar{M}_n = \sum x_i M_i$, $\bar{M}_w = \sum w_i M_i$, $DP = \bar{M}_n/m$ |
| 5s | Equilibrium vacancy concentration | $N_v = N\exp(-Q_v/kT)$, with $N = \rho N_A/A$ |
| 6s | Carburizing (non-steady-state diffusion) | $(C_x - C_0)/(C_s - C_0) = 1 - \mathrm{erf}\left(x/(2\sqrt{Dt})\right)$ |
| 7s | Tensile properties from a stress–strain curve | $E = \Delta\sigma/\Delta\varepsilon$; 0.2% offset yield; %EL |
| 8s | Grain-size strengthening | $\sigma_y = \sigma_0 + k_y d^{-1/2}$ |
| 9s | Fracture toughness and critical flaw size | $K_{IC} = Y\sigma\sqrt{\pi a_c}$ |
| 10s | Lever rule on the Cu–Ni phase diagram | $W_L = (C_\alpha - C_0)/(C_\alpha - C_L)$ |

Notation largely follows @callister, and each lecture defines its symbols at every use, so a student who opens a lecture partway through is never left with an undefined quantity. A blank template in the repository lets instructors add lectures, and the index page rebuilds automatically when a new file is added.

# Instructional design

Each lecture breaks one problem into a sequence of steps, some of which explain an idea or show how to set up a calculation. When a step asks for an answer, the student must enter one before moving on. The check is immediate. This serves two purposes: the student learns at once whether a step is right, and an incorrect value cannot propagate into the steps that depend on it. Checking each step, rather than only the final answer, follows evidence that feedback granularity matters: in a review of tutoring studies, systems giving step-level feedback produced learning gains ($d \approx 0.76$) close to those of human tutoring ($d \approx 0.79$), compared with $d \approx 0.31$ for systems that checked only final answers [@vanlehn2011].

Feedback on a wrong answer is graded. If the answer matches a common mistake, the feedback names that mistake. Any other wrong answer receives "Not quite" together with the relevant formula, setup or next move, but not the answer itself. After two incorrect attempts, a button appears that reveals the full solution for that step and lets the student move on. Feedback is therefore elaborated rather than a bare correct or incorrect signal, since explanatory feedback in computer-based environments has shown substantially larger effects than correctness-only feedback (0.49 vs 0.05) [@vanderkleij2015]. This combination of step-level checks, error-specific messages and help on request follows the design of Cognitive Tutors [@koedinger2007]. The reveal-after-two-attempts rule is a simple response to what those authors call the assistance dilemma: help given too early can short-circuit learning, while help withheld too long produces frustration and stalled progress.

Because every problem is laid out as an explicit sequence of steps, the structure of the solution is visible to the student, not just its result. Working through the lectures repeatedly, students see the same pattern of identifying what is given, choosing the governing relationship, computing intermediate quantities and interpreting the result. This is the organizational skill the statement of need describes, and it carries over to problems the lectures do not cover.

# Experience of use

The lectures were used as an optional supplement in ENGR 170 at Western Washington University in fall 2026, with an enrollment of 48 across two cross-listed sections. They were linked from the course's Canvas page, where roughly 60% of students opened the linked lecture each week. This undercounts use, since the lectures are also reachable directly from the public GitHub Pages site, and Canvas does not record visits made that way. In end-of-term course evaluations (22 respondents), three students named the self-guided worked examples or supplemental materials among the aspects of the course that most benefited their learning. These comments were unprompted: the evaluation form asked only open-ended questions and made no mention of the lectures. No controlled comparison of learning outcomes has been made; the design rests on the evidence for step-level and elaborated feedback cited above.

# AI-assisted development

The lectures were built with Claude Code, an AI coding assistant. For each lecture I specified the concepts it should reinforce from class, the governing equations and underlying physics, and the steps at which the lecture should animate and require a response. Claude Code implemented the lectures from these specifications. I then reviewed each lecture, iterating with Claude in a separate chat for suggestions to improve clarity, and caught errors in both the physics and in how the animations rendered. Those corrections went back to Claude Code to be fixed. The scientific content, instructional design and final verification of every lecture are mine. The AI's role was implementation and drafting under that direction.

# References
