All content json file names follow a simple name convention of `type_` + `createdtime`


***

# sample Marker

Example `marker_1533912626783.json`:
```
{
   "title":"PotHole",
   "symbol":"BTC",
   "address":"1LhbrBMnicrPYAouVyNTcSFBQjDrZBQ18G",
   "coordinates":{
      "latitude":"42.951427",
      "longitude":"-123.364199"
   },
   "createdtime":1533912626783,
   "archived": false,
   "limit": false,
   "v":"0.0.1",
   "id":""
}
```

***

# sample Tag

Example `tag_1543614357670.json`:

```
{
   "title":"Liberty",
   "address":"1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi",
   "symbol":"BTC",
   "private":false,
   "archived":false,
   "v":"0.0.1",
   "id":"",
   "createdtime":1543614357670,
   "owner":"1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi",
   "ownername":"neo.id"
}
```

***

# sample Image

Example `image_1543627287549.json`:

```
{
  "title": "Souq",
  "detail": "Souq Logo at Statue of Liberty",
  "address": "1LhbrBMnicrPYAouVyNTcSFBQjDrZBQ18G",
  "tags": {
    "0": {
      "address": "https://gaia.blockstack.org/hub/1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2/tag_1535953161099.json",
      "title": "Cryptocracy"
    },
    "1": {
      "address": "https://gaia.blockstack.org/hub/1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2/tag_1535936117166.json",
      "title": "Souq"
    }
  },
  "marker": {
    "address": "https://gaia.blockstack.org/hub/1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2/marker_1543441070979.json",
    "title": "Liberty"
  },
  "symbol": "BTC",
  "image": "https://gaia.blockstack.org/hub/1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2/image_1545195718734.png",
  "limit": false,
  "archived": false,
  "v": "0.0.1",
  "id": "",
  "createdtime": 1543627287549,
  "owner": "1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2"
}
```

***


# sample Event

Example `event_1543627287549.json`:

```
{
  "title": "Liberty New Years 2019",
  "description": "Celebrate the New Years in Liberty State Park",
  "address": "1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi",
  "start": "2019-01-01T07:45:00.000Z",
  "end": "2019-01-01T08:15:00.000Z",
  "tags": [
    {
      "address": "https://gaia.blockstack.org/hub/1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi/tag_1543614357670.json",
      "title": "Liberty"
    }
  ],
  "images": [
    {
      "address": "https://gaia.blockstack.org/hub/1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2/image_1543627287549.json",
      "title": "Souq"
    }
  ],
  "marker": {
    "address": "https://gaia.blockstack.org/hub/1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi/marker_1543613459349.json",
    "title": "Liberty State Park"
  },
  "symbol": "BTC",
  "event": null,
  "limit": false,
  "archived": false,
  "v": "0.0.1",
  "id": "",
  "createdtime": 1546048871294,
  "owner": "1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi",
  "ownername": "neo.id"
}
```

***

# sample Task

Example `task_1533012828889.json` (WIP) 

```
{
   "title":"Buy Tamper",
   "detail":"Need to buy a tamper for pot hole repair",
   "stage":"In Progress",
   "symbol":"BTC",
   "address":"1LhbrBMnicrPYAouVyNTcSFBQjDrZBQ18G",
   "amount":"0.01",
   "duedate" :"1533956960000",
   "tags":[
      {
         "address":"https://gaia.blockstack.org/hub/1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi/tag_1543614357670.json",
         "title":"Liberty"
      }
   ],
   "images":[
      {
         "address":"https://gaia.blockstack.org/hub/1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2/image_1543627287549.json",
         "title":"Souq"
      }
   ],
   "marker":{
      "address":"https://gaia.blockstack.org/hub/1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi/marker_1543613459349.json",
      "title":"Liberty State Park"
   },
   "completedtime":1533956969175,
   "createdtime":1533012828889,
   "archived":false,
   "v":"0.0.1",
   "id":""
}

```

***

# sample Project

Example `project_1533912654214.json`: (WIP)

```
{
   "title":"Fix a Pothole",
   "detail":"We need to fix the pot hole on E street",
   "stage":"In Progress",
   "symbol":"BTC",
   "address":"1LhbrBMnicrPYAouVyNTcSFBQjDrZBQ18G",
   "amount":"1.23",
   "contacts":{
      "website":"https://cryptocracy.io",
      "phone":"888-747-1337",
      "email":"admin@cryptocracy.io"
   },
   "info":{
      "category":"Roads",
      "type":"Donation",
      "stage":"In Progress",
      "color":"C4FAFF"
   },
   "completedtime":"",
   "createdtime":1533912654214,
   "archived":false,
   "v":"0.0.1",
   "id":"",
   "marker":{
      "address":"https://gaia.blockstack.org/hub/1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi/marker_1543613459349.json",
      "title":"Liberty State Park"
   },
   "tags":[
      {
         "address":"https://gaia.blockstack.org/hub/1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi/tag_1543614357670.json",
         "title":"Liberty"
      }
   ],
   "images":[
      {
         "address":"https://gaia.blockstack.org/hub/1J2zZLAvi1z5mvYvvCthYEyatsno3wBMX2/image_1543627287549.json",
         "title":"Souq"
      }
   ],
   "tasks":[
      {
         "address":"https://gaia.blockstack.org/hub/1CP6jEKuGgMXvrtLWmY6j8bGCRFr2EssVi/tasks_1543614357331.json",
         "title":"FakeTask"
      }
   ]
}
```

***
