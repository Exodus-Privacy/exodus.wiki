# REST API documentation

## Get the list of trackers
`GET` https://reports.exodus-privacy.eu.org/api/trackers returns `JSON`
```
{
    "trackers": {
        "69": {
            "name": "Facebook Places", 
            "network_signature": "\\.facebook\\.com", 
            "code_signature": "com.facebook.places", 
            "creation_date": "2017-12-05", 
            "website": "https://developers.facebook.com/docs/android", 
            "description": ""
        }, 
        [edited]
    }
}
```

## Get the list of reports
`GET` https://reports.exodus-privacy.eu.org/api/reports returns `JSON`
```
{
    "applications": {
        "app.greyshirts.firewall": {
            "name": "NoRoot Firewall", 
            "reports": [
                {
                    "updated_at": "2017-12-28T01:17:50.638Z", 
                    "downloads": "1,000,000+ downloads", 
                    "trackers": [27], 
                    "creation_date": "2017-12-28T01:17:50.605Z", 
                    "version_code": "41", 
                    "version": "3.0.1", "id": 57
                }
            ], 
            "creator": "Grey Shirts"
        },
        [edited]
}
```

## Get reports of a specific application
`GET` https://reports.exodus-privacy.eu.org/api/search/com.app.handle returns `JSON`
Replace `com.app.handle` by the application handle.
```
{
    "app.greyshirts.firewall": {
        "name": "NoRoot Firewall", 
        "reports": [
            {
                "updated_at": "2017-12-28T01:17:50.638Z", 
                "downloads": "1,000,000+ downloads", 
                "trackers": [27], 
                "creation_date": "2017-12-28T01:17:50.605Z", 
                "version_code": "41", 
                "version": "3.0.1", 
                "id": 57
            }
        ], 
        "creator": "Grey Shirts"
    }
}
```