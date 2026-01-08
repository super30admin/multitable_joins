# ML Coding — Multi-Table Log Joins (FAANG-Level)

**Goal:** Practice feature creation from multi-table event logs (the most common real ML data task). You’ll build leakage-safe aggregate features using correct joins and time windows.

**Outcome:** Students can:
- design correct join keys and windows,
- avoid label leakage via time-aware filtering,
- compute aggregation features efficiently in pandas,
- reason about complexity and correctness.

---

# How to Start

1. **Fork** this repository.  
2. Open `joins_student_lab.ipynb` in **Google Colab**.  
3. Complete all **TODO** sections.  
4. **Restart runtime → Run All** cells.  
5. Push changes and submit a **Pull Request**.  

⚠️ **Do NOT edit notebooks directly on GitHub.**

---

## Lab Rules (FAANG Style)

- ✅ All features must be computed using only data available *before* prediction time
- ✅ Prefer vectorized groupby/merge (avoid Python loops)
- ✅ Validate with `check()` functions on small synthetic cases
- ✅ Explain the join cardinality (1:1, 1:N, N:N) before writing code

---

# Dataset

Synthetic, generated in-notebook:
- `users` table
- `sessions` table
- `events` table (clickstream)
- `labels` table with `churn_30d` defined at an anchor date

This keeps the lab runnable while teaching production patterns.

---

## Section 1 — Generate tables + understand schema

### Task 1.1: Inspect keys and cardinalities

**Checkpoint Questions:**

- What happens if you accidentally do an N:N join?

---

## Section 2 — Leakage-safe windowed aggregations

### Task 2.1: Build features in the last 7/30 days

Examples:
- sessions_count_7d
- events_count_30d
- distinct_pages_30d

**FAANG Gotcha:**

- If you compute aggregates using all time, you leak the future.

---

## Section 3 — Join features back to label table

### Task 3.1: Create the final training matrix

---

## Section 4 — Sanity modeling

### Task 4.1: Train a quick baseline

- LogisticRegression on engineered features

---

## Submission Expectations

- Correct features (time-windowed, leakage-safe)
- Clear explanation of join cardinalities
- Baseline model metrics (even if modest)

---

## FAANG Interview Evaluation Rubric

| Skill                              | Evaluated |
|-----------------------------------|-----------|
| Join correctness / cardinality      | ✅        |
| Leakage avoidance (time windows)    | ✅        |
| Vectorized feature computation      | ✅        |
| Validation with checks              | ✅        |
| Clear reasoning                     | ✅        |

---

## Stretch Problems (Optional)

- Add rolling features per user (weekly trend)
- Add session-level features then aggregate to user
- Discuss how you’d do this in SQL (Postgres)
