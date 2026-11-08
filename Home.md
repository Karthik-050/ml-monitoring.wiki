Welcome to the ml-monitoring wiki!
# ML-Based Exam Monitoring and Plagiarism Detection

This project is a prototype system for online programming exams. It runs submitted Python code, records selected browser activity, compares submissions for code similarity, and displays submission reports for faculty review.

**Monitoring results are indicators for review. They are not proof of cheating.**

## Project overview

The application combines:

- **Exam interface:** A browser-based programming question and code editor.
- **Activity tracking:** Records paste activity, typing time, typing speed, and page visibility changes.
- **Code execution:** Runs submitted Python code against the expected output for the current sample problem.
- **Behavior analysis:** Applies an Isolation Forest model to behavior features.
- **Code similarity:** Compares submissions using TF-IDF and cosine similarity.
- **Submission records:** Stores submission and risk information in MongoDB.
- **Faculty reports:** Shows student submission counts, risk levels, and submission history.

## Technology

- Python and Flask
- MongoDB and PyMongo
- scikit-learn, pandas, NumPy, and joblib
- JavaScript, HTML, and CSS

## Repository layout

```text
.
├── app.py
├── compile/
│   └── compile.py
├── data/
│   └── student_behavior_dataset.csv
├── db/
│   └── db.py
├── models/
│   ├── isolation_model.pkl
│   ├── student_behavior_dataset.csv
│   └── train_model.py
├── routes/
│   ├── auth.py
│   ├── logs.py
│   └── report.py
├── templates/
│   ├── dashboard.html
│   └── exam.html
├── utils/
│   └── similarity.py
├── student_behavior_dataset.csv
└── train2.py
```

## Setup

### Requirements

- Python installed and available as `python`
- MongoDB running locally at `mongodb://localhost:27017/`
- The model file `models/isolation_model.pkl`

Install the Python dependencies:

```bash
pip install Flask pymongo scikit-learn pandas joblib numpy PyJWT
```

### Start the application

Run this from the repository root:

```bash
python app.py
```

Open these pages:

- Exam: `http://127.0.0.1:5000/exam`
- Faculty dashboard: `http://127.0.0.1:5000/dashboard`

## API routes

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/run` | Runs submitted Python code and sends the submission to the monitoring logic. |
| `POST` | `/api/logs` | Processes and stores a submission. |
| `POST` | `/api/admin/login` | Checks the demo admin credentials and returns a JWT. |
| `GET` | `/api/report/all` | Returns submission totals and a student-level summary. |
| `GET` | `/api/report/student/<student_id>` | Returns a student’s submission history. |

### Example `/api/run` request

```json
{
  "student_id": 101,
  "problem_id": 1,
  "code": "print('1 2 3 5 8')",
  "paste_events": 0,
  "paste_length": 0,
  "typing_time": 30,
  "avg_typing_speed": 2.1,
  "tab_switches": 0
}
```

The current runner checks output against a fixed expected string for the sample Bubble Sort problem:

```text
1 2 3 5 8
```

## Machine learning

The training script `models/train_model.py` uses Isolation Forest with these six input features:

- `typing_time`
- `paste_events`
- `paste_length`
- `avg_typing_speed`
- `tab_switches`
- `time_to_code_ratio`

The model is saved to `models/isolation_model.pkl`. Isolation Forest returns `1` for an inlier and `-1` for an anomaly.

The model inference code currently supplies a different number and order of features than the training script. Therefore, the prediction path needs correction and verification before its results should be relied on.

The behavior dataset appears to be generated for development. Performance on synthetic data does not demonstrate real-world detection accuracy.

## Code similarity

`utils/similarity.py` removes whitespace and compares code using TF-IDF and cosine similarity. The logging route compares a submission against previously stored submissions.

This is a basic text-based approach. It does not compare abstract syntax trees, and similar scores should be reviewed in context.

## Current limitations

- Some activity metrics collected by the exam page are not passed through to the monitoring logic.
- The compile route fills several behavior features with zero.
- Training and inference features need to be aligned.
- Code execution uses a fixed expected output for one problem.
- MongoDB must be running for submission storage.
- The report routes do not enforce authentication in the current implementation.
- Demo credentials and the JWT secret are hardcoded.
- Running submitted Python code with `subprocess` is unsafe for an untrusted public service. Use an isolated execution environment before deployment.

## Responsible use

Inform students what activity is recorded and how the information is used. Pasting, fast typing, and switching tabs may have legitimate explanations. Use the system’s results as evidence for human review, not as an automatic finding of misconduct.

## Development status

The repository contains prototype implementations of the exam page, Flask routes, MongoDB storage, Isolation Forest training, text similarity, and faculty reporting. Verify the complete end-to-end flow and model behavior before using it for real examinations.