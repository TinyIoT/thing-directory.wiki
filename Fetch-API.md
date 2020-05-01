JSONPath Examples

#### GET /td?fetch=$[?(@.title=='Terrace Temperature Sensor' && @.created=~/2020-03-10/)]
Query TDs with title `Terrace Temperature Sensor` and created after `2020-03-10`
Response:
```json
{
    "items": [
        {
            "@context": "https://www.w3.org/2019/wot/td/v1",
            "created": "2020-03-10T16:21:10.08904288Z",
            "id": "urn:example:terrace/temperature",
            "modified": "2020-03-10T16:21:10.08904288Z",
            "properties": {
                "history": {
                    "forms": [
                        {
                            "contentType": "application/senml+json",
                            "href": "https://example.storage-service.com/data/terrace/temperature",
                            "op": [
                                "readproperty"
                            ]
                        }
                    ],
                    "type": "number"
                }
            },
            "security": [
                "basic_sc"
            ],
            "securityDefinitions": {
                "basic_sc": {
                    "in": "header",
                    "scheme": "basic"
                }
            },
            "title": "Terrace Temperature Sensor"
        }
    ],
    "page": 1,
    "perPage": 100,
    "total": 1
}
```

#### GET /td?fetch=$[?(@.title=='Terrace Temperature Sensor' && @.created=~/2020-03-10/)].id
Query `id` of TDs with title `Terrace Temperature Sensor` and created after `2020-03-10`
```json
{
    "items": [
        "urn:example:terrace/temperature"
    ],
    "page": 1,
    "perPage": 100,
    "total": 1
}
```

#### GET /td?fetch=$[?(@.title=~/.*Wall Plug/)]
Query TDs with title ending with `Wall Plug`


#### GET /td?fetch=$..href
Query `href` of all TDs
```json
{
    "items": [
        "https://example.storage-service.com/data/urn:example:1234",
        ...
    ],
    "page": 1,
    "perPage": 100,
    "total": 10
}
```

#### GET /td?fetch=$[?(@.title=='Fibaro Wall Plug')].properties
Query `properties` of TDs with title `Fibaro Wall Plug`

