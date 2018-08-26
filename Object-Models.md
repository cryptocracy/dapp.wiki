# sample Tag

Info: Tags, the file names are prefixed (`image_` and `tag_`) and concatenated with an incremental value, for example `tag_1.json` would be similar to the following sample json itself. (The associated image uploaded image would be `image_1.png`.). To explain why it has a BTC option on the Tag, it is enable a $ tip back to the discoverer of the Point of Interest, for example tipping the user who pointed out the Pot Hole

Both image png and Tag json files are stored in the users preferred storage, thats facilitated through the Blockstack GAIA storage methods. 
```
{
   "title":"PotHole",
   "detail":"The pot hole on E street",
   "symbol":"BTC",
   "address":"1LhbrBMnicrPYAouVyNTcSFBQjDrZBQ18G",
   "coordinates":{
      "latitude":"42.951427",
      "longitude":"-123.364199"
   },
   "image":{
      "url":"url-to-img-uploaded-to-users-gaia-bucket"
   },
   "createdtime":1533912625383,
   "archived": false,
   "v":"0.0.1",
   "id":""
}
```

***

# sample Task

Info: Tasks, the file names are prefixed (`task_`) and concatenated with an incremental value, for example `task_1.json` would be similar to the following Task sample json file itself. 

Once again the Task json files are stored in the users preferred storage, that is facilitated through the Blockstack GAIA storage methods.
```
{
   "title":"Buy Tamper",
   "detail":"Need to buy a tamper for pot hole repair",
   "symbol":"BTC",
   "address":"1LhbrBMnicrPYAouVyNTcSFBQjDrZBQ18G",
   "amount": "0.01",
   "complete":true,
   "completedtime":1533956969175,
   "createdtime":1533012828889,
   "archived": false,
   "v":"0.0.1",
   "id":""
}

```

***

# sample Project

Info: Projects, the file names are prefixed (`project_`) and concatenated with an incremental value, for example `project_1.json` would be similar to the following Task sample json file itself. 

Once again the Project json files are stored in the users preferred storage, that is facilitated through the Blockstack GAIA storage methods. (The image should be selected by associated owned Tags)

```
{
   "title":"Fix a Pothole",
   "detail":"We need to fix the pot hole on E street",
   "symbol":"BTC",
   "address":"1LhbrBMnicrPYAouVyNTcSFBQjDrZBQ18G",
   "goal":"1.23",
   "contacts":{
      "website":"https://cryptocracy.io",
      "phone":"888-747-1337",
      "email":"admin@cryptocracy.io"
   },
   "coordinates":{
      "latitude":"42.951427",
      "longitude":"-123.364199"
   },
   "image":{
      "url":"url-to-img-uploaded-to-users-gaia-bucket"
   },
   "info":{
      "category":"Roads",
      "type":"Donation",
      "stage":"In Progress"
   },
   "completedtime":"",
   "createdtime":1533912654214,
   "archived":false,
   "v":"0.0.1",
   "id":"",
   "tags":[
      "tagURL1",
      "tagURL2",
      "tagURL3",
      "tagURL4",
      "tagURL5",
      "tagURLect"
   ],
   "tasks":[
      "taskURL1",
      "taskURL2",
      "taskURL3",
      "taskURL4",
      "taskURL5",
      "taskURLect"
   ]
}
```

***
