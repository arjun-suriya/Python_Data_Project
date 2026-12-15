# Data Analyst Job Market Analysis (India)

# Introduction
Welcome to my exploratory data analysis (EDA) project on the Indian data job market! As an aspiring Data Analyst, I wanted to move past guesswork and look at real job posting data to figure out which skills employers in India actually ask for, how those trends shifted over time, and which tools offer the best return on investment in terms of salary.


# Background
Breaking into data analytics can feel overwhelming when every job description lists dozens of different tools. Using Luke Barousse's 2023 Data Jobs dataset (`lukebarousse/data_jobs`), I filtered the data specifically for **India** to answer four practical questions:
1. What are the most demanded skills for the top 3 data roles?
2. How are top Data Analyst skills trending month-over-month?
3. How do salaries compare across data roles and individual skills in India?
4. Which skills hit the sweet spot between high market demand and strong pay?


# Tools Used
- **Python:** Core programming language used for data cleaning, manipulation, and analysis.
- **Pandas & NumPy:** Used for filtering datasets, exploding nested skill lists, grouping metrics, and calculating percentages.
- **Matplotlib & Seaborn:** Used to build clean bar charts, trend lines, boxplots, and scatter plots.
- **adjustText:** Used to automatically position scatter plot labels without overlapping.
- **Jupyter Notebook & VS Code:** My development environment for writing, testing, and documenting the analysis.
- **Git & GitHub:** Used for version control and hosting the final project portfolio.


# The Analysis

## 1. What are the most demanded skills for the top 3 most popular data roles?

To find the most demanded skills for the top 3 most popular data roles. I filtered out those positions by which ones were the most popular, and got the top 5 skills for these top 3 roles. This query highlights the most popular job titles and their top skills, showing which skills I should pay attention to depending on the role I'm targeting.

View my notebook with detailed steps here: [2_Skill_Demand.ipynb](Project\2_Skills_Demand.ipynb)

### Visualize Data

```python

fig, ax = plt.subplots(3, 1)
sns.set_theme(style='ticks')

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_perc[df_skills_perc['job_title_short'] == job_title].head(5)
    sns.barplot(data=df_plot, x='skill_percent', y='job_skills', ax=ax[i], hue='skill_count', palette='dark:b_r')
    ax[i].set_title(job_title)
    ax[i].set_ylabel('')
    ax[i].set_xlabel('')
    ax[i].legend().set_visible(False)
    ax[i].set_xlim(0, 78)

    for n, v in enumerate(df_plot['skill_percent']):
        ax[i].text(v+1, n, f'{v:.0f}%', va='center')

    if i != len(job_titles) - 1:
        ax[i].set_xticks([])

fig.suptitle('Percentage of top Skills in Job Postings', fontsize=15)
plt.tight_layout(h_pad=0.5)
plt.show()

```

### Results

![Visualization of Top skills for Data Roles](Project/images/skills_demand.png)

### Insights:

- **Python is a core, cross-functional skill**, ranking in the top two across all three roles—most prominently for **Data Scientists (70%)** and **Data Engineers (61%)**, while also appearing in **36%** of **Data Analyst** postings.
- **SQL leads demand for Data Analysts (52%) and Data Engineers (68%)**, appearing in over half of job postings for both roles, while ranking second for **Data Scientists (48%)**.
- **Specialized toolkits separate the roles**: **Data Engineers** rely heavily on big data and cloud technologies (**Spark at 38%, AWS at 37%, Azure at 36%**), whereas **Data Analysts** focus on business intelligence and spreadsheet tools (**Excel at 35%, Tableau at 27%, Power BI at 21%**), and **Data Scientists** lean toward statistical programming (**R at 33%**).


 ## 2. How are in-demand skills trending for Data Analysts


### Visualize Data

```python

from matplotlib.ticker import PercentFormatter
ax = plt.gca()
ax.yaxis.set_major_formatter(PercentFormatter(decimals=0))

for i in range(5):
    plt.text(11.2, df_plot.iloc[-1, i], df_plot.columns[i])

plt.show()

```
### Results

![Trending Top Skills For Data Analysts in India](Project/images/skills_trend_DA.png)
*Bar graph showing the trending top skills for data analysts in India in 2023.*

### Insights:
- **SQL remains the dominant skill** for Data Analysts in India, consistently requested in roughly **50%–56%** of monthly job postings throughout 2023.
- **Python and Excel hold steady in the second tier**, trading places around the **35%** mark across the year, with Python ending slightly higher in December (**37%** vs. **34%**).
- **Power BI shows clear growth**, rising from **~16% in January to ~25% in December** and narrowing the gap with Tableau (**~28%**).


## 3. How well do jobs pay in India

### Salary Analysis 

### Visualize Date

```python
sns.boxplot(data=df_IND_top6, x='salary_year_avg', y='job_title_short', order=job_order)

ticks_x = plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K')
plt.gca().xaxis.set_major_formatter(ticks_x)
plt.show()

```
![Salary Distribution of Data Jobs in India](Project/images/salary_distribution.png)
*Box plot showing the salary distribution for the top 6 Data jobs.*

### Insights:
- **Data Engineers lead median pay (~$147.5K):** Both Data Engineers and Senior Data Engineers sit at the top of the pay scale in India, well ahead of Data Analysts ($100K) and Software Engineers ($79K).
- **Machine Learning Engineers offer the highest earning ceiling:** Despite a median around ~$100K, ML Engineer salaries stretch past **$265K**, showing the widest pay range across roles.
- **Data Analyst pay is compact and predictable:** Most Data Analyst salaries cluster tightly between **$75K and $111K** (median ~$100K), with occasional senior/specialized outliers reaching **$175K**.

### Highest paid and most demanded skills for Data Analysts 

#### Visualize Data

```python

# Top 10 Highest Paid Skills for Data Analysts
sns.barplot(data=df_DA_top_pay, x='median', y=df_DA_top_pay.index, hue='median', ax=ax[0], palette='dark:b_r')

# Top 10 Most In-Demand Skills for Data Analysts')
sns.barplot(data=df_DA_skills, x='median', y=df_DA_skills.index, hue='median', ax=ax[1], palette='light:b')

plt.show()

```
![The Highest paid & most in-demand skills for Data Analysts in India](Project/images/highest_paid_most_indemand.png)
*Two separate bar graphs showing the highest paid skills and most in-demand skills for Data Analysts.*

### Insights:
- **Big data and backend tools command the highest pay (~$163K–$165K):** Specialized skills like **PySpark, Linux, GitLab, MySQL, and PostgreSQL** top the salary chart at **~$165K**, closely followed by **MongoDB, Databricks, and Scala** at **~$163K**—paying roughly **$65K+ more** than standard analyst tools.
- **High-demand skills cluster around moderate pay (~$79K–$111K):** Core everyday tools like **SQL (~$96K), Python (~$96K), and Excel (~$98K)** appear most frequently in job postings but offer lower median salaries compared to niche engineering skills.
- **Spark and Power BI hit the optimal sweet spot (~$111K):** Both rank among the most in-demand skills while commanding the highest median pay in the demand group, making them high-ROI additions alongside SQL and Python.

## 4. What is the most optimal skill to learn for Data Analyst ?

### Visualize Data

```python
# 1. Group skills to find demand (%) and median salary
df_DA_skills = df_DA_IND.explode('job_skills').groupby('job_skills')['salary_year_avg'].agg(['count', 'median'])
df_DA_skills['skill_percent'] = df_DA_skills['count'] / len(df_DA_IND) * 100

# 2. Filter for high-demand skills (>10%) and plot
df_DA_skills_high_demand = df_DA_skills[df_DA_skills['skill_percent'] > 10]
df_DA_skills_high_demand.plot(kind='scatter', x='skill_percent', y='median', figsize=(9, 6))

# 3. Label points cleanly without overlapping
texts = [
    plt.text(row['skill_percent'], row['median'], skill)
    for skill, row in df_DA_skills_high_demand.iterrows()
]
adjust_text(texts, arrowprops=dict(arrowstyle='->', color='gray'))
plt.show()

```

![Most Optimal Skills for Data Analysts in India](Project/images/most_optimal_skills_for_Da.png)
*A scatter plot showing the most optimal skills for Data Analysts Job in India.*

### Insights:
- **Core analyst tools dominate job demand (~38%–49%):** **SQL (49%), Excel (41%), and Python (38%)** appear far more frequently than any other skill while offering solid median salaries between **$96K and $98.5K**.
- **BI and big data tools offer the highest pay ceiling (~$108K–$111K):** **Power BI (18% demand, ~$111K)** and **Tableau (21% demand, ~$108K)** combine strong market demand with top-tier salaries, while niche tools like **Spark, Looker, and PowerPoint** also reach **~$111K** at lower demand (~11%–12%).
- **Cloud and statistical tools lag in both pay and demand:** **R (19%), Oracle (13%), AWS (12%), and Word (11%)** sit at the bottom of the salary scale (**~$79K–$82K**) for Data Analyst roles in India.

# What I Learned
Working through this project from raw data to a finished portfolio piece helped me build several practical habits:
- **Wrangling messy nested data:** Learning how to use `.explode()` to unpack list-style skill columns and combine `.groupby()` with `.agg()` to calculate both job counts and median salaries at the same time.
- **Visualizing for clarity, not clutter:** Realizing that small design choices—like removing redundant axes, matching color palettes, ordering bars logically, and using `adjustText`—make a huge difference in how easily someone can read a chart.


# Key Insights

- **SQL, Excel, and Python** are non-negotiable foundations: **SQL** leads Data Analyst demand in India (49%–52% of postings), followed closely by **Excel** (~35%–41%) and **Python** (~36%–38%).
- **BI** tools unlock higher pay within core analyst roles: Adding **Power BI** (~$111K median, growing from 16% to 25% across the year) or **Tableau** (~$108K median) significantly boosts earning potential compared to relying on spreadsheets and SQL alone.
- Big data skills carry the highest salary premium: Specialized engineering tools like PySpark, Spark, Linux, and cloud databases (~$163K–$165K) command the top salaries in India, even though they appear in fewer overall analyst postings.

# Challenges I Faced
During this project, I ran into a few practical data and visualization hurdles that helped sharpen my workflow:

### Handling Nested Skill Lists and Missing Salaries
The `job_skills` column stored skills as string-formatted lists, requiring `ast.literal_eval()` and `.explode()` before running aggregations, while filtering out missing `salary_year_avg` values narrowed the India Data Analyst salary sample to 94 postings.

### Preventing Overlapping Text in Scatter Plots
Plotting high-demand skills on the optimal skills chart caused closely clustered labels (`looker`, `powerpoint`, and `spark`) to collide, which I resolved by tuning axis limits (`xlim`/`ylim`) and using the `adjustText` library.

### Keeping Multi-Subplot Scales Consistent
Comparing skill percentages across Data Analysts, Data Scientists, and Data Engineers required locking shared x-axis bounds (`0–78%`) and dynamically mapping boolean labels so charts with single-value columns did not break.

# Conclusion
If you are targeting a Data Analyst role in India, the data points to a clear roadmap: **master SQL, Excel, and Python first** to qualify for the widest pool of jobs, then **add Power BI or Tableau** to stand out and push your salary potential higher. Once those fundamentals are solid, picking up **Spark or cloud database skills** offers the strongest path toward top-tier compensation.

Feel free to explore the notebooks in the `Project/` folder to see the full code behind each visualization!
