This project implements a multi-faceted approach, combining statistical analysis (ANOVA) and Deep Learning (BiLSTM with Attention), to quantify and predict how immediate and lagged feedback influences a student's affective states (Engagement, Confusion) and EEG patterns over time.
## 📊 Dataset
The dataset is hosted externally to keep the repository lightweight.  
📥 **Download here:**  
https://springernature.figshare.com/articles/dataset/A_multisensor_dataset_of_south_asian_post-graduate_students_working_on_mental_rotation_tasks/28120670?file=51439640

**and results, subset of the data that is preprocessed dataset 
📥 **Download here:**  
https://drive.google.com/drive/folders/1XHD71HCfjFyNmkafdQiEZc5nunLskYaE?usp=sharing

The core goal is to weigh the temporal influence of past feedback events to better understand the dynamics of student-system interaction.
📝 Notebook Descriptions
1. 01_preprocessing_time_series.ipynb
Objective: Transform raw, multimodal data (EEG, Affective, Feedback/Trial Log) into a unified, trial-by-trial, feature-rich dataset ready for time-series analysis.

Data Aggregation: Merges data from PSY.csv, TIVA.csv, and EEG.csv by aligning timestamps and participant IDs.

Feature Extraction: Calculates aggregate EEG band power (Delta, Theta, Alpha, Beta, Gamma) per trial for multiple channels.

Output: Generates a single CSV file, preprocessed_features.csv, where each row represents a unique trial, containing all features, affective scores, and the feedback given.

2. 02_anova_analysis.ipynb
Objective: Statistically validate the immediate effect of different feedback categories on affective states and EEG patterns.

Methodology: Performs a One-Way Analysis of Variance (ANOVA) using Ordinary Least Squares (OLS) on the preprocessed data.

Hypothesis Testing: Tests the null hypothesis that the mean affective/EEG scores are the same across all Feedback categories (CORRECT, INCORRECT, etc.).

Interpretability: Identifies which variables are statistically significantly affected by feedback (p < 0.05).

Output: anova_results.csv and box plots visualizing the mean difference in Confusion and Engagement by feedback type.

3. 03_time_series_modeling.ipynb
Objective: Prepare data for sequential modeling, train a baseline linear model, and train the advanced BiLSTM Attention model to predict affective state (confusion).

Time-Series Preparation:

Imputation & Scaling: Handles any remaining missing values (NaNs) via mean imputation and scales all features using StandardScaler.

Sequence Creation: Creates sequential input samples (X_t), where each sample is a sequence of the previous N=5 trials, with the target (Y_t) being the confusion score of the current trial.

Model Training:

Baseline Model: Trains a Linear Regression model (simple, flattened input).

Deep Learning Model: Trains a BiLSTM with Attention layer. The attention mechanism is crucial for learning the relative importance of each of the 5 past trials in predicting the current state.

Output: Saved trained models: linear_model.pkl and attention_model.pt.

4. 04_analysis_and_visualization.ipynb
Objective: Evaluate model performance, provide deep interpretability on the temporal effects of feedback, and visualize long-term trends.

Model Evaluation: Compares the performance of the Linear Regression baseline and the BiLSTM Attention model using standard regression metrics: MAE, RMSE, and R2.

Attention Interpretability (Key Insight):

Extracts and visualizes the average attention weights assigned by the model to each past time step (Trial T-5, T-4, ..., T-1).

This plot directly answers the question: Which past trial's features are most predictive of the current affective state?

Sustained Effects Visualization: Plots the average Confusion score over normalized Trial Blocks (early to late session), separated by the type of feedback received. This visually demonstrates the sustained, long-term impact of different feedback types.
