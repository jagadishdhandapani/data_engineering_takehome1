Project
######
Final output stored in the path: dataset/output/nyc_jobs_processed

NYC Jobs Data Engineering Coding Challenge

The dataset used in this challenge contains job postings from the New York City official jobs website. The data includes information about agencies, job categories, salary ranges, required qualifications, and preferred skills.

The analysis and processing were implemented using Apache Spark (PySpark) in Jupyter Notebook.

Learnings
#########
During this challenge, I gained better understanding of working with structured and semi-structured data using PySpark.

I explored the dataset to understand different column types such as numeric columns (salary ranges, number of positions), categorical columns (agency, job category), and text columns (job description, preferred skills).

Since the dataset provides salary in a range format, I created a new feature called average salary using the minimum and maximum salary values. This helped in performing salary-related analysis across agencies and job categories.

I also implemented several analytical functions to answer the required KPIs such as top job categories, salary distribution, highest salary per agency, and highest paid skills.

Challenges Faced
################
One of the main challenges I faced was related to CSV parsing issues.

Some columns in the dataset contain long text fields such as:

Job Description

Preferred Skills

Minimum Qual Requirements

Additional Information

These fields sometimes contain multiple commas inside the text.

For example:

Experience in Python, SQL, and distributed data processing

Since CSV files normally use commas as column separators, this can sometimes cause incorrect parsing if the file is not read properly.

To handle this, I configured the CSV reader in PySpark to correctly interpret quoted text fields so that commas inside the field are not treated as column separators.

Another challenge was that some date columns were initially read as string values, so they had to be converted to proper date types to perform time-based analysis such as calculating salary trends for the last two years.

I also faced a Spark session initialization issue while starting the environment, which was resolved by restarting the notebook kernel and reinitializing the Spark session.

Considerations

While processing the dataset, I focused on columns that are useful for analysis such as:

Job Category

Agency

Salary Range

Preferred Skills

Some columns such as Job Description and Additional Information contain long text fields and were not required for certain analytical steps.

For salary analysis, I used the average salary derived from the salary range.

Assumptions

A few assumptions were made during the analysis.

The average salary for each job posting was calculated as the midpoint between Salary Range From and Salary Range To.

For identifying whether a higher degree is required, I used a simple keyword search for terms like "bachelor" in the minimum qualification requirements.

For identifying skills, I extracted skills from the Preferred Skills column by splitting the text using commas.

For the KPI related to salary trends in the last two years, I used the Posting Date column as the reference.

Future Improvements
####################
This solution can be improved further by:

Using NLP techniques to extract skills more accurately from job descriptions.

Normalizing salary values when salary frequency differs (for example hourly vs annual).

Building a production pipeline using orchestration tools such as scheduled Spark jobs.

Creating dashboards to visualize the insights.
