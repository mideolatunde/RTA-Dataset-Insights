#  Road Traffic Accident Analysis for Insight Generation

## &#128279; Project Overview
**Road traffic accidents (RTAs)** significantly impact public safety, infrastructure planning, and emergency 
response strategies. This project aims to analyze historical accident data to uncover patterns, trends, and 
contributing factors. The insights derived will assist policymakers, traffic authorities, and road users in 
making informed decisions to improve road safety.  

## &#128279; Authors
* Ayomide Olatunde

## &#128279; Table of Contents
* [Authors](#-authors)
* [Table of Contents](#-table-of-contents)
* [Project Objectives](#-project-objectives)
* [Dataset Description](#-dataset-description)
* [Tools & Technologies Used](#-tools--technologies-used)
* [Data Cleaning](#-data-cleaning)
* [Analysis Questions](#-analysis-questions)
* [Key Insights](#-key-insights)
* [Visualizations](#-visualizations)
* [Learning Outcomes](#-learning-outcomes)
* [How to Run the project](#-how-to-run-the-project)
* [Repository Structure](#-repository-structure)
* [License](#-license)
* [Contact](#-contact)

## &#127919; Project Objectives
1. Performed structured data cleaning and preprocessing.
2. Conducted extensive EDA on the Road Traffic Accident Project.
3. Analyzed, investigated and examined the relationship between different fields in the dataset & their impact on accident severity.
4. Created multiple visualisation.
5. Derived insights.

### &#128194; Dataset Description
**Source**: RTA Dataset_with_DD.xlsx
**Timeframe**: not specified
**Records**: 12316 entries
**Columns**: 32 before cleaning, 28 after cleaning

The dataset contains the following information before cleaning:
- **Driver's Information**: Age_band_of_driver, Sex_of_driver, Educational_level, Vehicle_driver_relation, Driving_experience,  Accident_severity
- **Time & Day Information**: Time, Day_of_week
- **Environmental Information**: Road_surface_type, Road_surface_conditions, Light_conditions, Weather_conditions, Road_allignment
- **Casualty Information**: Casualty_class, Sex_of_casualty, Age_band_of_casualty, Work_of_casuality, Fitness_of_casuality, Casualty_severity,
- **Vehicle Information**: Type_of_vehicle, Owner_of_vehicle, Defect_of_vehicle, Service_year_of_vehicle, Number_of_vehicles_involved, Vehicle_movement
- **Others**: Pedestrian_movement, Number_of_casualties, Area_accident_occured, Lanes_or_Medians, Road_allignment, Type_of_collision, Types_of_Junction, 

## &#128736; Tools & Technologies Used

#### **Programming Language** : `Python 3.10+` 

#### Libraries
- `pandas` – Data manipulation & cleaning

- `numpy` - Numerical analysis

- `matplotlib & seaborn` – Data Visualization

#### Environment
- `Jupyter Notebook` - Interactive analysis & documentation

- `github`

- `openpyxl` - to allow loading of Excel file


## &#129529; Data Cleaning & Preprocessing

The following steps were performed before analysis:

* Remove redundant & missing values (Records & Fields)

* Ensured correct data types

* Handled duplicate records (No duplicate records were found in the dataset.)

* Prepared data for visualization-ready analysis

## 📈 Exploratory Data Analysis



### Accident Frequency Analysis
- Examined accident distribution over time (day, month, year) to identify high-risk periods.

### Demographic Insights 
- Analyze the relationship between driver characteristics (age, experience, gender, educational level) and accident occurrences.

### Environmental Factors
- Investigate the impact of weather, road surface conditions, road surface types and lightning on accident severity.

### Accident Severity Analysis
- Categorize accidents by severity levels (slight, serious, fatal).

### Common Causes of Accidents
- Determine primary factors leading to road accidents (Types of Collisions, types of junction, area of occurrence, types of vehicle).

### Correlation Analysis
-  Identify relationships between drivers age band and accident severity, with age band casuality and severity.


## 🔍 Key Insights

###  Accidents OverTime
- **Total Number of accidents**: 12,316 
- **Total Number of casualties**: 19,067 casualties
- **Total Number of vehicles involved**: 25,133 vehicles

### Peak accident periods
- **Most Frequent Accident Time**: 17:00
- **Most Frequent Day**: Friday

### Demographic insights
- **Highest Gender Involvement**: Male (11437, 92.86%), 
- **Highest Age Band Involvement**: 18-30, 4271
- **Highest driving experience Involvement**: Junior high school, 7619
- **Highest educational level Involvement**: 5-10yr, 3363 followed by 2-5yr, 2613

### Environmental Factors causing highest severity
- **Road surface type**: Asphalt road types 
- **Road surface condition**: Dry road condition followed by wet or damp roads
- **Light Condition**: Daylight condition
- **Weather Condition**: Normal weather condition

### Accident Severity Analysis
- **Slight Injury**: 10415 (84.56%)
- **Serious Injury**: 1743 (14.15%)
- **Fatal Injury**: 158 (1.28%)

### Common Causes of Accidents
- No distancing: 2263
- Changing lane to the right: 1808
- Changing lane to the left: 1473

### Other frequent causes
- **Types of Collision**: Vehicle with vehicle collision 
- **Types of junction**: Y-junction
- **Area of occurrence**: Office areas
- **Types of vehicle**: Automobile  

### Correlation Analysis
- Drivers age band has a correlation of 0.013 with Accident severity
- Casualty age band has a correlation of 0.77 with Casualty severity 

## &#128200; Visualizations
The analysis includes:

- Multiple Bar charts of the days, driver characteristics, environmental Information and other information (*check out charts*)
- A pie chart showing the different accident severity levels.
- Subplot of barcharts showing the number of accidents per driver's age, sex, education level and driving experience.
- Line plot showing the timely occurrence of accidents.
- Heat map showing the correlation between age band of driver and casualty and severity of driver and casualty.

## &#128161; Learning Outcomes
Through this project, I demonstrated proficiency in:

#### Technical Skills
- Data cleaning, analysis and preprocessing
- Exploratory data analysis techniques
- Correlation analysis and interpretation
- Data visualization (Matplotlib, Seaborn)
- Python programming for data science
- Jupyter Notebook documentation


#### Tools Mastered
- Python (Pandas, NumPy, Matplotlib, Seaborn, SciPy)
- Jupyter Notebook
- Data Visualization enhances clarity and business decision-making
- Statistical analysis methods

## &#128640; How to Run the Project
1. **Python Installation** (3.8 or higher)
```windows cmd
py -m python --version
```

2. **Required Libraries**
```windows cmd
py -m pip install pandas numpy matplotlib seaborn scipy jupyter lab openpyxl
```

#### Step-by-Step Instructions

1. **Clone/Download Repository**
- Download the project folder
- Ensure all files are in the same directory

2. **Launch Jupyter Notebook**
```windows cmd
py -m jupyter lab
```

3. **Open the Notebook**
- Open `RTA Project code.ipynb` In Jupyter.

4. **Run all cells at once or Run cells individually**

#### Troubleshooting

**Issue**: "File not found" error
**Solution**: Ensure `RTA Dataset_with_DD.xlsx` is in the same directory as the notebook.

**Issue**: Import errors
**Solution**: Install missing libraries using `py -m pip install [library-name]`


## &#128193; Repository structure
```
Poshem_Sales_Project/
├──charts/ # Visualization charts
├── RTA Accidents Report.docx
├── README.md # README
├── RTA Project code # Main project workbook
└── RTA Dataset_with_DD.xlsx  # Dataset
```

## &#128110; License
This project was completed as part of the **Poshem Technologies Institute curriculum**.
Dataset provided by **Poshem**.


## &#128222; Contact
**Email**: ayomideeli2002@gmail.com
**LinkedIn**: https://linkedin.com/in/ayomide-olatunde-2859141a8
**GitHub**: https://github.com/mideolatunde

**Institution**: Poshem Technologies Institute
**Course**: Python Data Challenge
**Project Supervisor**: Simon E. Akhamie, CEO



