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

**Fields:**

1. Id - Primary key/ unique identifier automatically generated.
2. created_on - Date of creation of the data row
3. fb_image_id - Unique facebook image id used to check if images is already stored in data store (To avoid storing duplicate FB photo).  
4. fb_post_date - FB photo post date.
5. image_url - FB image URL
6. labels - Labels from google vision, which are having score more than 98%.


![https://github.com/rinypanoop/fb-project1/blob/main/screenshots/entities.png](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/entities.png)