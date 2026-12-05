# Data Analyst Job Market Analysis in 2023
What does it take to land a top-paying data analyst job? This project
explores the best-paying roles, the skills employers ask for most, and the
sweet spot where in-demand skills also command high salaries.

SQL queries? Check them out here: [project_sql folder](/project_sql/)
# Background

Landing a data analyst job is hard when you don't know which roles pay well or which skills to learn first. I built this project to answer those questions with real job posting data instead of guesswork, so that I and other job seekers can focus on the skills that matter most.

The data comes from [source, e.g. a SQL course dataset] and includes job titles, salaries, locations, and the skills each posting requires. I used SQL to query it and find which jobs pay the most, which skills employers ask for most often, and which skills offer the best mix of demand and salary.

### The questions I wanted to answer through my SQL queries were:

1. What are the top-paying data analyst jobs?
2. What skills are required for these top-paying jobs?
3. What skills are most in demand for data analysts?
4. Which skills are associated with higher salaries?
5. What are the most optimal skills to learn?

# Tools I Used
For this analysis, I relied on a handful of tools to query the data and share my work:

- **SQL:** The backbone of the project. I used it to query the job postings data and pull out insights on salaries and skills.
- **PostgreSQL:** The database system that stored the job postings data and ran my queries.
- **Visual Studio Code:** My editor for writing and running SQL queries and managing the database.
- **Git & GitHub:** Used for version control and for publishing the project so others can follow along and review my queries.
# The Analysis
Each query in this project targeted a specific question about the data analyst job market. Here's how I approached each one:
### 1. Top-Paying Data Analyst Job
To find the highest-paying roles, I filtered data analyst positions by average yearly salary and location, focusing on remote jobs. This query shows the best-paying opportunities in the field.

```sql
SELECT
    job_id,
    job_title,
    job_location,
    job_schedule_type,
    salary_year_avg,
    job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id 
WHERE
    job_title_short = 'Data Analyst' AND 
    job_location = 'Anywhere' AND
    salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 10
```
**Key findings:**
- **Wide salary range:** The top 10 remote data analyst jobs paid between $184,000 and $650,000 a year. The highest, a Data Analyst role at Mantys at $650,000, is far above the rest. The next highest is $336,500 at Meta.
- **Many different employers:** The 10 jobs came from 9 companies, including Meta, AT&T, and Pinterest. SmartAsset was the only one to appear twice.
- **Seniority drives pay:** Six of the ten titles are senior roles (three Principal Data Analyst and three Director-level), while the other four are plain analyst roles. Senior titles fill most of the top spots, but plain "Data Analyst" roles also reach the top 10.
- **All full-time:** Every one of the top-paying remote roles was a full-time position, all posted in 2023.

![Top Paying Roles](assets/1_top_paying_roles.png)
*Bar chart of the top 10 highest-paying remote data analyst roles, from the SQL query results.*

### 2. Skills Required for Top-Paying Jobs

To find which skills the highest-paying roles ask for, I took the top 10 highest-paying remote data analyst jobs from the first query and joined them to the skills tables. This shows what employers expect from the best-paid analysts.

```sql
WITH top_paying_jobs AS (
    SELECT
        job_id,
        job_title,
        salary_year_avg,
        name AS company_name
    FROM
        job_postings_fact
    LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst' AND
        job_location = 'Anywhere' AND
        salary_year_avg IS NOT NULL
    ORDER BY
        salary_year_avg DESC
    LIMIT 10
)
SELECT
    top_paying_jobs.*,
    skills
FROM top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
ORDER BY
    salary_year_avg DESC;
```

**Key findings:**
- **SQL is essential:** It appeared in all 8 of the postings that listed skills (100%).
- **Python is a close second:** It appeared in 7 of 8 postings (88%), followed by Tableau in 6 of 8 (75%).
- **R shows up in half:** It appeared in 4 of 8 postings (50%), making it the most common skill after the top three.
- **Everything else is less common:** Excel, Pandas, Snowflake, and similar tools appeared in 3 or fewer postings, including cloud platforms such as AWS and Azure.
- **Takeaway:** The best-paid analyst roles consistently ask for the same core trio of SQL, Python, and Tableau, with cloud and specialized tools as extras.

*Note: Only 8 of the top 10 jobs had skills listed. The Mantys and Meta postings had no skills in the data, so the join left them out.*

![Skills for Top Paying Jobs](assets/2_top_paying_job_skills.png)
*Bar chart of the skills most common in the top-paying remote data analyst jobs.*

### 3. Most In-Demand Skills for Data Analysts

To find which skills employers ask for most, I counted how many remote data analyst postings listed each skill and kept the top 5. This shows which skills are worth learning first to match what the market wants.

```sql
SELECT
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_work_from_home = True
GROUP BY
    skills
ORDER BY
    demand_count DESC
LIMIT 5;
```

| Skill    | Demand Count |
|----------|--------------|
| SQL      | 7,291        |
| Excel    | 4,611        |
| Python   | 4,330        |
| Tableau  | 3,745        |
| Power BI | 2,609        |

*Top 5 most requested skills in remote data analyst job postings.*

**Key findings:**
- **SQL leads by a wide margin:** It appeared in 7,291 postings, about 2,700 more than Excel in second place.
- **Excel is still essential:** At 4,611 postings, it remains one of the most requested tools despite newer options.
- **Python is close behind Excel:** It appeared in 4,330 postings, showing that programming is a standard expectation.
- **Visualization matters:** Tableau (3,745) and Power BI (2,609) both made the top 5, so employers want analysts who can present findings, not only query data.
- **Takeaway:** A strong foundation in SQL, Excel, and Python, plus one visualization tool, covers the skills employers ask for most.

### 4. Skills Associated with Higher Salaries

To see which skills come with the biggest paychecks, I calculated the average yearly salary for every skill listed in remote data analyst postings that include salary data, then kept the top 25. This shows which skills are linked to higher pay.

```sql
SELECT
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    salary_year_avg IS NOT NULL AND
    job_work_from_home = True
GROUP BY
    skills
ORDER BY
    avg_salary DESC
LIMIT 25;
```

Here are the top 10 results:

| Skill     | Average Salary |
|-----------|----------------|
| PySpark   | $208,172       |
| Bitbucket | $189,155       |
| Couchbase | $160,515       |
| Watson    | $160,515       |
| DataRobot | $155,486       |
| GitLab    | $154,500       |
| Swift     | $153,750       |
| Jupyter   | $152,777       |
| Pandas    | $151,821       |
| Elasticsearch | $145,000   |

*Average yearly salary for the 10 highest-paying skills in remote data analyst postings.*

**Key findings:**
- **Big data tools pay the most:** PySpark tops the list at $208,172, about $19,000 above second-place Bitbucket. Databricks ($141,907) and Scala ($124,903) also rank in the top 25.
- **Engineering and deployment skills pay a premium:** Bitbucket, GitLab, Linux, Kubernetes, and Jenkins all appear, suggesting employers value analysts who can work with code management and deployment tools.
- **Python libraries are rewarded:** Jupyter ($152,777), Pandas ($151,821), NumPy ($143,513), and scikit-learn ($125,781) all made the list, so Python skills beyond the basics pay well.
- **A wide spread:** The top 25 range from $208,172 down to $121,619 (MicroStrategy), a gap of more than $85,000.
- **Takeaway:** The highest salaries go to analysts who go beyond reporting and add big data, programming, and engineering skills.

*Note: These are averages across postings that list each skill, so they depend on how many postings there are, plus seniority and location. A skill with only a few postings can rank high on a single well-paid job.*

### 5. Most Optimal Skills to Learn

To find the best skills to learn, I combined demand and salary. For remote data analyst postings with salary data, I counted how many postings list each skill and calculated its average salary. I kept only skills that appear in more than 10 postings, so a single well-paid job can't skew the results.

```sql
SELECT
    skills_dim.skill_id,
    skills_dim.skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    salary_year_avg IS NOT NULL AND
    job_work_from_home = True
GROUP BY
    skills_dim.skill_id
HAVING
    COUNT(skills_job_dim.job_id) > 10
ORDER BY
    avg_salary DESC,
    demand_count DESC
LIMIT 25;
```

Here are the top 10 results by average salary:

| Skill      | Demand Count | Average Salary |
|------------|--------------|----------------|
| Go         | 27           | $115,320       |
| Confluence | 11           | $114,210       |
| Hadoop     | 22           | $113,193       |
| Snowflake  | 37           | $112,948       |
| Azure      | 34           | $111,225       |
| BigQuery   | 13           | $109,654       |
| AWS        | 32           | $108,317       |
| Java       | 17           | $106,906       |
| SSIS       | 12           | $106,683       |
| Jira       | 20           | $104,918       |

*Skills with more than 10 postings, ranked by average salary in remote data analyst jobs.*

**Key findings:**
- **Cloud and big data tools dominate the top:** Hadoop, Snowflake, Azure, BigQuery, and AWS all rank in the top 7, with average salaries between $108,000 and $113,000 and demand of 13 to 37 postings each.
- **Programming languages pay well:** Go leads at $115,320 across 27 postings, and Java follows at $106,906.
- **Python and Tableau pair demand with solid pay:** They have by far the most postings (236 and 230) with averages of $101,397 and $99,288. R also has strong demand (148 postings, $100,499).
- **Salary gaps are modest:** Among skills with enough postings, averages range from $97,587 (JavaScript) to $115,320 (Go), a spread of about $18,000. Demand varies much more than pay.
- **Takeaway:** Python and Tableau are the safest skills to learn because employers want them so often. Adding a cloud platform such as Snowflake, Azure, or AWS, or a big data tool such as Hadoop, can push you toward the higher end of the pay range.

*Note: Demand counts here only include postings with a listed salary, so they are lower than in question 3.*
# What I learned

Working through this project taught me both SQL techniques and what the data says about the job market.

### SQL skills
- **Complex queries:** I got comfortable joining several tables (job postings, companies, and skills) and using CTEs to break a problem into steps, as in the query that links the top-paying jobs to their skills.
- **Data aggregation:** I used `COUNT()` and `AVG()` with `GROUP BY` to measure skill demand and average salary.
- **Filtering results:** I used `HAVING` to keep only skills with more than 10 postings, which stopped a single well-paid job from skewing the averages.
- **Cleaning up queries:** I rewrote a two-CTE query as a single, shorter one that returned the same results.

### Insights
- **SQL is the foundation:** It was the most requested skill overall (7,291 postings) and appeared in all 8 of the top-paying jobs that listed skills.
- **Demand and pay don't always match:** The skills employers ask for most, such as SQL and Excel, are not the ones with the highest average salaries. Those went to big data and engineering tools like PySpark, Bitbucket, and GitLab.
- **Python and Tableau are a safe bet:** They are among the most requested skills, with by far the most postings in the salary-and-demand results (236 and 230), and they pay solid averages of about $101,000 and $99,000.
- **Specialized skills add a premium:** Cloud and big data tools such as Snowflake, Azure, AWS, and Hadoop had the highest average salaries among skills with enough postings.
- **Data quality matters:** Some results needed a second look, like the $650,000 salary that stands far above the rest, and two postings with no skills listed. Checking for these made my conclusions more reliable.
# Conclusions

### Insights
1. **Top-paying jobs:** Remote data analyst roles in the top 10 paid between $184,000 and $650,000 a year, with senior titles such as Principal and Director filling most of the spots.
2. **Skills for top-paying jobs:** SQL appeared in all 8 of the top-paying postings that listed skills, followed by Python (7 of 8) and Tableau (6 of 8).
3. **Most in-demand skills:** SQL leads with 7,291 postings, ahead of Excel (4,611), Python (4,330), Tableau (3,745), and Power BI (2,609).
4. **Skills with higher salaries:** The best-paying skills were specialized big data and engineering tools, led by PySpark at an average of $208,172.
5. **Optimal skills to learn:** Python and Tableau combine the most postings (236 and 230) with solid average salaries of about $101,000 and $99,000. Cloud and big data tools such as Snowflake, Azure, AWS, and Hadoop offer the highest pay among skills with enough demand.

### Closing Thoughts
This project strengthened my SQL skills and showed me what the data analyst job market rewards. SQL is the foundation, since employers ask for it most and the top-paying jobs almost all require it. Python and a visualization tool like Tableau make a strong next step, and adding a cloud platform or big data tool can move you toward the higher end of the pay range.

These results come from remote data analyst postings with salary information, so they describe that part of the market, not every data job. Even so, they give a clear picture of which skills are worth learning first, and I'm taking that into my own learning plan.