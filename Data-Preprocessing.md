## Process
### Initial Steps
The dataset was first explored using Amazon Athena. This allowed queries to be executed on the ccindex and it familiarized the team with the ccindex. 
### Filtering Process
The big data provided was from the Common Crawl dataset. The dataset was housed in an AWS S3 bucket. The massive dataset was refined through a series of steps:
1) The dataset was reduced to the crawls from 2018 onward.
2) The ccindex was then used to further refine the dataset.
* Only crawls with selected job-related URLS were used. This can be seen in the following query.        
 `df.select("url_surtkey","fetch_time","url","content_mime_type","fetch_status","content_digest","fetch_redirect","warc_segment","warc_record_length","warc_record_offset","warc_filename").where("crawl=\'CC-MAIN-2021-10\' And subset=\'warc\' AND url RLIKE \'.*(/job/|/jobs/|/careers/|/career/).*\'")`

* Only crawls with a "content_languages" value of "eng".
3) The remaining WARC files were then sorted through with individual filters such as word counts, tag counts, and word finds.
### Utilizing Amazon EMR 
Due to the extremely large dataset, only a single crawl could be used to test the preprocessing code locally. Once the code ran successfully on a local machine, the code was then adopted to run on Amazon EMR. This involved packaging the program as a .jar file and submitting it to EMR as a spark-submit to run on a cluster. The results could then be written to a separate S3 bucket. 

## Methods 
### WARC, WAT, WET
Initially, the team thought using the WET files would be the best approach, as these file contain the extracted plaintext from the crawled webpages. It was also thought that the WAT files would be useful as they contain computed metadata which would allow for more filtering options, such as the host ip address. However, it was concluded that using the WARC files from the crawl was the best option. It was a challenge to find libraries capable of reading 
the WET and WAT, and a library for the parsing WARC files was available called ArchiveSpark. 
_https://github.com/helgeho/ArchiveSpark_
### ArchiveSpark
ArchiveSpark is a toolkit for data processing and extraction of archival data collections such as the WARC files seen in the crawl. 