# Instructor guide

How to fit these self-guided lectures into an introductory materials science and
engineering (MSE) course. For the technical side of the repo, see
[MAINTAINING.md](MAINTAINING.md).

## Suggested sequence

The lectures follow the order of a standard introductory course: bonding,
structure, defects, diffusion, mechanical behavior, then phase diagrams. Each one
stands alone, so you can skip or reorder them. The last column gives the matching
chapter in Callister and Rethwisch, *Fundamentals of Materials Science and
Engineering: An Integrated Approach*, 5th edition.

| Order | No. | Lecture | Topic | Textbook |
| --- | --- | --- | --- | --- |
| 1 | 2s | [The Bond-Energy Curve](https://dglosser.github.io/Self_Guided_Lectures_170/bond-energy-solver.html) | Atomic bonding | Ch. 2 |
| 2 | 3s | [Theoretical Density](https://dglosser.github.io/Self_Guided_Lectures_170/lecture3s_density-solver.html) | Crystal structure | Ch. 3 |
| 3 | 3bs | [Miller Indices](https://dglosser.github.io/Self_Guided_Lectures_170/lecture3bs_miller-planes.html) | Crystal planes | Ch. 3 |
| 4 | 4s | [Molecular Weight of a Polymer](https://dglosser.github.io/Self_Guided_Lectures_170/lecture4s_molecular-weight.html) | Polymers | Ch. 4 |
| 5 | 5s | [Equilibrium Vacancy Concentration](https://dglosser.github.io/Self_Guided_Lectures_170/lecture5s_vacancy-concentration.html) | Point defects | Ch. 5 |
| 6 | 6s | [Carburizing](https://dglosser.github.io/Self_Guided_Lectures_170/lecture6s_carburizing.html) | Diffusion | Ch. 6 |
| 7 | 7s | [Reading a Stress–Strain Curve](https://dglosser.github.io/Self_Guided_Lectures_170/lecture7s_stress-strain.html) | Mechanical properties | Ch. 7 |
| 8 | 8s | [Hall–Petch](https://dglosser.github.io/Self_Guided_Lectures_170/lecture8s_hall-petch.html) | Strengthening | Ch. 8 |
| 9 | 9s | [Fracture Toughness and Critical Crack Size](https://dglosser.github.io/Self_Guided_Lectures_170/lecture9s_fracture-toughness.html) | Failure | Ch. 9 |
| 10 | 10s | [The Lever Rule](https://dglosser.github.io/Self_Guided_Lectures_170/lecture10s_lever-rule.html) | Phase diagrams | Ch. 10 |

The site index sorts by number and letters, so it lists 3bs above 3s. In a
course, 3s comes first.

## Ways to use each lecture

| No. | Pre-class | In class | Homework |
| --- | --- | --- | --- |
| 2s | Read the first four steps before the bonding lecture to meet the energy curve. | Pause at the step where the two curves add, and ask where the ions will sit. | Solve for the repulsive energy, then explain what a deeper well would mean. |
| 3s | Count the atoms in the cell so class time can go to the density formula. | Tally the atoms together, then have pairs calculate the lattice parameter. | Complete all steps, then repeat by hand for another FCC metal. |
| 3bs | Learn the intercept and reciprocal recipe before class. | Work the plane together, then sketch new planes on the board. | Complete all steps, then index a second plane by hand. |
| 4s | Meet the two averages and the idea of a distribution. | Build the number-average sum as a class, then have students do the weight average. | Complete all steps, then explain why the two averages differ. |
| 5s | Read the first step for why vacancies exist. | Work the chain of five short calculations in pairs, one step at a time. | Complete all steps, then repeat at a lower temperature by hand. |
| 6s | Read the first two steps to meet the diffusion model and its symbols. | Work the interpolation step together. It is often a new skill. | Complete all steps, then predict the time needed to double the depth. |
| 7s | Read the first step for the definitions of stress and strain. | Have students call out each value from the projected curve before checking it. | Complete all steps, then describe the metal in words using the four numbers. |
| 8s | Read the first two steps to see why grain boundaries matter. | Find the slope and intercept together, then have students make the prediction. | Complete all steps, then predict the strength at another grain size by hand. |
| 9s | Read the first two steps to meet stress intensity and fracture toughness. | Ask for a prediction before the overload step: what happens if stress doubles? | Complete all steps, then decide whether a given flaw is safe at a new stress. |
| 10s | Click through the worked example before class. | Read the tie line together, then have half the room find each phase fraction. | Complete all steps, then check that the two fractions add to 1. |

The pages do not record, grade or submit anything, and reloading a page clears
its answers. For homework credit, ask students to hand in their written work or a
screenshot of the last step.

### How it works in practice

In ENGR 170 at Western Washington University, students use these lectures at
home in the evening after class, and again as needed when studying for exams.
Each lecture takes 10 to 15 minutes. In teaching evaluations, several students
commented that the lectures were good for learning and studying.

## Adapt a lecture

Each lecture is one HTML file with its text, styles and code inside. To change a
problem, copy the file, open the copy in a text editor, and edit it.

If you change a number, change it everywhere it appears. The same value is
usually in the constants near the top of the script, the step text, the worked
solution, the answer check, and the feedback for wrong answers. Then click
through every step to confirm that they agree.

## Add a lecture

1. Copy `template/lecture-template.html` to a new file in the repo root.
2. Fill in the three meta tags at the top: number, title and topic.
3. Write two to four learning objectives in the block provided.
4. Replace the placeholder section with your content.
5. Rebuild the index with `py build_index.py` (Windows) or
   `python3 build_index.py` (macOS and Linux). On GitHub, this also happens
   automatically on every push to `main`.

The template is a plain page: it has no step-through or answer checking. To get
those, start from a copy of an existing lecture instead. File naming and metadata
rules are in [MAINTAINING.md](MAINTAINING.md).

## Browser requirements

- A current version of Chrome, Edge, Firefox or Safari, with JavaScript turned on.
- No plugins, accounts or installation.
- An internet connection to open the live site. Downloaded copies work offline.
- The pages adjust to phones and tablets. A laptop or larger screen keeps the
  diagram and the steps side by side.

Students in ENGR 170 have used the lectures on both cell phones and laptops.
