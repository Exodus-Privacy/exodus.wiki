# REST API documentation
## Terms of use
> **This API is provided as is and Exodus Privacy or its members could not be responsive in any case.**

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

## Get all analyzed applications
`GET` https://reports.exodus-privacy.eu.org/api/applications returns `JSON`
```
{
  "applications": [
    {
      "handle": "com.johnson.nett",
      "name": "Calendrier des r\\u00e8gles NETT \\u00ae",
      "creator": "JOHNSON & JOHNSON SANTE BEAUTE FRANCE",
      "downloads": "50,000+ downloads",
      "app_uid": "C585E0D6274EDA2FA159542E305D2C61963BA8CC",
      "icon_phash": "103278408296944969572136665785814778239"
    },
    {
      "handle": "cdiscount.mobile",
      "name": "Cdiscount : N'\\u00e9conomisez pas votre plaisir",
      "creator": "Cdiscount",
      "downloads": "1,000,000+ downloads",
      "app_uid": "9F4CCA45C68B96EACD9D012F0902F406126FF660",
      "icon_phash": "320076679825009360506916699520458898952"
    },
    {
      "handle": "ch.hug_ge.emoteo",
      "name": "Emoteo",
      "creator": "HUG H\\u00f4pitaux universitaires de Gen\\u00e8ve",
      "downloads": "1,000+ downloads",
      "app_uid": "22ECA4EC976CC4FB11C6A0A24B2A90769E5F1A64",
      "icon_phash": "216013393868481183094163051465356731136"
    },
    [edited]
  ]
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

## Get the list of reports **DEPRECATED**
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