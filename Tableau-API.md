There are two API endpoints.  Both use:
* **API keys:** These are different from the API keys used to download data.  You generate an API key by going to the Manage Credentials page, under "New Credentials", and copying the Access Key and Secret Key that appear at the top of the page.  The Secret Key will never be displayed again, so make sure you copy it somewhere!
* **Study IDs:** The way you reference a study (`<study_object_id>`) is the 24-character random string visible on the View Study page, right under the study's name.


## Tableau Web Data Connector (WDC) API endpoint
Path: `/api/v0/studies/<study_object_id>/summary-statistics/daily/wdc`

This is designed to only be accessed from Tableau.

_More documentation needed on how to set that up._

## JSON API endpoint
Path: `/api/v0/studies/<study_object_id>/summary-statistics/daily`

You can test this endpoint using cURL.  Here's basic usage for the studies.beiwe.org deployment:
```
curl "https://studies.beiwe.org/api/v0/studies/<study_object_id>/summary-statistics/daily" -H "X-Access-Key-Id: abcd..." -H "X-Access-Key-Secret: efgh..."
```

You can also filter 
