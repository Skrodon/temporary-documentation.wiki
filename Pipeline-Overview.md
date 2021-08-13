# Pipeline Overview

The "Crawl Pipeline" is an infrastructural project which gives access to data which has been collected by "Crawlers": automated processes which collect the content of websites.  All website together probably contain more than one PetaByte of useful textual information.  Crawlers attempt to download that data on a regular basis.  This project helps people who are interested to use data which third party crawlers have collected.

## The pipeline process

The abstract concept:
* The "Crawl Pipeline" runs on a large number of servers.
* Each server runs a number of processing batches in parallel.
* Each batch processes a large number of crawled request/response pairs, usually stored in WARC files.
* Interested parties define Tasks, which are applied to each crawl request separately.
* Every Task consists of
  * filter rules: which response is useful for you
  * extract rules: what data would you like to collect from it (knowledge extract effort is shared)
  * packaging rules: how would you like the extracted data to be transported
* You MUST download the result packages at least every day, otherwise they are removed.

## Current set-up

At the moment, the "Crawl Pipeline" runs on one server, with 6 batches in parallel.  It is able to process the CommonCrawl published data-set, which is 350TB per month.  It runs two Tasks.

Have a look at the available filters and extraction rules, to see whether we offer enough you keep you from crawling yourself.