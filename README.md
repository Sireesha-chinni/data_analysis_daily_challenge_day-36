# Student Batch Performance Analyzer

A Python data analytics challenge (Day 36) that uses user-defined functions to analyze student performance across three batches: **b7**, **b8**, and **b9**.

The project covers core Python concepts: functions, lists, dictionaries, conditions, loops, aggregation, and basic analytics logic.

## Objectives

Calculate batch-level insights and identify:

- Best-performing batch overall
- Top-performing students
- At-risk students
- Average attendance
- Average assignment submission
- Average content consumption

## Dataset

A list of dictionaries with 15 students (5 per batch). Each record has:

| Field | Description |
|---|---|
| `batch` | Batch name (b7, b8, b9) |
| `name` | Student name |
| `consumption` | Content consumption % |
| `live` | Live session attendance % |
| `recording` | Recording view % |
| `assignment_sub` | Assignment submission % |
| `assignment_score` | Assignment score |

```python
{"batch": "b7", "name": "Anil", "consumption": 72, "live": 65, "recording": 70,
 "assignment_sub": 80, "assignment_score": 75}
```

## Functions

| Function | Description |
|---|---|
| `calculate_average(values)` | Returns the average of a list of numbers, rounded to 1 decimal (0 for an empty list) |
| `find_top_performers(data, column, threshold)` | Returns students with a score **>=** the threshold in the given column |
| `find_at_risk_students(data, column, threshold)` | Returns students with a score **<** the threshold in the given column |
| `batch_summary(data)` | Returns total students, average attendance, average assignment submission, and average consumption for a batch |
| `rank_batches(batch_data)` | Compares all batches and returns the best one along with each batch's score |

### How batches are ranked

Each batch's score is the mean of its three averages:

```
score = (avg_consumption + avg_attendance + avg_assignment_sub) / 3
```

The batch with the highest score is the best-performing batch.

### Assumptions

- The dataset has no dedicated attendance column, so **attendance is measured by the `live` column**.
- **At-risk** students are those with consumption **below 20%**.
- **Top performers** are those with consumption **at or above 70%** (this cutoff is adjustable).

## Usage

```python
# Group students by batch
batch_data = {}
for s in data:
    batch_data.setdefault(s["batch"], []).append(s)

# Best batch
best, scores = rank_batches(batch_data)

# Batch-level summary
summary = batch_summary(batch_data["b9"])

# Students needing attention / top students
at_risk = find_at_risk_students(data, "consumption", 20)
top = find_top_performers(data, "consumption", 70)
```

## Output

```
Best Batch: b9

Batch Summary:
b7 - Students: 5, Avg Consumption: 50.0%, Avg Attendance: 50.0%, Avg Assignment Sub: 49.0%
b8 - Students: 5, Avg Consumption: 51.0%, Avg Attendance: 52.0%, Avg Assignment Sub: 49.4%
b9 - Students: 5, Avg Consumption: 58.6%, Avg Attendance: 60.0%, Avg Assignment Sub: 57.6%

At-Risk Students (consumption < 20%):
Ravi (b7) - 18%
Sneha (b8) - 10%
Karthik (b9) - 15%

Top Performers (consumption >= 70%):
Anil (b7) - 72%
Pooja (b7) - 85%
Asha (b8) - 90%
Rahul (b8) - 78%
Vikram (b9) - 88%
Neha (b9) - 95%
```

**Result:** b9 is the best batch (score 58.7, vs. 50.8 for b8 and 49.7 for b7).

## Note on the expected output

The challenge statement lists sample figures (e.g. b7 consumption 46.4%) that don't match the dataset provided. For example, b7's consumption averages to (72+45+18+85+30)/5 = 50.0%. The conclusion is the same, though: b9 ranks first and the order b7 < b8 < b9 holds on every metric.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Sireesha-chinni/data_analysis_daily_challenge_day-36.git
   ```
2. Open the notebook in Jupyter:
   ```bash
   jupyter notebook Day-36-Data-analytics-challenge-python.ipynb
   ```
3. Run all cells.

**Requirements:** Python 3.x. No external libraries are needed.

## Repository Structure

```
.
├── Day-36-Data-analytics-challenge-python.ipynb   # Solution notebook
└── README.md
```

## Skills Practiced

Python functions · list comprehensions · dictionaries · grouping with `setdefault` · aggregation · threshold-based filtering · f-string formatting
