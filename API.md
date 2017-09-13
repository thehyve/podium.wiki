# API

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

