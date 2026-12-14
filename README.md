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
- **Data Engineers lead median pay (~$147.5K):** Both Data Engineers and Senior Data Engineers sit at the top of the pay scale in India, well ahead of Data Analysts (~$100K) and Software Engineers (~$79K).
- **Machine Learning Engineers offer the highest earning ceiling:** Despite a median around ~$100K, ML Engineer salaries stretch past **$265K**, showing the widest pay range across roles.
- **Data Analyst pay is compact and predictable:** Most Data Analyst salaries cluster tightly between **$75K and $111K** (median ~$100K), with occasional senior/specialized outliers reaching **~$175K**.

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