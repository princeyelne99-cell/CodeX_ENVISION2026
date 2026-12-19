# CodeX_ENVISION2026
Airport Wildlife Intelligence
Predicting Aircraft--Wildlife Collision Risks Using Data Science and Machine Learning
Project Overview
Airport Wildlife Intelligence is a data-driven project developed as part
of ENVISION 2026 Datathon -- Problem Statement 08 (PS08).

Wildlife strikes are a concern for aviation safety, particularly during
aircraft takeoff and landing. Birds and other wildlife can collide with
aircraft, potentially causing damage, flight disruptions and safety
risks.

This project analyses historical wildlife strike records to identify
patterns involving airports, wildlife species, seasons, flight phases
and reported damage. It also aims to develop machine learning models
that can support the analysis of historical incident patterns.
Project Objectives
- Analyse historical aircraft--wildlife strike records.
- Identify airports with higher reported wildlife-strike frequencies.
- Study yearly and seasonal incident patterns.
- Identify commonly involved wildlife species.
- Analyse reported damage levels and aircraft flight phases.
- Prepare suitable features for machine learning.
- Train and compare appropriate machine learning models.
- Present findings through an interactive dashboard.
Project Structure
Airport_Wildlife_Intelligence/
│
├── 01_Raw_Dataset/
│   └── FAA_Datasets.csv
│
├── 02_Cleaned_Dataset/
│
├── 03_EDA/
│
├── 04_Model_Preparation/
│   ├── 11_features_selections.py
│   ├── 12_train_test_split.py
│   ├── 13_categorical_encoding.py
│   ├── 14_class_imbalance.py
│   ├── 15_train_model.py
│   ├── 16_model_evaluation.py
│   └── 17_model_comparison.py
│
├── 05_Visualizations/
│
├── 06_Dashboard/
│
├── README.md
├── requirements.txt
└── PS08_Airport_Wildlife.ipynb
Note: This is the intended project structure. Keep only files and
folders that are actually present in the submitted repository, and
update filenames if they change.
Dataset Description
The project uses historical records from the Federal Aviation
Administration (FAA) National Wildlife Strike Database.

Depending on availability in the supplied dataset, fields may include:
- Incident date and year
- Airport name and identifier
- Wildlife species
- Phase of flight
- Time of day
- Number of wildlife struck
- Aircraft height and speed
- Reported damage information
- Repair costs
The dataset is used for data inspection, cleaning, exploratory analysis,
feature preparation and modelling.
Project Workflow
1. Data Inspection
- Load the original dataset.
- Examine its rows, columns and data types.
- Understand the available fields.
2. Data Cleaning
- Identify missing values.
- Detect exact duplicate records.
- Validate dates and numerical fields.
- Review inconsistent or invalid values.
- Document cleaning decisions.
3. Exploratory Data Analysis (EDA)
- Analyse reported incidents by year and season.
- Identify airports with the highest recorded incident counts.
- Study wildlife species distributions.
- Explore reported damage patterns.
- Examine incidents by phase of flight and time of day.
4. Data Visualization
- Create time-based and categorical charts.
- Visualize airport-wise reported incident frequency.
- Compare species and damage categories.
- Present key findings clearly.
5. Model Preparation
- Select relevant features.
- Split data into training and testing sets.
- Handle missing values.
- Encode categorical variables.
- Examine and address class imbalance where appropriate.
6. Machine Learning
- Train suitable baseline and classification models.
- Evaluate model performance with appropriate metrics.
- Compare model results.
- Document the selected prediction target and limitations.
7. Dashboard Development
- Present historical wildlife-strike patterns.
- Display key visualizations.
- Show model outputs and evaluation results.
- Provide filters for exploring the available data.
Technologies
  Technology       Purpose
  Python           Programming
Pandas           Data manipulation
NumPy            Numerical operations
Matplotlib       Data visualization
Seaborn          Statistical visualization
Scikit-learn     Machine learning
Plotly           Interactive charts
Streamlit        Dashboard development
VS Code          Development environment
Git and GitHub   Version control and project submission
Expected Outcomes
- Analysis of historical wildlife-strike patterns.
- Insights into reported incidents by airport, species and season.
- Analysis of factors associated with reported aircraft damage, if
  selected as the prediction target.
- A trained and evaluated machine learning model.
- An interactive Airport Wildlife Intelligence dashboard.
- Evidence-based insights that may support wildlife monitoring and
  prevention planning.
Limitations
- Wildlife-strike reporting may be incomplete and reporting practices
  may vary.
- Historical incident counts do not directly measure the probability
  of a collision.
- A model trained only on reported strike records cannot reliably
  estimate collision probability for all flights or airport-time
  periods without suitable exposure data, including aircraft movement
  counts and periods with no reported strikes.
- Model performance depends on data quality, feature availability and
  the chosen prediction target.
- Model outputs are intended for analysis and decision support, not as
  a replacement for aviation safety procedures.
Project Information
- Event: ENVISION 2026 Datathon
- Problem Statement: PS08 -- Airport Wildlife Intelligence
- Domain: Data Science, Machine Learning and Data Visualization
- Project Type: Team Project
Conclusion
Airport Wildlife Intelligence aims to turn historical wildlife-strike
records into useful insights through data science, machine learning and
visualization. By combining data cleaning, exploratory analysis,
predictive modelling and an interactive dashboard, the project seeks to
improve understanding of reported wildlife-strike patterns and support
data-informed aviation wildlife monitoring.
