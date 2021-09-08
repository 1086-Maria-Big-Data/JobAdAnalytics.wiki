**Project Description** page

## Purpose

The purpose of this project is to make use of multiple big data tools to develop client specific queries on a large dataset, as well as make use of various visualization tools to present our findings in an informative and easily read format.

## Description

Job Ad Analytics makes use of common crawl data (https://commoncrawl.org/the-data/get-started/) as a data source for analyizing job ads across the internet. Comman crawl is a universally accessible and analyzable repository of web crawl data that includes raw web page data, extracted metadata, and text extractions. The project's ability to handle the vast amounts of data provided by common crawl is achieved by running the spark application on AWS-EMR. Job Ad Analytics makes use of this data by querying the common crawl index for URLs containing job/s and career/s in order to filter out any non-job advertisments within each of the crawls. The program then looks through each segment within a crawl to access the WARC files which contain WARC objects that hold the data and metadata for every webpage we identified as an advertisemnt from the index. From there, each web page pertaining to job advertisements is analyzed and queried to fulfill the client's requirements.

## Client Specific Goals

1. Entry Level Experience
> What percentage of entry level tech jobs require previous experience?
2. Job Posting Spikes
> Is there a significant spike in tech job postings at the end of business quarters?
If so, which quarter spikes the most?
3. Largest Job Seekers
> What are the three companies posting the most tech job ads?
4. Tech Job Posting Trends
> Is there a general trend in tech job postings over the past year?
What about the past month?
5. Percent of Relatively Infrequent Job Seekers
> What percent of tech job posters post no more than three job ads a month?