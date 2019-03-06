Collection Point - AWS Cloudwatch Logs, one loggroup per service container in production, one for cloudtrail and one for the production database

Long Term Storage - Cloudwatch Logs are sent to S3 for archival every 7 days, S3 sends to Glacier after 3 months to store it for 7 years.

Searching - ElasticSearch, this is an opensource product that AWS has turned into SaAS the AWS feature has kibana (UI), ElasitcSearch (search engine) and Logstash (collector) integrated into the platform.

Alerting - Run ElastAlert (opensource from Yelp) to send to SNS.

**Links:**

* ElasticSearch
  * Open Source Project: https://www.elastic.co/
  * AWS: https://aws.amazon.com/elasticsearch-service/
* ElastAlert
  * Docs: https://elastalert.readthedocs.io/en/latest/index.html
  * Source: https://github.com/Yelp/elastalert
* Lambda Functions
  * <TBD>
* Cloudwatch
  * Event Rules : https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules  :
  * Logs: https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#logs:
* ElasticSearch Curator
  * AWS Version: https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/curator.html

**Diagrams: **

[Architectural Diagram]( https://github.com/lcutlipmason/Designs/blob/master/Diagrams/Architectural_Diagrams-Audit%20%26%20Logging.pdf)