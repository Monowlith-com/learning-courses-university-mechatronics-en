---
document_id: university_mechatronics_en:study-path
series_id: university_mechatronics_en:_index
series_part: 33
document_version: 1.0.1
created: '2026-11-28'
updated: '2026-11-30'
title: Study path
author: Stephan Kühn
document_type: Companion page
project_name: Learning Courses
course: Mechatronics
language: en
group: University
study_level: University · Bachelor
study_role: Course companion
categories:
- Education/Learning Courses
- University/Mechatronics
keywords:
- Mechatronics
- University
website: https://monowlith.com
github: https://github.com/Monowlith-com/learning-courses-university-mechatronics-en
license: CC BY-NC-SA 4.0 International
---

# Study path {#studienweg}

## Check your starting point {#S1}

Check your background with three short calculations. Find power for 12 V and 2 A, acceleration from 6 N acting on 2 kg, and the derivative of $x(t)=0.5t^2$. The results are 24 W, 3 m/s² and $t$ in consistent units. Review the relevant foundation if you cannot yet justify a relationship or a unit.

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
