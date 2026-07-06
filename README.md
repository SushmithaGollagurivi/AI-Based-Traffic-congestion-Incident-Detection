# AI-Based Traffic Congestion & Incident Detection

## Project Overview
This capstone project builds an end-to-end machine learning pipeline to detect traffic congestion and incident conditions using tile-level traffic features derived from aerial imagery.

The workflow covers data understanding, exploratory analysis, classification, model evaluation, feature interpretation, spatial-risk visualization, traffic-system recommendations, limitations, and future improvements.

## Problem Statement
Traffic congestion and road incidents can reduce mobility and delay emergency response. This project explores whether engineered traffic-flow and aerial-image-derived features can classify road-segment tiles as normal traffic or congestion/incident conditions.

## Objectives
- Understand traffic-flow indicators derived from aerial imagery
- Train machine learning classification models
- Evaluate performance with Accuracy, Precision, Recall, F1-score, Confusion Matrix, ROC Curve, and ROC-AUC
- Interpret important predictive features
- Demonstrate spatial risk visualization
- Propose traffic-management and emergency-response actions

## Dataset
The uploaded dataset contains **4,000 rows and 11 columns**:
- 10 input features
- 1 target column: `label`

### Features
| Feature | Interpretation |
|---|---|
| `vehicle_density` | Concentration of vehicles |
| `avg_vehicle_speed` | Average vehicle speed |
| `speed_std` | Variability in vehicle speeds |
| `lane_occupancy` | Proportion of lane area occupied |
| `queue_length` | Estimated queue length |
| `edge_density` | Image-derived structural complexity |
| `optical_flow_mag` | Magnitude of apparent motion |
| `shadow_fraction` | Fraction affected by shadows/illumination |
| `time_of_day_norm` | Normalized time-of-day value |
| `road_width_norm` | Normalized road-width value |
| `label` | 0 = normal; 1 = congestion/incident condition |

## Project Workflow
1. Load and inspect data
2. Check missing values and duplicates
3. Perform exploratory data analysis
4. Split features and target
5. Create stratified train/test sets
6. Scale features for Logistic Regression
7. Train Logistic Regression
8. Train Random Forest
9. Compare classification metrics
10. Plot confusion matrices
11. Plot ROC curves and calculate ROC-AUC
12. Analyze Random Forest feature importance
13. Demonstrate spatial risk visualization
14. Interpret results for traffic management
15. Discuss limitations and future improvements

## Machine Learning Models
### Logistic Regression
Used as an interpretable linear classification baseline. Input features are standardized using `StandardScaler`.

### Random Forest
Used to capture nonlinear relationships and estimate feature importance.

## Evaluation Metrics
The notebook evaluates:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve
- ROC-AUC

> Exact results are generated when the notebook is run. This avoids publishing inconsistent metrics from different experimental runs.

## Spatial Visualization
**Important:** the provided dataset does not include real latitude/longitude or tile-coordinate columns.

Therefore, the notebook creates a **demonstration-only synthetic 2D grid** of predicted congestion probabilities. It is not presented as a real geographic traffic map. With real coordinates, predictions could be aggregated by location to create operational hotspot maps.

## Traffic Management Interpretation
Potential actions include:
- Continue routine monitoring for low-risk areas
- Adjust signal timing and provide route guidance for moderate risk
- Alert traffic-control teams and verify incidents for high risk
- Prepare diversions or emergency response when required
- Review repeated hotspots for long-term infrastructure improvements

## Limitations
- Uses engineered features rather than raw aerial images
- No real geographic coordinates are provided
- Generalization across cities, weather, roads, and camera setups requires validation
- Binary labels do not identify specific incident types
- Real deployment requires temporal testing, drift monitoring, and latency evaluation

## Future Improvements
- Add real GPS/tile coordinates
- Add temporal sequence modeling
- Validate across multiple locations and environmental conditions
- Tune models with cross-validation
- Calibrate risk probabilities
- Separate congestion from specific incident categories
- Build a live monitoring dashboard

## Repository Structure
```text
AI-Traffic-Congestion-Detection/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── Traffic_Congestion.xlsx
├── notebooks/
│   └── Traffic_Congestion_Analysis.ipynb
├── reports/
│   └── Capstone_Project_Description.pdf
└── images/
```

## How to Run
1. Clone or download this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open:
   ```text
   notebooks/Traffic_Congestion_Analysis.ipynb
   ```
4. Run all cells in order.

The notebook supports execution from either the repository root or the `notebooks/` directory.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Author
**Sushmitha Gollagurivi**

AI/ML Learner | Machine Learning Project Portfolio
