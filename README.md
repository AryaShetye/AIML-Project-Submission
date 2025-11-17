# AIML-Project-Submission

# Student Stress Predictor & Wellness Analytics System

An end‑to‑end AI‑enabled system that:

- Predicts each student’s **stress type** (`Distress`, `Eustress`, `No Stress`) from a detailed survey.
- Groups students into **data‑driven clusters** based on academic, social, and environmental stressors.
- Provides:
  - A **Student Dashboard** with personalized wellness insights and tips.
  - An **Admin Analytics Hub** with global KPIs, cluster deep‑dive, and a Student Explorer showing **all 846 records** (original dataset + new registrations).
- Includes a **model evaluation pipeline** to compute and visualize performance metrics for all core models.

---

## 1. Features (Gist of the Project)

### Student Side

- Simple login (ID selection, no password).
- Shows:
  - Predicted stress type.
  - Primary stress cluster (Cluster 0/1/2).
  - Top 5 personal stressors (1–5 scale) with a “Wellness Journey” bar chart.
  - Personalized tips and one weekly action recommendation.
- Ensures privacy messaging (“results not shared with professors”).

### Admin Side

Accessible as **“Admin Analytics Hub”**:

1. **Global Overview**
   - Total students, total stressed, overall stress rate.
   - Donut chart of `Distress / Eustress / No Stress`.
   - Bar chart of **top stressors** (survey questions with highest 4/5 scores among stressed students).

2. **Cluster Deep Dive**
   - Cards for `Cluster 0`, `Cluster 1`, `Cluster 2`:
     - Radar chart of Academic / Social / Environmental scores.
     - Textual profiles (dominant dimension or mixed patterns).
   - Stacked bar chart showing stress‑type distribution per cluster.

3. **Student Explorer & Action Tool**
   - Tabs:
     - **All Students** (all 846 records, IDs 1..846).
     - **New Registrations** (newly ingested students with timestamps).
   - Filters by stress type and cluster.
   - CSV export.
   - “View Profile” modal for each student with cluster‑based tips.

### ML & Evaluation

- **Logistic Regression** classifier on 24 survey features.
- **K‑Means** clustering on 3 engineered features:
  - `academic_score`, `social_score`, `environmental_score`.
- `backend/src/model_evaluation.py`:
  - Computes accuracy, per‑class metrics, confusion matrix, ROC curves for Logistic Regression.
  - Computes silhouette, Calinski–Harabasz, Davies–Bouldin, and cluster distributions for K‑Means.
  - Saves all metrics as JSON and plots under `backend/results/model_eval/`.

---

## 2. Tech Stack

- **Backend:** Python 3, Flask, Flask‑CORS, scikit‑learn, pandas, NumPy
- **Frontend (Admin/Student Dashboards):**
  - HTML5, CSS, TailwindCSS
  - JavaScript + vanilla DOM/Chart.js
  - Vite dev server for the integrated admin front‑end
- **ML Models:** Logistic Regression, K‑Means
- **Visualization:** Matplotlib (backend plots), Chart.js (frontend charts)

---

## 3. Prerequisites

•  Python 3.x (same environment you used to run model_evaluation.py)
•  Node.js + npm
•  Recommended: create and use a virtual environment for Python.

---

## 4. Backend Setup & Run

4.1 Install Python Dependencies

From the backend folder:

cd "C:\Users\aryas\OneDrive\Desktop\AIML Hackathon Practical\Copy_StressPredictor\Copy_StressPredictor\AIML-Hackathon-main\backend"

(optional) create venv
python -m venv .venv
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt  # if file is populated
OR manually install key libs:
pip install flask flask-cors scikit-learn pandas numpy matplotlib

> Note: The models were trained with scikit‑learn ≈1.7.x; you currently run 1.6.x.  
> This raises warnings but the evaluation and API still work.

4.2 Start the Flask Backend

Use src/api.py (this registers the admin routes and core endpoints):

cd "C:\Users\aryas\OneDrive\Desktop\AIML Hackathon Practical\Copy_StressPredictor\Copy_StressPredictor\AIML-Hackathon-main\backend\src"

python api.py

You should see logs like:

•  master_results.csv loaded successfully (846 rows).
•  [OK] Registered admin analytics blueprint at /api/admin
•  Starting Flask server at http://127.0.0.1:5000

Check a few URLs in your browser:

•  http://localhost:5000/ → backend health message
•  http://localhost:5000/api/admin/overview → JSON overview
•  http://localhost:5000/api/admin/students → all students JSON
•  http://localhost:5000/api/admin/clusters → clusters JSON

---

## 5. Frontend Setup & Run

From the frontend folder:

cd "C:\Users\aryas\OneDrive\Desktop\AIML Hackathon Practical\Copy_StressPredictor\Copy_StressPredictor\AIML-Hackathon-main\frontend"

npm install
npm run dev

Vite will print a local dev URL, typically something like:

Local:   http://localhost:5173/

Open that URL in your browser.

5.1 Using the Dashboard

•  The landing page shows the login card:
◦  “Login as Admin” → opens Admin Analytics Hub.
◦  “Login as Student” + dropdown → chooses a student ID and opens the Student Dashboard.
•  Admin navigation bar:
◦  Global Overview → stress distribution & top stressors.
◦  Cluster Deep Dive → cluster profiles & stress distribution per cluster.
◦  Student Explorer → full table of 846 entries + New Registrations.

---

## 6. Running Model Evaluation

To generate all model performance plots and metric JSONs:

cd "C:\Users\aryas\OneDrive\Desktop\AIML Hackathon Practical\Copy_StressPredictor\Copy_StressPredictor\AIML-Hackathon-main\backend\src"

python model_evaluation.py

This will:

•  Load backend/data/Stress_Dataset.csv.
•  Evaluate:
◦  Logistic Regression in the 24‑feature space.
◦  K‑Means on the 3-feature academic/social/environmental space.

You can embed these plots and metrics into your final report or presentation.

---

## 7. Typical Workflow

1. Initial Setup
◦  Ensure datasets and model files are in backend/data and backend/models.
◦  Install Python + Node dependencies.
2. Start Backend
◦  Run python api.py from backend/src.
3. Start Frontend
◦  Run npm run dev from frontend.
4. Use the Application
◦  As Admin: explore Global Overview, Cluster Deep Dive, and Student Explorer.
◦  As Student: log in, answer or reuse survey results, view personalized tips and stressor charts.
5. Evaluate Models
◦  Run model_evaluation.py to regenerate metrics and plots after any retraining.

---

## 8. Notes / Troubleshooting

•  If you see warnings like InconsistentVersionWarning from scikit‑learn, they are about version differences between training and runtime. The current script handles them and still runs.
•  If any /api/admin/* endpoint returns 404, confirm:
◦  You are running api.py (not app.py).
◦  The import from .routes.admin_routes import admin_bp is present and the blueprint is registered.
•  If the Student Explorer shows only 2 rows, check the browser console for messages like “using FALLBACK students”. That means the frontend couldn’t reach the backend; ensure python api.py is running and reachable at http://localhost:5000.

---

## 9. Extending the Project

•  Add new ML models (e.g., Random Forest) and plug them into model_evaluation.py.
•  Implement a real /api/admin/apriori with association-rule mining for co‑occurring stressors.
•  Replace CSV storage with a database (PostgreSQL, MongoDB).
•  Add authentication and fine‑grained access control for real deployments.
