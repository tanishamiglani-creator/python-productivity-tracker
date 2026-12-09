# Integrated Task & Productivity Management System

**Submitted by:** Tanisha Miglani  
**Course:** B.Tech CSE — K.R. Mangalam University  

An integrated Python application built in Jupyter Notebook (`productivity_tracker (1).ipynb`) to manage daily tasks, store records in CSV format (`tasks.csv`), analyze productivity trends using **Pandas**, and generate visual insights using **Matplotlib** (`productivity_charts.png`).

---

## Phase 1: System Design & Planning

### 1. Data Schema (`tasks.csv`)
| Field Name | Data Type | Rules / Allowed Values |
| :--- | :--- | :--- |
| `task_id` | String (Numeric) | Auto-incremented unique ID starting at `101` |
| `title` | String | Non-empty task title |
| `category` | String | `Academic`, `Work`, `Personal`, `Health`, `Project` |
| `priority` | String | `High`, `Medium`, `Low` |
| `due_date` | String | `YYYY-MM-DD` date format |
| `estimated_hours` | Float | Must be `> 0` and `<= 100` |
| `actual_hours` | Float | `0.00` while pending; `>= 0` upon completion |
| `status` | String | `Pending` or `Completed` |
| `completed_date` | String | `YYYY-MM-DD` (recorded when marked `Completed`) |

### 2. Application Workflow
1. **Storage Initialization:** Automatically creates `tasks.csv` with baseline sample tasks if not already present.
2. **Task Operations (CRUD):** Interactive menu supporting viewing, adding, updating (completion status, priority, due date), deleting, and searching/filtering tasks.
3. **Analytics & Visualization:** Uses Pandas to calculate completion rate, estimation accuracy, and category-wise hours, generating a 4-panel Matplotlib dashboard (`productivity_charts.png`).
4. **Validation & Exception Handling:** Validates strings, dates, categories, and numeric boundaries (`0 < hours <= 100`) to prevent invalid records or runtime crashes.

---

## How to Run

1. Open `productivity_tracker (1).ipynb` in **Jupyter Notebook**.
2. Ensure `pandas` and `matplotlib` are installed (`pip install pandas matplotlib`).
3. Run all cells sequentially (`Cell 1` to `Cell 5`).
4. Use the interactive menu (`1`–`8`) to manage tasks, view Pandas analytics/charts (`6`), run validation tests (`7`), and exit (`8`).

---

## Phase 4: Testing & Exception Handling

| Test Case | Input Tested | Expected Behavior | Result |
| :--- | :--- | :--- | :--- |
| **Empty Title** | `"   "` | Raises `ValueError` and rejects blank input | Pass |
| **Invalid Category** | `"Gaming"` | Rejects category and lists allowed options | Pass |
| **Malformed Date** | `"12-07-2026"` | Rejects format and enforces `YYYY-MM-DD` | Pass |
| **Negative Hours** | `-3.5` | Rejects negative hour values | Pass |
| **Zero Hours (Boundary)** | `0` | Rejects `<= 0` estimated hours | Pass |
| **Max Hours (Boundary)** | `150` | Rejects values exceeding `100` hours | Pass |
| **Non-Numeric Input** | `"abc"` | Catches conversion error safely | Pass |
| **Valid Minimum Boundary** | `0.01` | Accepts positive decimal hours | Pass |

---

## Phase 5: Productivity Insights & Conclusion

- **Completion Rate Monitoring:** Tracks completed vs. pending tasks (`80.00%` completion rate on sample data) to highlight pending priorities.
- **Time Estimation Accuracy:** Compares estimated hours against actual hours spent across categories (`Academic`, `Project`, `Health`) to identify where tasks take longer than planned.
- **Visual Insights (`productivity_charts.png`):** Combines a completion status pie chart, category task count bar chart, estimated vs. actual hours comparison chart, and daily completion trend line chart in one unified dashboard.
