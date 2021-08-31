The big data provided was from the Common Crawl dataset. The dataset was housed in an AWS S3 bucket. The massive dataset was refined through a series of steps:
1) The dataset was reduced to the crawls from 2018 onward.
2) The ccindex was then used to further refine the dataset.
   a) Only crawls with selected URLS were used. This can be seen in the following query.        
 * `df.select("url_surtkey","fetch_time","url","content_mime_type","fetch_status","content_digest","fetch_redirect","warc_segment","warc_record_length","warc_record_offset","warc_filename").where("crawl=\'CC-MAIN-2021-10\' And subset=\'warc\' AND url RLIKE \'.*(/job/|/jobs/|/careers/|/career/).*\'")`

   b)



Filter on content_languages using ccindex table (Select English)

Filter on url using ccindex table (Select career/careers/job/jobs)
df.select("url", "content_languages")
          .where(df.col("crawl").like("CC-MAIN-2021-10"))
          .where(df.col("subset").like("warc"))
          .where(df.col("url").rlike(".*(/job/|/jobs/|/careers/|/career/).*"))
          .show

Filter data out all non-US data using host IP from WAT files or url_host_registry_suffix: e.g. .com.au from the indexcc

