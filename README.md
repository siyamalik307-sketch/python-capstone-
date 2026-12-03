# Productivity Management System

## 📌 Project Overview
The Productivity Management System is a Python-based application designed to manage daily tasks, track working time, analyze productivity, and generate visual reports.

It helps users organize their tasks, prioritize important activities, monitor focus time, and improve time management through data-driven insights.

## 🚀 Features

- **Task Management:** Add, update, delete, and complete tasks.
- **Priority Management:** Classify tasks as Low, Medium, High, and Urgent.
- **Time Tracking:** Start and stop timers to record time spent on tasks.
- **Recurring Tasks:** Support daily, weekly, and monthly recurring tasks.
- **Smart Task Ranking:** Automatically rank tasks based on priority and deadlines.
- **Productivity Analytics:** Calculate productivity scores, completion rates, and trends.
- **Visual Dashboard:** Generate charts and graphs to understand productivity.
- **Smart Insights:** Identify peak focus hours, productivity streaks, and time estimation accuracy.
- **Database Management:** Store task and time-tracking information using SQLite.

## 🛠️ Technologies Used

- Python
- SQLite
- Pandas
- NumPy
- Matplotlib

## 📂 Project Structure

```text
Productivity-Management-System/
│
├── productivity/
│   ├── __init__.py
│   ├── __main__.py
│   ├── models.py
│   ├── storage.py
│   ├── manager.py
│   ├── analytics.py
│   ├── visuals.py
│   ├── cli.py
│   └── demo.py
│
├── tests/
│   └── test_core.py
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

2. Open the project folder:

```bash
cd Productivity-Management-System
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ How to Run

Load demo data:

```bash
python -m productivity --db demo.db demo
```

Generate productivity report:

```bash
python -m productivity --db demo.db report
```

Generate visual dashboard:

```bash
python -m productivity --db demo.db dashboard -o dashboard.png
```

## 📝 Available Commands

Add a new task:

```bash
python -m productivity add "Write report" -p high -c writing -e 90 -d tomorrow
```

View upcoming tasks:

```bash
python -m productivity next
```

Start task timer:

```bash
python -m productivity start 3
```

Stop timer:

```bash
python -m productivity stop
```

Complete a task:

```bash
python -m productivity done 3
```

## 📊 Dashboard & Analytics

The system provides a visual dashboard containing:

- Tasks completed per day
- Productivity score and trends
- Focus time heatmap
- Focus time by category
- Estimated vs actual task time
- Tasks grouped by priority

## 🧪 Testing

Run the unit tests using:

```bash
python -m unittest discover -s tests
```

## 🎯 Project Objective

The main objective of this project is to improve personal productivity by combining task management, time tracking, smart prioritization, and data visualization in one integrated system.

## 👩‍💻 Author

**Your Name**

GitHub: YOUR_GITHUB_PROFILE_LINK

---

⭐ If you find this project useful, don't forget to star the repository!
