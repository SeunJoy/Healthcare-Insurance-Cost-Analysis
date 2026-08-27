# ![CI logo](https://codeinstitute.s3.amazonaws.com/fullstack/ci_logo_small.png)

## Project 1 Healthcare Insurance Cost

This project explores how personal and geographic factors (such as age, gender, BMI, children, smoking status, and region) influence insurance costs. The aim is to examine patterns and relationships in the data to better understand what drives variations in healthcare charges, using visual exploration and summary insights to explain the findings.

## Dataset Content
* The dataset contains information about people's age, gender, body mass index (BMI), number of children, smoking status, and region within the United States in relation to the medical insurance charges they were charged.

## Business Requirements
* To understand how different geographical, personal and lifestyle factors affect healthcare insurance costs in the United States, in order to improve cost estimation, support pricing strategies and identify areas of customer risk.

## Hypothesis and how to validate
**Hypotheses:**
* People who smoke are likely to have higher medical healthcare insurance charges than those who don’t.
* Higher BMI may also be linked to increased medical healthcare insurance charges.
* Medical healthcare insurance charges increase with age.
* Geographic region may influence medical healthcare insurance charges.
* Number of children might affect medical healthcare insurance charges.
* Sex may influence medical healthcare insurance charges.

I will use visualisations like scatter plots, boxplots, bar charts, and heatmaps to compare charges across different groups (for example smokers vs non-smokers, BMI levels, age ranges, and regions) to test the above hypotheses.

## Project Plan
* **Data Collection and Setup**: The dataset was loaded directly into the analysis pipeline via Pandas (`insurance.csv`).
* **Initial Data Review and Cleaning**: The data was reviewed for duplicates, missing values, and column data types. Missing values were checked and duplicates removed before analysis began.
* **Exploratory Data Analysis and Visualisation**: Visualisation techniques (scatter plots, boxplots, bar charts, heatmaps, and faceted relplots) were used to explore the data. Chart types were selected based on what best suited the variables being compared and the hypotheses being tested.

## The Rationale to Map the Business Requirements to the Data Visualisations
The aim of this project was to understand how different factors influence healthcare insurance charges in the United States. Visualisation was the primary tool used to explore patterns, compare groups, and test hypotheses:

- **Are smokers charged more than non-smokers?**
  - *Visualisations used:* Scatter plots (Age vs Charges hue-coded by smoker status).
  - *Rationale:* Scatter plots clearly demonstrate the distinct separation in charge tiers between smokers and non-smokers across age ranges.

- **Does BMI affect medical insurance charges?**
  - *Visualisations used:* Scatter plots (BMI vs Charges hue-coded by gender) and correlation heatmaps.
  - *Rationale:* Scatter plots highlight the continuous trend between BMI and overall healthcare costs, showing how higher BMI correlates with increased charges.

- **Do charges increase with age?**
  - *Visualisations used:* Scatter plots and correlation heatmaps.
  - *Rationale:* Displaying continuous age against charges reveals a steady upward baseline cost trajectory as policyholders grow older.

- **Does region influence charges?**
  - *Visualisations used:* Bar charts (mean charges by region) and faceted categorical relplots (`sns.relplot`).
  - *Rationale:* Comparing average regional charges shows subtle geographical differences, while faceted plots confirm whether demographic drivers behave consistently across regions.

- **Do other demographic factors (like sex and number of children) affect charges?**
  - *Visualisations used:* Scatter plots and correlation matrix heatmaps.
  - *Rationale:* Correlation matrices and multi-variable scatter plots show very low correlation scores for gender and number of children, indicating they are weak primary predictors.

## Analysis Techniques Used
Exploratory Data Analysis (EDA) was the primary method for identifying relationships within the dataset.

**Methods used:**
- **Scatter plots:** Used for exploring continuous variables like age and BMI in relation to charges.
- **Bar charts:** Used for aggregated categorical comparisons, such as mean charges per geographic region.
- **Correlation Matrix (Heatmap):** Used to compute and visualize linear relationships between numerical attributes and insurance costs.
- **Faceted Relplots:** Used to break down multi-variable interactions across distinct regional subplots.

## Limitations and Alternative Approaches
- Variables such as geographic region, number of children, and gender showed minimal direct impact on overall charges, limiting their standalone explanatory value.
- Without predictive model fitting or feature transformation, insights rely strictly on observational trends and descriptive statistical summaries.

## Use of Generative AI Tools
- **Gemini / ChatGPT:** Used to structure the exploratory code pipeline, assist with markdown formatting, and streamline visualization layouts.
- **VS Code Copilot:** Used to troubleshoot syntax and accelerate line-by-line coding in Jupyter Notebooks.

## Ethical and Legal Considerations
The dataset used in this project is sourced publicly and intended for educational analysis. It does not contain personally identifiable information (PII). 

However, because the dataset covers health indicators (BMI, smoking habit, age), applying these insights in real-world settings requires caution to avoid discriminatory pricing or biased insurance underwriting practices.

## Dashboard Design
- The project is implemented directly within Jupyter Notebooks (`.ipynb`) in VS Code rather than a standalone dashboard web app. The notebook is structured sequentially with markdown documentation explaining each visual output to serve technical and non-technical stakeholders alike.

## Development Roadmap
- **Challenges Faced:**
  - Choosing the most effective visualization types for complex multi-variable interactions.
  - Managing dependencies across Pandas, Matplotlib, and Seaborn.
  - Ensuring clean layout formatting for multi-panel subplot grids in VS Code.
- **Strategies Used:**
  - Leveraging Seaborn's structured themes and color palettes for visual clarity.
  - Iteratively executing notebook cells in VS Code to inspect outputs.
- **Next Steps:**
  - Build confidence in advanced statistical hypothesis testing.
  - Explore interactive dashboard frameworks (e.g., Streamlit).

## Conclusion
Through visual and descriptive data analysis of the healthcare insurance dataset, key insights emerged:
- **Smoking status** is the primary driver of medical insurance charges, causing substantial cost increases regardless of age.
- **BMI and age** both exhibit strong positive correlations with insurance costs.
- **Region, gender, and number of children** show minor to negligible direct impacts on overall insurance costs.

The project successfully mapped the dataset to the core business requirements using exploratory visualization techniques in Python.

## Main Data Analysis Libraries
* **Pandas** - Data manipulation, extraction, and aggregation
* **NumPy** - Numerical operations
* **Matplotlib** - Core plotting framework
* **Seaborn** - Statistical and faceted data visualizations

## Credits & Acknowledgements
* Course LMS materials for workflow inspiration and guidance.
* Generative AI assistants (ChatGPT, Gemini) for code debugging and markdown structuring support.
* A big thanks to Rory for being helpful.