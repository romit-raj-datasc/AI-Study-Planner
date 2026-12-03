# Project Details

## Project identification

- **Title:** AI Study Planner — Dynamic Heuristic Exam & Syllabus Scheduler
- **Course:** Computational Thinking and Programming (2026CSAE100)
- **Team:** Code & Caffeine
- **Submission date in report:** 30 November 2026
- **Architecture stated in report:** Python 3.8+ OOP reference engine using `json`, `os`, and `datetime`, together with an interactive web application.

## Problem addressed

Engineering students preparing for end-semester examinations across multiple courses may focus only on the nearest exam date and overlook syllabus completion and relative subject difficulty. The project describes a rule-based heuristic engine that ranks registered subjects and distributes daily study hours proportionally.

## Mathematical heuristic engine

Each registered course is represented as a stateful `Subject` entity and evaluated using deadline urgency, self-assessed difficulty (1–5), and incomplete syllabus ratio.

| Metric | Formula | Role |
|---|---|---|
| Deadline urgency | `Urgency = 1 / (Days_Left + 1)` | Increases urgency as the exam approaches; adding 1 avoids division by zero. |
| Incomplete weight | `Winc = 1 - (Progress_Percent / 100)` | Ranges from 1.0 at 0% completion to 0.0 at 100% completion. |
| Priority score | `Score = (Difficulty × 2) + (Urgency × 20) + (Winc × 5)` | Composite score used to rank subjects in descending order. |
| Daily hour allocation | `Hours_i = (Score_i / Σ Score) × Available_Hours` | Proportional allocation across active courses where `Days_Left > 0`. |

## Features described in the live application

1. **Priority-ranked subject workspace:** Displays registered courses sorted by `priority_score()`, with exam countdowns, difficulty ratings, and score breakdowns.
2. **Interactive syllabus checklists:** Checking or unchecking topics recalculates completion percentages, updates priority scores, and rebalances the daily schedule.
3. **Dynamic daily allocation studio:** Adjusts available daily study hours through a slider, numeric input, or 2h, 4h, 6h, and 8h presets. Displays proportional distribution and per-subject allocations.
4. **Live Python CLI output and JSON persistence:** Mirrors a formatted console schedule report alongside real-time `study_data.json` serialization and export.
5. **Input validation and fault tolerance:** Enforces non-empty subject names, future exam dates in `DD-MM-YYYY` format, difficulty bounds (1–5), and duplicate prevention.

## Team contributions

| Member | Enrollment number | Assigned responsibility |
|---|---|---|
| Romit Raj | S26CSEU2340 | Core OOP architecture, Subject class design, and mathematical priority formula design |
| Parth Sachdeva | S26CSEU2357 | File I/O persistence layer: JSON serialization, deserialization, and storage |
| Priyanshu Kumar | S26CSEU2314 | Menu interface loop, user input validation, date arithmetic using `datetime`, and error trapping |
| Tanishk Chhapre | S26CSEU2288 | Documentation, report layout formatting, and system flowchart design |
| Mohit Thakur | S26CSEU2309 | Sample dataset generation, integration testing, web deployment, and repository management |

## Links

- [Published Google Sites application](https://sites.google.com/view/ai-study-planner-code-n-caffe/full-page-embed)
- [GitHub repository](https://github.com/romit-raj-datasc/AI-Study-Planner)

## Source-material note

This document is transcribed from the team's two-page *AI Study Planner — Live Web Application & Project Submission* report. The report describes the reference engine and application features but does not include the complete source-code files. This repository therefore documents the submitted project and does not claim to be a complete source-code archive.
