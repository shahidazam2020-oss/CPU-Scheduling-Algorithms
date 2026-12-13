<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:00C9A7&height=230&section=header&text=CPU%20SCHEDULING&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Operating%20Systems%20%7C%20Process%20Management%20%7C%20Priority%20Scheduling&descAlignY=57&descSize=14&animation=fadeIn" width="100%"/>

# ⚙️ CPU Scheduling Algorithms

### Preemptive Priority Scheduling Simulator Using Python

<p>
<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Operating-Systems-243B55?style=for-the-badge"/>
<img src="https://img.shields.io/badge/CPU-Scheduling-00C9A7?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Algorithm-Preemptive%20Priority-F7931E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Process-Management-6C63FF?style=for-the-badge"/>
</p>

<p>
<img src="https://img.shields.io/github/stars/shahidazam2020-oss/CPU-Scheduling-Algorithms?style=for-the-badge&logo=github&label=STARS"/>
<img src="https://img.shields.io/github/forks/shahidazam2020-oss/CPU-Scheduling-Algorithms?style=for-the-badge&logo=github&label=FORKS"/>
<img src="https://img.shields.io/github/last-commit/shahidazam2020-oss/CPU-Scheduling-Algorithms?style=for-the-badge&logo=git&label=LAST%20UPDATE&display_timestamp=committer"/>
<img src="https://img.shields.io/github/repo-size/shahidazam2020-oss/CPU-Scheduling-Algorithms?style=for-the-badge&label=REPOSITORY%20SIZE"/>
</p>

<p>
<img src="https://komarev.com/ghpvc/?username=shahidazam2020-oss&label=PROFILE%20VIEWS&color=00C9A7&style=for-the-badge"/>
</p>

<a href="https://github.com/shahidazam2020-oss/CPU-Scheduling-Algorithms">
<img src="https://img.shields.io/badge/📂%20VIEW%20PROJECT-GitHub-181717?style=for-the-badge&logo=github"/>
</a>

<a href="https://github.com/shahidazam2020-oss/CPU-Scheduling-Algorithms/blob/master/python%20priority_preemptive.py">
<img src="https://img.shields.io/badge/💻%20VIEW%20SOURCE-Python-3776AB?style=for-the-badge&logo=python"/>
</a>

</div>

---

# 📚 Table of Contents

<details open>
<summary><b>Explore Project Documentation</b></summary>

- [📌 Project Overview](#-project-overview)
- [🎯 Problem Statement](#-problem-statement)
- [🎯 Project Objectives](#-project-objectives)
- [✨ Key Features](#-key-features)
- [📊 Project Dashboard](#-project-dashboard)
- [🧠 CPU Scheduling Fundamentals](#-cpu-scheduling-fundamentals)
- [⚙️ Preemptive Priority Scheduling](#️-preemptive-priority-scheduling)
- [🔄 Algorithm Workflow](#-algorithm-workflow)
- [📋 Process Information](#-process-information)
- [📐 Scheduling Formulas](#-scheduling-formulas)
- [📊 Sample Dataset](#-sample-dataset)
- [📈 Gantt Chart](#-gantt-chart)
- [🧮 Scheduling Results](#-scheduling-results)
- [📊 Performance Analysis](#-performance-analysis)
- [🛠️ Technologies Used](#️-technologies-used)
- [📁 Repository Structure](#-repository-structure)
- [🚀 Installation and Execution](#-installation-and-execution)
- [⌨️ User Input](#️-user-input)
- [📋 Example Output](#-example-output)
- [🎓 Learning Outcomes](#-learning-outcomes)
- [⚠️ Limitations](#️-limitations)
- [🔮 Future Improvements](#-future-improvements)
- [👨‍💻 About the Developer](#-about-the-developer)
- [🤝 Contributions](#-contributions)
- [📄 License](#-license)
- [⭐ Support the Project](#-support-the-project)

</details>

---

# 📌 Project Overview

CPU scheduling is one of the fundamental responsibilities of an operating system. It determines which process receives CPU time and in what order processes are executed.

This project implements a **Preemptive Priority CPU Scheduling Algorithm using Python**.

The simulator manages process execution according to arrival time, burst time, and priority level. It continuously checks available processes and selects the process with the highest priority.

In this implementation, a lower priority number represents a higher priority.

When a new process arrives with a higher priority than the currently executing process, the CPU interrupts the current process and switches execution to the higher-priority process.

The program calculates important scheduling metrics, including:

- Completion Time (CT)
- Turnaround Time (TAT)
- Waiting Time (WT)
- Average Waiting Time
- Average Turnaround Time

The project demonstrates practical operating systems concepts through an interactive, user-defined process scheduling simulation.

---

# 🎯 Problem Statement

In a multitasking operating system, multiple processes may compete for CPU resources simultaneously.

The operating system must determine which process should execute next while considering process arrival times, execution requirements, and scheduling priorities.

A priority-based scheduling approach assigns priority levels to processes to determine their execution order.

However, non-preemptive execution may delay an important process even when it becomes available.

The proposed implementation addresses this through Preemptive Priority Scheduling.

### Proposed Solution

Develop a Python-based scheduling simulator that:

1. Accepts user-defined process information.
2. Records arrival time, burst time, and priority.
3. Identifies processes that have arrived.
4. Selects the highest-priority available process.
5. Preempts the currently executing process when necessary.
6. Tracks process completion.
7. Calculates scheduling performance metrics.
8. Displays the results in a structured table.

---

# 🎯 Project Objectives

The main objectives of this project are:

- Understand CPU scheduling fundamentals.
- Implement Preemptive Priority Scheduling.
- Simulate process arrival and execution.
- Demonstrate priority-based CPU allocation.
- Understand dynamic process preemption.
- Calculate completion time.
- Calculate turnaround time.
- Calculate waiting time.
- Analyze average scheduling performance.
- Understand process starvation.
- Apply Python programming to operating systems concepts.

---

# ✨ Key Features

<table>
<tr>
<td width="50%">

### ⚙️ Scheduling

- Preemptive Priority Scheduling.
- Dynamic process preemption.
- Priority-based execution.
- Arrival time handling.
- Burst time management.

</td>
<td width="50%">

### 📊 Performance Metrics

- Completion Time.
- Turnaround Time.
- Waiting Time.
- Average Waiting Time.
- Average Turnaround Time.

</td>
</tr>

<tr>
<td width="50%">

### ⌨️ User Interaction

- User-defined process count.
- Custom arrival times.
- Custom burst times.
- Custom priority values.
- Console-based input.

</td>
<td width="50%">

### 📚 Educational Features

- Sample process dataset.
- Scheduling execution analysis.
- Priority comparison.
- Preemption demonstration.
- Academic documentation.

</td>
</tr>
</table>

---

# 📊 Project Dashboard

| Category | Details |
|---|---|
| Project Name | CPU Scheduling Algorithms |
| Main Algorithm | Preemptive Priority Scheduling |
| Programming Language | Python |
| Application Domain | Operating Systems |
| Scheduling Type | Preemptive |
| Process Selection | Priority-Based |
| Priority Rule | Lower Number = Higher Priority |
| Input | Arrival Time, Burst Time, Priority |
| Output | Scheduling Results Table |
| Performance Metrics | CT, TAT, WT |
| Performance Analysis | Average WT and Average TAT |
| Execution Environment | Python Terminal / VS Code |

---

# 🧠 CPU Scheduling Fundamentals

CPU scheduling determines how the processor is allocated among competing processes.

### Important Scheduling Terms

| Term | Meaning |
|---|---|
| Process | A program currently being executed |
| Arrival Time (AT) | Time when a process enters the ready queue |
| Burst Time (BT) | Total CPU execution time required |
| Priority | Importance assigned to a process |
| Completion Time (CT) | Time when a process finishes |
| Turnaround Time (TAT) | Total time spent in the system |
| Waiting Time (WT) | Time spent waiting for CPU execution |
| Response Time (RT) | Time from arrival until first CPU execution |

### Types of CPU Scheduling

**Non-Preemptive Scheduling**

Once a process receives the CPU, it continues until completion or until it voluntarily leaves the CPU.

**Preemptive Scheduling**

A running process can be interrupted when another process becomes eligible for execution under the scheduling policy.

This project focuses on Preemptive Priority Scheduling.

---

# ⚙️ Preemptive Priority Scheduling

The algorithm selects the available process with the highest priority.

### Priority Rule

```text
Lower Priority Number = Higher Priority
```

Example:

| Process | Priority | Scheduling Importance |
|---|---:|---|
| P1 | 3 | Medium |
| P2 | 1 | Highest |
| P3 | 4 | Lower |
| P4 | 2 | Second Highest |
| P5 | 5 | Lowest |

If P1 is executing and P2 arrives with a higher priority, P1 is interrupted and P2 receives the CPU.

### Execution Logic

```mermaid
flowchart TD
    A["Start"] --> B["Read Process Information"]
    B --> C["Initialize Process Data"]
    C --> D["Check Arrived Processes"]
    D --> E["Identify Available Processes"]
    E --> F["Select Highest-Priority Process"]
    F --> G["Execute Process"]
    G --> H{"Higher-Priority Process Arrives?"}
    H -->|Yes| I["Preempt Current Process"]
    I --> D
    H -->|No| J{"Process Completed?"}
    J -->|No| G
    J -->|Yes| K["Calculate Scheduling Metrics"]
    K --> L{"All Processes Completed?"}
    L -->|No| D
    L -->|Yes| M["Display Results"]
    M --> N["End"]
```

---

# 🔄 Algorithm Workflow

The complete scheduling process follows these steps:

1. Start the program.
2. Ask the user for the number of processes.
3. Collect arrival time for each process.
4. Collect burst time for each process.
5. Collect priority for each process.
6. Initialize remaining execution time.
7. Identify all processes that have arrived.
8. Select the process with the highest priority.
9. Execute the selected process.
10. Check whether a higher-priority process has arrived.
11. Preempt the current process if necessary.
12. Continue until all processes finish.
13. Calculate CT, TAT, and WT.
14. Calculate average waiting and turnaround times.
15. Display the final scheduling table.

---

# 📋 Process Information

Each process contains three important input attributes.

| Attribute | Description |
|---|---|
| Process ID | Unique process identifier |
| Arrival Time | Time when the process becomes available |
| Burst Time | CPU time required for completion |
| Priority | Scheduling importance |

### Example Process Representation

```text
Process ID: P1
Arrival Time: 0
Burst Time: 10
Priority: 3
```

The scheduler uses these attributes to determine the execution order.

---

# 📐 Scheduling Formulas

The simulator uses standard operating systems scheduling formulas.

### 1. Completion Time

The time at which a process finishes execution.

```text
CT = Completion Time
```

### 2. Turnaround Time

The total time between process arrival and completion.

```text
TAT = CT - AT
```

### 3. Waiting Time

The total time a process spends waiting for CPU execution.

```text
WT = TAT - BT
```

### 4. Average Waiting Time

```text
Average WT = Sum of Waiting Times / Number of Processes
```

### 5. Average Turnaround Time

```text
Average TAT = Sum of Turnaround Times / Number of Processes
```

### 6. Response Time

```text
RT = First CPU Start Time - Arrival Time
```

**Note:** Response Time is identified as a required metric in the accompanying assignment documentation, but it is not included in the current implementation's reported result table.

---

# 📊 Sample Dataset

The repository includes the following sample process dataset.

| Process | Arrival Time | Burst Time | Priority |
|---|---:|---:|---:|
| P1 | 0 | 10 | 3 |
| P2 | 2 | 5 | 1 |
| P3 | 4 | 3 | 4 |
| P4 | 6 | 8 | 2 |
| P5 | 8 | 1 | 5 |

### Priority Interpretation

- P2 has the highest priority.
- P4 has the second-highest priority.
- P1 has the third-highest priority.
- P3 has the fourth-highest priority.
- P5 has the lowest priority.

---

# 📈 Gantt Chart

The sample execution demonstrates how preemption changes the execution order.

### Scheduling Timeline

```text
Time:  0       2           7               15              23      26  27
       |-------|-----------|---------------|---------------|-------|---|
CPU:   |  P1   |    P2     |      P4       |      P1       |  P3   |P5 |
       |-------|-----------|---------------|---------------|-------|---|
```

### Execution Sequence

| Time Interval | Process | Description |
|---|---|---|
| 0–2 | P1 | P1 starts execution |
| 2–7 | P2 | P2 arrives with higher priority and preempts P1 |
| 7–15 | P4 | P4 executes next |
| 15–23 | P1 | P1 resumes and completes |
| 23–26 | P3 | P3 executes and completes |
| 26–27 | P5 | P5 executes and completes |

### Why Does Preemption Occur?

At time 2, P2 arrives with priority 1, while P1 has priority 3.

Because a lower priority number represents higher priority, P2 interrupts P1.

---

# 🧮 Scheduling Results

The project produces the following sample results.

| PID | AT | BT | Priority | CT | TAT | WT |
|---|---:|---:|---:|---:|---:|---:|
| P1 | 0 | 10 | 3 | 23 | 23 | 13 |
| P2 | 2 | 5 | 1 | 7 | 5 | 0 |
| P3 | 4 | 3 | 4 | 26 | 22 | 19 |
| P4 | 6 | 8 | 2 | 15 | 9 | 1 |
| P5 | 8 | 1 | 5 | 27 | 19 | 18 |

### Average Performance

| Metric | Result |
|---|---:|
| Average Waiting Time | 10.2 |
| Average Turnaround Time | 15.6 |

These results correspond to the sample analysis included in the repository.

---

# 📊 Performance Analysis

The sample results demonstrate how process priority influences CPU allocation.

### Waiting Time Comparison

| Process | Waiting Time |
|---|---:|
| P1 | 13 |
| P2 | 0 |
| P3 | 19 |
| P4 | 1 |
| P5 | 18 |

### Turnaround Time Comparison

| Process | Turnaround Time |
|---|---:|
| P1 | 23 |
| P2 | 5 |
| P3 | 22 |
| P4 | 9 |
| P5 | 19 |

### Key Observations

1. P2 executes immediately after its arrival because it has the highest priority.
2. P1 is interrupted and resumes execution later.
3. P4 receives CPU time before P1 resumes because of its higher priority.
4. Lower-priority processes may experience longer waiting times.
5. Priority scheduling can cause starvation when higher-priority processes continuously arrive.
6. Average waiting and turnaround times provide an overview of scheduling performance.

---

# 🛠️ Technologies Used

<div align="center">

| Technology | Purpose |
|---|---|
| Python | Algorithm implementation |
| VS Code | Development environment |
| Python Terminal | Program execution |
| Operating Systems | Scheduling concepts |
| Git | Version control |
| GitHub | Project hosting and documentation |

<br>

<img src="https://skillicons.dev/icons?i=python,vscode,git,github&perline=4"/>

</div>

---

# 📁 Repository Structure

```text
CPU-Scheduling-Algorithms/
│
├── Advanced CPU Scheduling Algorithms.docx
│   └── Academic assignment, sample dataset,
│       execution analysis and documentation
│
├── python priority_preemptive.py
│   └── Main Python implementation
│
├── python3 priority_preemptive.py
│   └── Additional Python 3 implementation
│
├── Capture-2.PNG
│   └── Example program execution/output
│
└── README.md
    └── Project documentation
```

---

# 🚀 Installation and Execution

Follow these steps to run the project locally.

### 1. Clone Repository

```bash
git clone https://github.com/shahidazam2020-oss/CPU-Scheduling-Algorithms.git
```

### 2. Navigate to Project Directory

```bash
cd CPU-Scheduling-Algorithms
```

### 3. Check Python Installation

```bash
python --version
```

Alternatively:

```bash
python3 --version
```

### 4. Run the Main Program

```bash
python "python priority_preemptive.py"
```

Alternatively, run:

```bash
python3 "python3 priority_preemptive.py"
```

### 5. Enter Process Information

Provide the requested process count, arrival times, burst times, and priority values.

### 6. View Results

The program displays the scheduling results in a tabular format, including completion time, turnaround time, and waiting time.

---

# ⌨️ User Input

The program accepts user-defined process information.

### Input Requirements

```text
Enter number of processes:

Process 1:
Arrival Time:
Burst Time:
Priority:

Process 2:
Arrival Time:
Burst Time:
Priority:
```

The same information is collected for each process.

### Example Input

```text
Number of processes: 5

P1: Arrival = 0, Burst = 10, Priority = 3
P2: Arrival = 2, Burst = 5, Priority = 1
P3: Arrival = 4, Burst = 3, Priority = 4
P4: Arrival = 6, Burst = 8, Priority = 2
P5: Arrival = 8, Burst = 1, Priority = 5
```

---

# 📋 Example Output

```text
PID    AT    BT    PR    CT    TAT    WT
------------------------------------------------
1      0     10    3     23    23     13
2      2     5     1     7     5      0
3      4     3     4     26    22     19
4      6     8     2     15    9      1
5      8     1     5     27    19     18
------------------------------------------------

Average Waiting Time = 10.2
Average Turnaround Time = 15.6
```

---

# 🎓 Learning Outcomes

This project provides practical experience with:

- Operating systems fundamentals.
- CPU scheduling algorithms.
- Process management.
- Process arrival and execution.
- Preemptive scheduling.
- Priority-based process selection.
- Ready queue concepts.
- Completion time calculation.
- Turnaround time calculation.
- Waiting time calculation.
- Scheduling performance analysis.
- Python programming.
- Algorithmic problem-solving.

---

# ⚠️ Limitations

The current implementation focuses specifically on Preemptive Priority Scheduling.

### Current Implementation

- Preemptive Priority Scheduling.
- Dynamic process execution.
- User-defined process information.
- Completion Time calculation.
- Turnaround Time calculation.
- Waiting Time calculation.
- Average Waiting Time.
- Average Turnaround Time.

### Current Limitations

- Response Time is not included in the reported output.
- Automatic Gantt chart generation is not implemented.
- No graphical user interface is included.
- Other scheduling algorithms are not currently implemented in this repository.
- Starvation prevention mechanisms are not included.
- Automated scheduling test cases could be expanded.

---

# 🔮 Future Improvements

The project can be extended with additional operating systems scheduling concepts.

### Additional Algorithms

- First Come First Served (FCFS).
- Shortest Job First (SJF).
- Shortest Remaining Time First (SRTF).
- Round Robin Scheduling.
- Non-Preemptive Priority Scheduling.
- Multilevel Queue Scheduling.
- Multilevel Feedback Queue Scheduling.

### Performance Enhancements

- Add Response Time calculation.
- Generate automatic Gantt charts.
- Calculate CPU utilization.
- Calculate throughput.
- Compare multiple scheduling algorithms.
- Implement starvation prevention.
- Introduce aging mechanisms.
- Export scheduling results to CSV.

### Interface Improvements

- Develop a graphical user interface.
- Add interactive process visualization.
- Create an execution timeline.
- Display scheduling statistics.
- Support larger process datasets.

---

# 📚 Academic Context

| Category | Details |
|---|---|
| Subject | Advanced Operating Systems |
| Topic | Preemptive Priority Scheduling |
| Language | Python |
| Project Type | Academic Implementation |
| Main Objective | Process Scheduling Simulation |

This project was developed to demonstrate the implementation and analysis of a CPU scheduling algorithm through Python programming.

It provides a practical understanding of how operating systems allocate CPU resources based on process priority.

---

# 👨‍💻 About the Developer

<div align="center">

<img src="https://img.shields.io/badge/Developer-Shahid%20Azam-00C9A7?style=for-the-badge&logo=github&logoColor=white"/>

### Shahid Azam

**MS Computer Science | Artificial Intelligence Specialization**

Institute of Management Sciences, Peshawar, Pakistan

</div>

I am interested in computer science, artificial intelligence, machine learning, operating systems, and research-oriented software development.

My work focuses on building practical projects that demonstrate programming concepts, computational problem-solving, and the application of technology to real-world challenges.

### Technical Interests

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Operating Systems
- Python Development
- Computer Vision
- Data Science
- Natural Language Processing
- Algorithm Design

### Connect With Me

<div align="center">

<a href="https://github.com/shahidazam2020-oss">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://www.linkedin.com/in/shahid-azam-mughal-787b58235">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="https://www.researchgate.net/profile/Shahid-Azam-5">
<img src="https://img.shields.io/badge/ResearchGate-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white"/>
</a>

<a href="https://orcid.org/0009-0001-6825-8863">
<img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white"/>
</a>

<a href="https://t.me/shahiduoch">
<img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/>
</a>

</div>

---

# 🤝 Contributions

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork this repository.
2. Create a new feature branch.
3. Implement your changes.
4. Commit your improvements.
5. Submit a pull request.

Your contributions can help improve the implementation, documentation, and educational value of this project.

---

# 📄 License

No license file is currently included in this repository.

Please contact the repository owner before redistributing or reusing the project beyond applicable GitHub permissions.

---

# ⭐ Support the Project

If you find this project useful for understanding operating systems and CPU scheduling, consider supporting it.

- ⭐ Star the repository.
- 🍴 Fork the project.
- 🐛 Report issues.
- 💡 Suggest improvements.
- 🤝 Contribute new features.
- 📢 Share it with other developers and students.

<div align="center">

<a href="https://github.com/shahidazam2020-oss/CPU-Scheduling-Algorithms">
<img src="https://img.shields.io/badge/⭐%20STAR%20THIS%20REPOSITORY-181717?style=for-the-badge&logo=github"/>
</a>

<br><br>

### ⚙️ Understand Processes. Manage Priorities. Optimize CPU Scheduling.

**Operating Systems • Python • Algorithm Design • Process Management**

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C9A7,50:243B55,100:141E30&height=130&section=footer&animation=fadeIn" width="100%"/>

**Made with ❤️ by Shahid Azam**

</div>
