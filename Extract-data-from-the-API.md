Importing or creating content autonomously requires use of the Taggloo API and the dataExporter or administrator roles.

# Exporting

It is possible to extract data from a number of andpoints, according to the data type required.

* Extracting data is performed in _pages_, therefore one must call for the first page with a limit of items returned, which will return how many items there are, along with a link for the next page using the same request size, if available.
* All responses have a `links` collection, which contains sufficient information to be able to move around the Taggloo graph. The `rel` link can be:
  * `self` refers to the request itself, if one was to perform the request again.
  * `nextpage` refers to the next page, if available and using the same criteria and request parameters as the current page.
* Each request contains its results in the `results` array.
* Results which are paged return three properties:
  * `fromIndex` identifies the index of the first returned item in the wider collection (index of first item in this page from the wider collection)
  * `totalItemsCount` for the total number of available items, which is useful when calculating how many pages will be required. (Iteratively increment `fromIndex` until `fromIndex > totalItemsCount` in pages with size `pageSize`.)
  * `pageSize` the number of items per page (note: not the number of returned items this page, so this value may be greater than the number of returned items in `results`)

## Languages

The Languages configured in the Taggloo database may be exported using the `languages` endpoint.

### Get multiple Languages

Retrieve Languages in Taggloo using the following endpoint:

`GET https://taggloo.im/api/v4/languages[?[ietfLanguageCode=en-GB&][offsetIndex=0&][pageSize=10]`

Where:
* `ietfLanguageCode` (optional) if specified, limits output to the specified language. eg. IETF Language Tag `en-GB`
* `offsetIndex` (optional) if specified, starts output at a particular index. eg. `0` to start from the beginning. If not specified, `0` is presumed.
* `pageSize` (optional) returns up to the number of items requested, if available. This is particularly useful when combined with `offsetIndex` to provide a paging capability. eg. `10` items. If not specified, the maximum items per page is returned as defined by `Defaults.MaxItems`.

This returns a `200 OK` result and a model such as:

```
{
    "results": [
        {
            "ietfLanguageCode": "en-GB",
            "name": "British English",
            "links": [
                {
                    "rel": "self",
                    "href": "https://taggloo.im/api/v4/languages/en-GB",
                    "action": "get",
                    "types": [
                        "application/json"
                    ]
                }
            ]
        },
        {
            "ietfLanguageCode": "gv-GV",
            "name": "Manx Gaelic",
            "links": [
                {
                    "rel": "self",
                    "href": "https://taggloo.im/api/v4/languages/gv-GV",
                    "action": "get",
                    "types": [
                        "application/json"
                    ]
                }
            ]
        }
    ],
    "fromIndex": 0,
    "totalItemsCount": 2,
    "pageSize": 10,
    "links": [
        {
            "rel": "self",
            "href": "https://taggloo.im/api/v4/languages?offsetIndex=0&pageSize=10",
            "action": "get",
            "types": [
                "application/json"
            ]
        }
    ]
}
```

* Use no parameters to return the first page of results with no filter.
* There should only ever be two Languages in a Taggloo graph, therefore paging isn't useful - though it is possible.

## Dictionaries

The Dictionaries configured in the Taggloo database may be exported using the `dictionaries` endpoint.

### Get multiple Dictionaries

Retrieve Dictionaries in Taggloo using the following endpoint:

`GET https://taggloo.im/api/v4/dictionaries[?[id=1&][ietfLanguageCode=en-GB&][offsetIndex=0&][pageSize=10]`

Where:
* `id` (optional) if specified, limits output to the single requested Dictionary. eg. `1` for Dictionary ID 1.
* `ietfLanguageCode` (optional) if specified, limits output to the specified language. eg. IETF Language Tag `en-GB`
* `offsetIndex` (optional) if specified, starts output at a particular index. eg. `0` to start from the beginning. If not specified, `0` is presumed.
* `pageSize` (optional) returns up to the number of items requested, if available. This is particularly useful when combined with `offsetIndex` to provide a paging capability. eg. `10` items. If not specified, the maximum items per page is returned as defined by `Defaults.MaxItems`.

This returns a `200 OK` result and a model such as:

```
{
    "results": [
        {
            "id": 1,
            "name": "British English Dictionary",
            "description": "Dictionary for British English words",
            "sourceUrl": "https://taggloo.im",
            "ietfLanguageTag": "en-GB",
            "createdByUserName": "administrator",
            "createdAt": "2024-03-20T21:56:48.0725642",
            "createdOn": "46.31.203.19",
            "links": [
                {
                    "rel": "self",
                    "href": "https://beta.taggloo.im/api/v4/dictionaries/1",
                    "action": "get",
                    "types": [
                        "application/json"
                    ]
                },
                {
                    "rel": "language",
                    "href": "https://beta.taggloo.im/api/v4/languages/en-GB",
                    "action": "get",
                    "types": [
                        "application/json"
                    ]
                },
                {
                    "rel": "firstwords",
                    "href": "https://beta.taggloo.im/api/v4/words?dictionaryId=1",
                    "action": "get",
                    "types": [
                        "application/json"
                    ]
                }
            ]
        }
    ],
    "fromIndex": 0,
    "totalItemsCount": 1,
    "pageSize": 10,
    "links": [
        {
            "rel": "self",
            "href": "https://taggloo.im/api/v4/dictionaries?ietfLanguageTag=en-GB&offsetIndex=0&pageSize=10",
            "action": "get",
            "types": [
                "application/json"
            ]
        }
    ]
}
```

* Use no parameters to return the first page of results with no filter.
* Within each Dictionary result the `links` collection has an item with `rel` of `firstwords`. Use this URL to get the first page of Words in the Dictionary.

## Words

## Phrases
