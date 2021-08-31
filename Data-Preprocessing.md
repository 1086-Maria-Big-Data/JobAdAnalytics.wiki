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