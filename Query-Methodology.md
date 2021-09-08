Below are the core queries for the project. Each query is listed along with the methodology of how the query was executed and what was selected for within the refined dataset (after preprocessing).

### Entry Level Experience
What percentage of entry level tech jobs require previous experience?
* Use WarcUtil.loadFiltered, then map to SuperWarc class, then map all enriched payload, and finally filter on regular expressions using .filter with .matches("RegEx").
* In 2021 we found approximately 77.26 percent of entry level jobs required experience in the job ad listing.

### Job Posting Spikes
Is there a significant spike in tech job postings at the end of business quarters?
If so, which quarter spikes the most?
* To fulfill this query we used the filtered index data. The data was partitioned by month and year and then each business quarter. The was a slight downward trend towards the end of each business quarter. The data was then furthered partitioned by the appearance of programming language

### Largest Job Seekers
What are the three companies posting the most tech job ads?

### Tech Job Posting Trends
Is there a general trend in tech job postings over the past year?
What about the past month?

### Percent of Relatively Infrequent Job Seekers
What percent of tech job posters post no more than three job ads a month?