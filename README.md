# CS 130: Operating Systems

The purpose of this course is to teach the concept and the design of operating systems. The topics cover,
but are not limited to, operating system concepts, system programming, kernels and processes, concurrency,
memory management, and persistent storage — including multi-program systems (processes, IPC, threads and
synchronization), memory allocation (segmentation and paging), resource management (allocation and
scheduling), file systems, transactions, and distributed system basics.

---

## Information

```text
Lectures      Week 1-12; Tue & Thu, 10:15-11:55, 1A-106 SIST
Office Hours  殷树:       Office 1A-504A SIST, Thu. 9:00-10:00 or make an appointment in advance
              毛宸炀:      1B-106 SIST, Fri. 18:00-19:00
              黄一凡:      1B-401 SIST, Thu. 21:00-22:00
Recitations   1D-106 SIST, Tue. 19:50-21:20
Code Check    After project due, 1D-108 SIST, Thu. 19:30-21:00; group order announced in class
Discussions   Please post discussions, notes or issues on Piazza
Lab access    Lingke platform; Gitea at http://10.15.29.22:3000
```

PintOS 实验环境运行在课程 Lingke 平台上。每个 Lab 有独立的 Gitea 仓库；第一次进入虚拟机后执行
`lab-setup` 即可把仓库 clone 到 `~/pintos`。详细步骤见
[Environment Setup](getting-started/environment-setup.md)。

---

## Schedule

> 2025 Fall schedule from the course page. Weekly coverage may change with class progress;
> always keep up with the reading assignments.

| Week | Date | Topic | PintOS / Due |
|---|---|---|---|
| 1 | 09-16 | Intro to CS130, Special Lecture 1 | Project 0: team up due Oct. 12 |
| 1 | 09-18 | Overview | |
| 2 | 09-23 | Basic OS Concepts (process, thread, address space, dual-mode) | |
| 2 | 09-25 | Basic OS Concepts (continued) | |
| 2 | 09-28 | Basic OS Concepts (continued) | |
| 3 | 09-30 | Holiday | |
| 3 | 10-02 | Holiday | |
| 4 | 10-07 | Holiday | |
| 4 | 10-09 | Concurrency 1: processes, Special Lecture 2 | |
| 5 | 10-14 | Concurrency 2: threads | Project 1 due Oct. 29 |
| 5 | Tutorial | VM introduction & debugging with GDB | |
| 5 | 10-16 | Concurrency 3: synchronization 1 | |
| 6 | 10-21 | Concurrency 4: synchronization 2 | |
| 6 | Tutorial | Project 1 introduction | |
| 6 | 10-23 | Concurrency 5: synchronization 3 | |
| 7 | 10-28 | Concurrency 6: synchronization 4 | |
| 7 | Tutorial | — | |
| 7 | 10-30 | Concurrency 7: scheduling | |
| 8 | 11-04 | Memory Management 1: address translation | Project 2 due Nov. 19 |
| 8 | Tutorial | — | |
| 8 | 11-06 | **Midterm Exam** (open book, no computers) | |
| 9 | 11-11 | Memory Management 2: address translation & caching | |
| 9 | Tutorial | Midterm exam review | |
| 9 | 11-13 | Memory Management 3: caching & demand paging | |
| 10 | 11-18 | Memory Management 4: demand paging | |
| 10 | Tutorial | — | |
| 10 | 11-20 | Persistent Storage 1: storage devices | Project 3 due Dec. 10 |
| 11 | 11-25 | Persistent Storage 2: disk scheduling & file systems | |
| 11 | Tutorial | — | |
| 11 | 11-27 | Persistent Storage 3: file systems | |
| 12 | 12-02 | Persistent Storage 4: efficient DNN checkpointing to persistent memory | |
| 12 | Tutorial | — | |
| 12 | 12-04 | — | |
| 13 | 12-09 | — | Project 4 due Dec. 31; additional challenge |
| 13 | Tutorial | — | |
| 13 | 12-11 | — | |
| 16 | 12-30 | **Final Exam** (open book, no computers) | |

---

## Staff

### Instructor

**殷树 (Shu Yin)** — <yinshu@shanghaitech.edu.cn>

Office: 1A-504A SIST

### Teaching Assistants

| Name | Email | Office |
|---|---|---|
| 毛宸炀 | <maochy2022@shanghaitech.edu.cn> | 1B-106 SIST |
| 黄一凡 | <huangyf2022@shanghaitech.edu.cn> | 1B-401 SIST |

---

## Textbooks & References

### Textbook

*Operating Systems: Principles and Practice*, 2nd Edition  
Thomas Anderson and Michael Dahlin  
ISBN: 978-0-9856735-2-9

### References

- PintOS documentation — [online](https://web.stanford.edu/class/cs140/projects/pintos/) / [PDF](https://web.stanford.edu/class/cs140/projects/pintos/pintos.pdf)
- *Debugging with GDB* — <https://sourceware.org/gdb/current/onlinedocs/gdb/>
- MIT 6.1810 (xv6) — <https://pdos.csail.mit.edu/6.1810/>
- OSTEP — <https://pages.cs.wisc.edu/~remzi/OSTEP/>

---

## Requirements & Grading

### Prerequisite

Computer Architecture.

### Notes

A minimum grade of C is required in this course.

### Objectives

At the completion of this course, students will be able to:

1. Understand the major characteristics of operating systems;
2. Have a firm understanding of the fundamental principles and concepts of operating systems;
3. Have a firm understanding of the major management techniques for operating systems;
4. Design, debug and implement operating-system functions on a real-world lightweight OS simulator.

### Grade Distribution

- **60% — PintOS projects** (both team members must be engaged in every project; grading is based on testcase results + written design document + face-to-face code check)
  - 10% — Project 1: Threads
  - 10% — Project 2: User Programs
  - 20% — Project 3: Virtual Memory
  - 20% — Project 4: File Systems
- **10% — Assignments**
- **10% — Midterm Exam**
- **15% — Final Exam**
- **5% — Participation**

### Letter Grades

| Score | Grade |
|---|---|
| ≥ 90 | A+ |
| 85–90 | A |
| 80–85 | A− |
| 75–80 | B+ |
| 70–75 | B |
| 60–70 | B− |
| 55–60 | C |
| ≤ 55 | F |

---

## Course Policies

### Exams

Midterm and final are open book with **one A4 printed "cheating sheet"** (option 1: printed, 9pt,
double-sided; option 2: handwritten, single-sided). Other notes and any computers (PC, Mac, phone,
tablet) are not allowed.

**No makeup projects or exams will be given.**

### Grades

- **C range** — meets expectations;
- **B range** — substantially better than expectations;
- **A range** — excellent work.

### Labs & Assignments

For Projects 1–4, students work in groups of at most **2** students.

**Offering** or **accepting** solutions from others is plagiarism and all involved parties will be
penalized according to the Academic Honesty Policy. Discussion is encouraged; when in doubt, ask the
instructor or TA.

**No late assignments** will be accepted unless there are extenuating circumstances. Foreseeable
conflicts (interviews, sports activities, etc.) must be brought to the instructor's attention before
the due date. Late homework without approval receives zero credit.

### Attendance and Absences

Attendance is expected and will be taken each class. You may miss **1 class** during the semester
without penalty; further absences result in point/grade deductions (5 points per absence).

Students are responsible for all missed work. Missing either the midterm or the final exam
automatically fails the course, regardless of project and assignment performance.

### Cheating

Students may discuss the meaning of homework problems and possible approaches. Any written portion
of an assignment must be done strictly on an individual basis.

**Bottom line:** you may not copy from another student or any other source, and you may not allow
another student to copy your work. Any violation is cheating and will result in a reduced or failing
grade.

If your class rank in assignments differs significantly from your exam rank, only the exam rank
counts toward your grade.

---

## Lab Documentation

| Lab | Topic | Student repository | Public tests |
|---|---|---|---|
| [Lab1](project-description/lab1-threads/README.md) | Threads | `pintos-project1` | 27 |
| [Lab2](project-description/lab2-user-programs/README.md) | User Programs | `pintos-project2` | 80 |
| [Lab3](project-description/lab3-virtual-memory/README.md) | Virtual Memory | `pintos-project3` | 113 |
| [Lab4](project-description/lab4-file-systems/README.md) | File Systems | `pintos-project4` | 125 |

Start with [Environment Setup](getting-started/environment-setup.md), then
[Build and Run](getting-started/build-and-run.md) and [Testing](getting-started/testing.md).

Course Gitea: <http://10.15.29.22:3000>
