# Podium UAA
# Podium Gateway

* [Create request draft](https://github.com/thehyve/podium/wiki/_new#create-request-draft)

## Create request draft 

This API creates new draft in Podium Gateway. 

```
/api/requests/external/new
```

### Parameters

| Name   |      Type      |  Explanation |
|----------|-------------|------|
| URL | String | A callback URL on the Directory where the user can view or update this particular selection of Collections |
| humanReadable | String | Human readable form of the query used to select the collections |
| collections | Array of Collections (`{collectionID, biobankID}`) | The selected collections plus their biobanks. Only the identifiers are sent, the details are available through the standard MOLGENIS REST api on the Directory |
| nToken | String | Used if an nToken parameter was previously appended to the callback URL on the Directory, so that the Negotiator can recognize which existing query is being updated |

Sample query:

```
{
  "URL"           : "https://molgenis.test.com",
  "humanReadable" : Materials is Plasma and Cryo tissue or materials is Not available.",
  "collections"   : [{
    "collectionID" : "collection-id-01",
    "biobankID"    : "4eabb492-ff31-4537-8ba4-5436b9117e0c"
  }, {
    "collectionID" : "collection-id-02",
    "biobankID"    : "a6a53992-deb0-47c2-b374-19ad3dd118df"
  }],
  "ntoken"         : "testNToken"
}
```

### Response

```
{
    "draft": {
        "id": 2408,
        "uuid": "1f687782-22cd-4cee-a3d1-f504ce1f097e",
        "requester": {
            "login": null,
            "uuid": "e975b6dd-f30e-4563-9b30-7041140d3508",
            "firstName": null,
            "lastName": null,
            "email": null,
            "telephone": null,
            "institute": null,
            "department": null,
            "jobTitle": null,
            "specialism": null,
            "emailVerified": false,
            "adminVerified": false,
            "accountLocked": false,
            "organisationAuthorities": null,
            "langKey": null,
            "authorities": null
        },
        "status": "Draft",
        "organisations": [
            {
                "id": 1000,
                "name": "Organisation 1",
                "shortName": "Org1",
                "activated": true,
                "uuid": "4eabb492-ff31-4537-8ba4-5436b9117e0c",
                "requestTypes": [
                    "Data"
                ]
            },
            {
                "id": 1001,
                "name": "Organisation 2",
                "shortName": "Org2",
                "activated": true,
                "uuid": "a6a53992-deb0-47c2-b374-19ad3dd118df",
                "requestTypes": [
                    "Images"
                ]
            }
        ],
        "requestReview": null,
        "revisionDetail": null,
        "requestDetail": {
            "id": 2508,
            "title": null,
            "background": null,
            "researchQuestion": null,
            "hypothesis": null,
            "methods": null,
            "relatedRequestNumber": null,
            "principalInvestigator": {
                "id": 2508,
                "name": null,
                "email": null,
                "jobTitle": null,
                "affiliation": null
            },
            "searchQuery": "materials is Plasma and Cryo tissue or materials is Not available",
            "requestType": [
                "Material",
                "Data",
                "Images"
            ],
            "combinedRequest": false
        },
        "createdDate": "2017-09-13T11:17:19.377+02:00",
        "lastModifiedDate": null,
        "latestEvent": null,
        "reviewRound": null,
        "relatedRequests": []
    },
    "missingOrgUUIDs": []
}
```
