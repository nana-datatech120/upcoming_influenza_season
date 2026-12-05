## Upcoming Influenza Season Analysis (2009-2017)

# 1. Project Background & Business Objectives
  The objective of this project is to help a medical staffing agency allocate temporary workers to hospitals and clinics in need during flu season.

  Using historical mortality and demographic dataset from the **CDC** and the **U.S Census Bureau**.The scope of this project is the agency covers all hospitals in each of the 50 states in the U.S and used CDC dataset, US Census Bureau dataset to plan for upcoming influenza season. The **key business questions** addressed included:
  1. Who are the most vulnerable population?
  2. Where can those vulnerable people be found?
  3. When is the most dangerous time for flu deaths?
  4. How many medical personnel are needed in each state?

  **Research Hypothesis**: Patients aged 65 and older are more likely to die from influenza compared to other age groups.


# 2.Tech Stack & Tools
* **Data visualization**: Tableau, Microsoft Excel (Pivot tables)
* **Data analysis**: Frequency table, Remove duplicates, Descriptive and diagnostic analysis, Hypothesis formulation
* **Data integration**: Data mapping, VLOOKUP function
* **Statistical analysis**: Probability distributions, Variance & Standard deviation, Correlation analysis

# 3. Key finding & insights
* **Who** :Vulnerable groups (aged 65+) face the highest flu mortality.
* **Where** : Smaller states like Vermont (VT), Alaska(AK), Wyoming(WY), South Dakota (SD), North Dakota(ND) shows disproportionately high mortality rates despite their small population.
* **When** : Flu deaths peak in **winter** (September to January).
* **How many** : Based on the provider distribution analysis, at least **7,000–8,000** additional medical staff should be reallocated nationwide to support the 65+ population, including approximately **700 for New York, 3,600 for Louisiana, 1,600 for Missouri, and 1,000 for Utah etc**.

# 4.Strategic Recommendations for Medical Staffing Agency
1. **Prioritize** medical care for over **65**, especially in **winter**.
2. **Allocate staff** to small-population states with **high mortality rates(VT, AK, WY, SD, ND)** .
3. **Prepare staffing** and precautions **before flu season**.
4. **Reallocate at least 7,000–8,000 providers** nationwide to balance healthcare access for seniors.

# 5.Dashboard & Repository Structure
      Interactive Dashboard : https://public.tableau.com:9443/views/UpcomingInfluenzaSeason/FullStory?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
  ```
  ├── data/       #Cleaned CDC & U.S Census Bureau datasets
  ├── tableau/    # Tableau workbook (.twbx)
  ├── reports/    # Interim analytical & statistical report
  ├── README.md   # Project overview
   
      
