# Endpunkte

* /jobs
* /jobs/{jobID}
* /jobs/createTestdata

# Implementierte Methoden
## /jobs
### GET
Der Endpunkt liefert bei einem einfachen GET alle verfügbaren Jobs zurück.
Beispiel:
```json
[
    {
        "id": 1,
        "name": "first Job",
        "state": "new",
        "coordinates":
        [
            {
                "latitude": 52.14326002286483,
                "longitude": 7.32712984085083
            },
            {
                "latitude": 52.14266744350718,
                "longitude": 7.327977418899536
            },
            {
                "latitude": 3,
                "longitude": 3
            },
            {
                "latitude": 4,
                "longitude": 4
            }
        ]
    },
    {
        "id": 2,
        "name": "second Job",
        "state": "new",
        "coordinates":
        [
            {
                "latitude": 52.14326002286483,
                "longitude": 7.32712984085083
            },
            {
                "latitude": 52.14266744350718,
                "longitude": 7.327977418899536
            },
            {
                "latitude": 3,
                "longitude": 3
            },
            {
                "latitude": 4,
                "longitude": 4
            }
        ]
    }
]
```

***
### POST
Ein POST auf den Endpunkt erzeugt einen neuen Job. Dabei muss der Content-type auf _application/json_ gesetzt werden und das neue Objekt als einfaches JSON im Body mitgeschickt werden.
Der _location_-Header in der Response gibt die Url des neuen Jobs an.

## /jobs/{jobID}
### GET
Ein GET auf den Endpunkt gibt die Informationen zu einem einzelnen, durch _jobID_ angegebenen, Job zurück.
Beispiel
```json
    {
        "id": 1,
        "name": "first Job",
        "state": "new",
        "coordinates":
        [
            {
                "latitude": 52.14326002286483,
                "longitude": 7.32712984085083
            },
            {
                "latitude": 52.14266744350718,
                "longitude": 7.327977418899536
            },
            {
                "latitude": 3,
                "longitude": 3
            },
            {
                "latitude": 4,
                "longitude": 4
            }
        ]
    }
```

***

### DELETE
Ein DELETE auf den Endpunkt löscht den Job mit der angegebenen _jobID_.

## /jobs/createTestdata
### GET
Ein GET auf den Endpunkt erstellt 3 einfache Testjobs mit immer gleichen Namen (first, second, third Job) und gleichen Koordinaten.