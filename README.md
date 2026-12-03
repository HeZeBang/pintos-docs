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
              贺泽邦:      1B-203 SIST, By appointment
              李彦浩:      1B-501 SIST, By appointment
Recitations   TBD, please follow the activities on Piazza
Code Check    TBD, please follow the activities on Piazza
Discussions   Please post discussions, notes or issues on Piazza
Lab access    Lingke platform; Gitea at http://10.15.29.22:3000
```

PintOS 实验环境运行在课程 Lingke 平台上。每个 Lab 有独立的 Gitea 仓库；第一次进入虚拟机后执行
`lab-setup` 即可把仓库 clone 到 `~/pintos`。详细步骤见
[Environment Setup](getting-started/environment-setup.md)。

---

## Schedule

> 2026 Fall. Week 1 starts **2026-09-14**; week 16 starts **2026-12-28**.
> 每周合并为一行；日期按周二/周四排，具体调整以课堂/Piazza 为准。

| Week | Date | Topic |
|---|---|---|
| 1 | 09-15<br>09-17 | Intro to CS130, Special Lecture 1<br>Overview |
| 2 | 09-22<br>09-24 | Basic OS Concepts (process, thread, address space, dual-mode)<br>Basic OS Concepts (continued) |
| 3 | 09-29<br>10-01 | Basic OS Concepts (continued)<br>Holiday (National Day, subject to school calendar) |
| 4 | 10-06<br>10-08 | Holiday (National Day, subject to school calendar)<br>Concurrency 1: processes, Special Lecture 2 |
| 5 | 10-13<br>10-15 | Concurrency 2: threads<br>Concurrency 3: synchronization 1 |
| 6 | 10-20<br>10-22 | Concurrency 4: synchronization 2<br>Concurrency 5: synchronization 3 |
| 7 | 10-27<br>10-29 | Concurrency 6: synchronization 4<br>Concurrency 7: scheduling |
| 8 | 11-03<br>TBD | Memory Management 1: address translation<br>**Midterm Exam**（日期/时间 TBD） |
| 9 | 11-10<br>11-12 | Memory Management 2: address translation & caching<br>Memory Management 3: caching & demand paging |
| 10 | 11-17<br>11-19 | Memory Management 4: demand paging<br>Persistent Storage 1: storage devices |
| 11 | 11-24<br>11-26 | Persistent Storage 2: disk scheduling & file systems<br>Persistent Storage 3: file systems |
| 12 | 12-01<br>12-03 | Persistent Storage 4<br>Tutorial / review |
| 13 | 12-08<br>12-10 | —<br>— |
| 16 | TBD | **Final Exam**（日期/时间 TBD） |

### Key dates

| Item | Date / Deadline |
|---|---|
| Project 0: team up | TBD |
| Project 1 | 2026-10-24（具体时间见 Piazza） |
| Project 2 | 2026-11-27 23:59 |
| Project 3 | 2026-12-20（tentative） |
| Project 4 | 2027-01-03 |
| Midterm Exam | TBD |
| Final Exam | TBD |

## Staff

### Instructor

**殷树 (Shu Yin)** — <yinshu@shanghaitech.edu.cn>

Office: 1A-504A SIST

### Teaching Assistants

| Name | Email | Office |
|---|---|---|
| 贺泽邦 | <hezb2023@shanghaitech.edu.cn> | 1B-203 SIST, By appointment |
| 李彦浩 | <liyh2025@shanghaitech.edu.cn> | 1B-501 SIST, By appointment |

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
