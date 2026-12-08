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

One sentence: [To be completed by Member 5]

Who uses it and why: [To be completed by Member 5]

## Agent Design

What it perceives (input): [To be completed by Member 3]

How it decides: [To be completed by Member 3]

What it does (output / action): [To be completed by Member 3]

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
