Smart Study Planner Agent

Member 2: Hafsa Ashraf

Roll Number: 24014119-155

Development Plan Review

The Smart Study Planner Agent will be developed in the following stages:

1. Project Structure: Create the basic project folders and files.
2. Study Planning: Develop features to organize subjects, deadlines, and available study hours.
3. Task Management: Implement task prioritization and progress tracking.
4. Testing and Integration: Test all features, fix errors, and integrate the complete project.

Risk Analysis

Risk| Solution
Incorrect user input| Add input validation.
Schedule conflicts| Adjust the timetable according to available hours.
Incomplete tasks| Reschedule pending tasks.
Limited development time| Focus on essential features first.

Member 2 Responsibilities

- Review the development plan.
- Check project milestones.
- Identify possible project risks.
- Suggest improvements.
- Coordinate with team members.

Expected Outcome

A functional Smart Study Planner Agent that generates personalized study schedules and helps students track their study progress.
# Smart Study Planner Agent

## Team

| Name | Roll Number | GitHub |
|---|---|---|
| Ariba | 089 | aribashahbaz-bot |
| Hafsa Ashraf | 155 | hafsa-ashraf687 |
| Mehwish | 229 | mehwhizzaigum-crypto |
| Hafsaria | 283 | hafsaria |
| Malika | 287 | SyedaMalaika112 |

## Idea

One sentence: Smart Study Planner Agent is an intelligent system that helps students organize their study tasks, manage their time, prioritize subjects, and generate personalized study schedules.

Who uses it and why: This system is designed for university and college students who want to manage their studies effectively. Students can use it to organize their subjects, exam dates, assignments, and available study hours.

### Problem Statement

Many students face difficulties managing their study time, completing assignments on time, and preparing for exams. They often struggle to decide which subject needs more attention.

### Objectives

- To help students manage their study tasks.
- To create personalized study schedules.
- To prioritize subjects according to deadlines and difficulty.
- To track completed and pending tasks.
- To improve students' time management.

## Agent Design
Agent Design

1. What it perceives (Input)

The Smart Study Planner Agent collects the following information from students:

- Student's subject names.
- Upcoming examination dates.
- Assignment deadlines.
- Subject difficulty levels (Easy, Medium, Hard).
- Available study hours per day.
- Completed and pending study tasks.

2. How it decides (Decision Making)

The agent uses rule-based decision-making to prepare a suitable study schedule.

1. It checks upcoming examination dates and assignment deadlines.
2. It identifies difficult subjects that need more attention.
3. It gives higher priority to urgent and difficult tasks.
4. It checks the student's available daily study hours.
5. It distributes study time among different subjects.
6. It reschedules incomplete tasks for the next available study session.

3. What it does (Output / Action)

The agent performs the following actions:

- Generates a personalized daily study timetable.
- Displays prioritized study tasks.
- Shows completed and pending assignments.
- Updates the timetable when tasks are incomplete.
- Provides study progress summaries.
- Suggests improvements to help students manage their study time.

Agent's Goal

The main goal of the Smart Study Planner Agent is to help students manage their study activities, complete tasks on time, and prepare effectively for examinations.
### Diagram


```mermaid
flowchart TD
    A([Start]) --> B[Enter Subjects and Deadlines]
    B --> C[Enter Available Study Hours]
    C --> D[Analyze Study Tasks]
    D --> E[Calculate Task Priorities]
    E --> F[Generate Study Timetable]
    F --> G[Student Follows Schedule]
    G --> H[Track Study Progress]
    H --> I{All Tasks Completed?}
    I -->|No| J[Update Study Timetable]
    J --> G
    I -->|Yes| K[Generate Progress Report]
    K --> L([End])
```


## Tools and Libraries

| Need | What we will use |
|---|---|
| Getting data | Python input |
| Processing | Python |
| Decision making | Rule-based logic |
| Output | Study timetable and progress report |

How to run it: Open the project folder in VS Code, install the required dependencies, and run the main Python script. The exact script name and command will be added when the project structure is created.


## Constraints Check

- [ ] Runs from a Python script on a local computer.
- [ ] Does not use n8n, Zapier, GitHub Actions or a hosting service.
- [ ] Setup steps will be in README and requirements.txt is included.
- [ ] No API keys are committed.
- [ ] Can be shown working in about five minutes.

## Plan

| Milestone | Goal | Owner |
|---|---|---|
| 1 | Create the basic project structure | Ariba |
| 2 | Develop the main study planning features | Mehwish |
| 3 | Implement task management and progress tracking | Hafsaria |
| 4 | Testing, documentation and final integration | Everyone |

## Risks

| What could go wrong | What we will do about it |
|---|---|
| Incorrect user input | Add input validation. |
| Schedule conflicts | Adjust the study timetable according to available hours. |
| Limited development time | Focus on essential features first. |

[Development plan and risks to be reviewed by Member 2.]
