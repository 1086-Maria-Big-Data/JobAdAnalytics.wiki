Below are the core queries for the project. Each query is listed along with the methodology of how the query was executed and what was selected for within the refined dataset (after preprocessing).

### Entry Level Experience
What percentage of entry level tech jobs require previous experience?
* Use WarcUtil.loadFiltered, then map to SuperWarc class, then map all enriched payload, and finally filter on regular expressions using .filter with .matches("RegEx").
* In 2021 we found approximately 77.26 percent of entry level jobs required experience in the job ad listing.

### Job Posting Spikes
Is there a significant spike in tech job postings at the end of business quarters?
If so, which quarter spikes the most?
* Each business quarter is three months. To fulfill this query we could filter the data for the each month of each business quarter and compare the average amount of tech postings during the first two months of each quarter to the last month of each quarter. This would give us about 10 business quarters worth of data to analyze this trend. If no significant data arises we could also divide the business quarters into weeks and see if any significant data come from later weeks. 

### Largest Job Seekers
What are the three companies posting the most tech job ads?

### Tech Job Posting Trends
Is there a general trend in tech job postings over the past year?
What about the past month?

### Percent of Relatively Infrequent Job Seekers
What percent of tech job posters post no more than three job ads a month?