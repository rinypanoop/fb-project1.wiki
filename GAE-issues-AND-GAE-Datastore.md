# GAE issues

***

The application was deployed successfully. But after the number of records increased in data store, GAE started giving an exception saying the fields used in select query is not indexed. This issue was not faced during local testing.

This screen shot is showing the error log view from GAE dashboard.

![https://github.com/rinypanoop/fb-project1/blob/main/screenshots/special_issue_indexing_log.png](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/special_issue_indexing_log.png)

Solution:

Created  [YAML](https://github.com/rinypanoop/fb-project1/blob/main/src/main/webapp/WEB-INF/index.yaml) file in the application to index the query fields.

This screen shot is showing the indexes in data store.

![https://github.com/rinypanoop/fb-project1/blob/main/screenshots/special_issue_index_console_log.png](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/special_issue_index_console_log.png)



# Data Store

***

**Entities Created:** User



