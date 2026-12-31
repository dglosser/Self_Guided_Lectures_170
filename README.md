# Self-Guided Lectures for Introductory Materials Science

This repo consists of ten short, interactive lectures that walk students through worked problems in
introductory materials science. Each one is a single web page. Students step
through a problem with a live diagram, enter their own answers, and get feedback
on common mistakes. After two wrong tries they can ask to see the working.

**Start here: [open the live site](https://dglosser.github.io/Self_Guided_Lectures_170/)**

The lectures were made for ENGR 170 Introduction to Materials Science and Engineering at Western Washington University.

## Who it is for

- **Students** in a first or second year engineering program who are taking an
  introductory materials science course.
- **Instructors** who want ready-made pre-class, in-class or homework problems.
  See the [instructor guide](docs/INSTRUCTOR_GUIDE.md).

## How to use it

**Online:** open the [live site](https://dglosser.github.io/Self_Guided_Lectures_170/) and pick a lecture. There is nothing to
install and no account to create.

**Offline:** download this repo (green **Code** button, then **Download ZIP**),
unzip it, and open `index.html` in a web browser.

Within a lecture, use **Next** and **Back** to move between steps. On steps that
ask for an answer, type a number and press **Check**. The next step unlocks once
the answer is right or the working has been shown. Have a calculator handy.

## Lectures

The number matches the course lecture each one supports. The "s" means
"supplement", so 3bs goes with Lecture 3b.

| No. | Lecture | Topic | What students do |
| --- | --- | --- | --- |
| 2s | [The Bond-Energy Curve](https://dglosser.github.io/Self_Guided_Lectures_170/bond-energy-solver.html) | Atomic bonding | Combine attraction and repulsion into the energy curve of a sodium-chlorine ion pair, then solve for the repulsive energy. |
| 3s | [Theoretical Density](https://dglosser.github.io/Self_Guided_Lectures_170/lecture3s_density-solver.html) | Crystal structure | Count the atoms in a copper unit cell and predict the density of the metal. |
| 3bs | [Miller Indices](https://dglosser.github.io/Self_Guided_Lectures_170/lecture3bs_miller-planes.html) | Crystal planes | Name a plane in a cubic crystal and calculate the spacing between parallel planes. |
| 4s | [Molecular Weight of a Polymer](https://dglosser.github.io/Self_Guided_Lectures_170/lecture4s_molecular-weight.html) | Polymers | Compute two molecular-weight averages and the average chain length of a polypropylene sample. |
| 5s | [Equilibrium Vacancy Concentration](https://dglosser.github.io/Self_Guided_Lectures_170/lecture5s_vacancy-concentration.html) | Point defects | Calculate how many lattice sites are empty in copper at 1000 °C. |
| 6s | [Carburizing](https://dglosser.github.io/Self_Guided_Lectures_170/lecture6s_carburizing.html) | Diffusion | Find the carbon concentration below the surface of a steel gear after 10 hours. |
| 7s | [Reading a Stress–Strain Curve](https://dglosser.github.io/Self_Guided_Lectures_170/lecture7s_stress-strain.html) | Mechanical properties | Read stiffness, yield strength, tensile strength and ductility off one curve. |
| 8s | [Hall–Petch](https://dglosser.github.io/Self_Guided_Lectures_170/lecture8s_hall-petch.html) | Strengthening | Fit the line relating grain size to yield strength, then predict the strength at a new grain size. |
| 9s | [Fracture Toughness and Critical Crack Size](https://dglosser.github.io/Self_Guided_Lectures_170/lecture9s_fracture-toughness.html) | Failure | Find the crack size that causes sudden fracture, and see how an overload shrinks it. |
| 10s | [The Lever Rule](https://dglosser.github.io/Self_Guided_Lectures_170/lecture10s_lever-rule.html) | Phase diagrams | Read a tie line on the copper–nickel phase diagram and calculate how much liquid and solid are present. |

## Prerequisites

- Algebra, including rearranging an equation to solve for an unknown.
- Scientific notation, exponents, square roots, and the slope of a line.
- First-term college chemistry: atoms, ions, moles, and atomic mass.
- Basic unit conversion (nm to cm, mm to m, °C to K).

No calculus or programming is needed.

## How to cite

Citation details are in [CITATION.cff](CITATION.cff). On GitHub, the
**Cite this repository** button generates APA and BibTeX entries from that file.

> Glosser, D. (2026). *Self-Guided Lectures for Introductory Materials Science*
> [Open educational resource]. https://github.com/dglosser/Self_Guided_Lectures_170

A paper describing these lectures is in preparation for the Journal of Open Source Education (see `paper/`).

## License

This project uses two licenses:

| What | License | File |
| --- | --- | --- |
| Lecture content: text, problems, diagrams, and the documentation in this repo | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [LICENSE](LICENSE) |
| Code: `build_index.py`, the GitHub Actions workflow, and the HTML, CSS and JavaScript that run the lectures and template | [MIT](https://opensource.org/license/mit) | [LICENSE-CODE](LICENSE-CODE) |

You may share and adapt both, including commercially. For lecture content, give
credit, link to the license, and say if you made changes. For code, keep the
copyright and license notice.

## Maintaining and contributing

To add a lecture or rebuild the index, see
[docs/MAINTAINING.md](docs/MAINTAINING.md). To report an error or suggest a
change, [open an issue](https://github.com/dglosser/Self_Guided_Lectures_170/issues).
