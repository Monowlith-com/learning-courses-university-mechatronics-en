---
document_id: "university_mechatronics_en:study-path"
series_id: "university_mechatronics_en:_index"
series_part: 133
document_version: "1.1.1"
created: "2026-11-28"
updated: "2026-12-01"
title: "Study path"
author: "Stephan Kühn"
document_type: "Companion page"
project_name: "Learning Courses"
course: "Mechatronics"
language: "en"
group: "University"
study_level: "University · Bachelor"
study_role: "Course companion"
categories: ["Education/Learning Courses", "University/Mechatronics"]
keywords: ["Mechatronics", "University"]
website: "https://monowlith.com"
github: "https://github.com/Monowlith-com/learning-courses-university-mechatronics-en"
license: "CC BY-NC-SA 4.0 International"
---

# Study path {#studienweg}

## Check your starting point {#S1}

Check your background with three short calculations. Find power for 12 V and 2 A, acceleration from 6 N acting on 2 kg, and the derivative of $x(t)=0.5t^2$. The results are 24 W, 3 m/s² and $t$ in consistent units. Review the relevant foundation if you cannot yet justify a relationship or a unit.

### Extended entry diagnostic

Attempt the following tasks without consulting the answers. Explain equations, signs and units. The tasks supplement the initial test above and distinguish mathematical, mechanical, electrical, computing and control foundations.

1. **Linear algebra:** Solve $2x+y=5$ and $x-y=1$. Which matrix must be inverted? Review [linear algebra](30-M21-L02.md) as needed; also review mathematics in a foundation course.
2. **Mechanics:** A 4 kg mass is driven horizontally by 12 N, with 4 N friction opposing motion. Calculate acceleration. Review [dynamics](30-M02-L01.md).
3. **Electronics:** Two resistors, 2 kΩ and 4 kΩ, are in series across 12 V. Determine current and voltage across 4 kΩ. Review [circuits](30-M03-L01.md).
4. **Differential equation:** Given $\dot y=-2y$, $y(0)=3$, find $y(0.5)$ (time in s, coefficient in s⁻¹). Perform one explicit Euler step of 0.1 s. Review [dynamics and control](30-M02-L03.md).
5. **Programming and sampling:** A periodic task runs every 5 ms and requires at most 1 ms per execution on one processor. How many releases occur in [0, 1 s), with the first at 0? What is its isolated utilisation? Review [real-time systems](30-M07-L02.md).
6. **Control:** A normalised unity-feedback loop has static plant gain 2 and proportional controller gain 3. Find the static reference gain with negative feedback. What does this imply about stability? Review [control](30-M06-L01.md).

**Answers:** 1. $x=2$, $y=1$; coefficient matrix with rows (2, 1) and (1, −1), determinant −3. 2. 2 m/s². 3. 2 mA, 8 V. 4. $y=3e^{-2t}$ for time measured in s, $y(0.5)\approx1.104$; Euler: 2.4. 5. 200 releases, 20%; not evidence of meeting deadlines with additional tasks. 6. $6/7\approx0.857$; static statement only, no stability guarantee without a dynamic model.

**Interpretation:** Mark each task as solved independently, solved with help, or open. Review the relevant foundation and then solve a variant with changed parameters. Before M21–M30, additionally check state-space analysis, statistics, numerical simulation and the handling of reproducible measurement or simulation data. Practical laboratory, design and programming competence requires separate evidence. The University of Stuttgart requires equivalent undergraduate disciplinary competence for its master's programme; this original self-test is neither an official admission test nor evidence of academic credit. See the [source register](60-Sources.md).

- [Universität Stuttgart – Mechatronik M.Sc.](https://www.uni-stuttgart.de/studium/studienangebot/Mechatronik-M.Sc.-00001/) · Zugangsvoraussetzungen / admission requirements; diagnostic is original · Last accessed: 2026-11-29 · Domain approval pending

## Core sequence and project {#S2}

1. Start with [system design](30-M01-L01.md) and [dynamics](30-M02-L01.md). Draw the signal path and derive the force balance.
2. Work through the [circuit](30-M03-L01.md), [measurement chain](30-M04-L01.md) and [motor](30-M05-L01.md). Keep a shared error, voltage and force budget.
3. Connect [control](30-M06-L01.md), [real-time execution](30-M07-L01.md) and [automation](30-M08-L01.md). Decide what you should observe when a timing limit is exceeded.
4. Move through [motion planning](30-M09-L01.md) to [identification](30-M10-L01.md) and the [capstone](30-M10-L03.md). Keep all five simulation results and an analysis of the deviations.

## Extensions {#S3}

**Control extension:** Start from [PI design](30-M06-L02.md). Write the mechanics in state-space form with state $(x,v)$, study observability from position, and compare finite-difference velocity with a simple observer. The sources list chapters 7 and 8 of *Feedback Systems*.

**Motion extension:** Vary the lengths and targets in [kinematics](30-M09-L02.md). Plot the reachable workspace, check joint limits and map small values of $|\det J|$ using [singularities](30-M09-L03.md).

**Real-time extension:** Add justified blocking time, variable data ages and a short test matrix to the [timing analysis](30-M07-L02.md). Further university project work can include identification from measured data, HIL or multivariable control.

## Completion self-assessment {#S4}

You have finished the core when you can derive an equation from a sketch, assess a tolerance window and explain the differences between the five capstone outcomes. Give each assumption a test or a documented consequence. See [sources](60-Sources.md) for extensions and curriculum references.

## Extended bachelor and master path {#S5}

M11–M20 deepen mechanics, mathematics, electronics, drives, real-time systems, measurement, automation, FEM and micromechatronics. M21–M24 connect these skills in laboratory work and design. Choose a master profile: M25 control, M26 robotics, M27 dependability, M28 adaptive structures or M29 embedded systems. Then complete the [M30 research project](30-M30-L01.md) with reference data, baseline and sensitivity checks. Self-study does not replace supervised university laboratory work.
