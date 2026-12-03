# AI Study Planner — Dynamic Heuristic Exam & Syllabus Scheduler

**Course:** Computational Thinking and Programming (2026CSAE100)  
**Team:** Code & Caffeine  
**Submission date:** 30 November 2026

## Live application

[Open the AI Study Planner](https://sites.google.com/view/ai-study-planner-code-n-caffe/full-page-embed)

## Project overview

The AI Study Planner helps engineering students organise exam preparation by ranking registered subjects using deadline urgency, self-assessed difficulty, and incomplete syllabus work. It then distributes available daily study hours proportionally across active courses.

## Heuristic model

The submitted project report specifies these calculations:

- **Deadline urgency:** `Urgency = 1 / (Days_Left + 1)`
- **Incomplete weight:** `Winc = 1 - (Progress_Percent / 100)`
- **Priority score:** `Score = (Difficulty × 2) + (Urgency × 20) + (Winc × 5)`
- **Daily hour allocation:** `Hours_i = (Score_i / Sum_of_Active_Scores) × Available_Hours`

Daily allocation includes active courses where `Days_Left > 0`.

## Features described in the report

- Priority-ranked subject workspace with exam countdowns and score breakdowns.
- Interactive syllabus checklists that update completion, priority scores, and schedules.
- Adjustable daily study hours with proportional per-subject allocation.
- Python CLI-style schedule output and JSON state serialization/export.
- Input validation for subject names, future exam dates (DD-MM-YYYY), difficulty values (1–5), and duplicate subjects.

## Team — Code & Caffeine

| Member | Enrollment ID | Contribution |
|---|---|---|
| Romit Raj | S26CSEU2340 | Core OOP architecture, Subject class design, priority formula |
| Parth Sachdeva | S26CSEU2357 | JSON persistence, serialization, deserialization and storage |
| Priyanshu Kumar | S26CSEU2314 | Menu loop, input validation, date arithmetic and error handling |
| Tanishk Chhapre | S26CSEU2288 | Documentation, report formatting and system flowchart |
| Mohit Thakur | S26CSEU2309 | Sample data, integration testing, web deployment and repository management |

## Repository contents and scope

This repository records the deliverables supplied for the project: the published web application and its submission report. The original editable source-code bundle was not included in the materials provided, so this repository does not claim to contain the application's full source or local run instructions.

The submitted report is intended to be stored at `docs/AI-Study-Planner-Submission-Report.pdf`.

## Academic project

Collaborative experiential learning project for Computational Thinking and Programming (2026CSAE100).
