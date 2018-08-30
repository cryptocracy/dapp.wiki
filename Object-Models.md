# sample Tag

Info: Tags, the file names are prefixed epoch timestamps. for example `tag_1533912625383.json` would be similar to the following sample tag json itself. (The associated image uploaded image would be `image_1533912625383.png`.). 

FYI: it has a BTC address on the Tag, to enable a $ tip back to the discoverer of the Point of Interest, for example tipping the user who pointed out the Pot Hole.

Note: `image_1533912625383.png` and the `tag_1533912625383.json` files are stored in the users preferred storage, thats facilitated through the Blockstack GAIA storage methods. 

In our example the `tag_1533912625383.json` should also be appended into a master `my_tags.json` file specific to the user and the tags component. This is what we will index against into our postgres db, to form our searchable content.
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
   "limit": false,
   "v":"0.0.1",
   "id":""
}
```

***

# sample Task

Info: Tasks, the file names are prefixed epoch timestamps. for example `task_1533012828889.json` would be similar to the following sample task json itself. 

FYI: it has a BTC address and amount on the Task, to enable a payout request per Task, for example user might need to be paid to accomplish a particular objective as described in the Task.

Note: `task_1533012828889.json` file would stored in the users preferred storage, thats facilitated through the Blockstack GAIA storage methods. 

In our example the `task_1533012828889.json` should also be appended into its relative master `my_tasks.json` file, that is specific to the user and the tasks component. This is what we will index against into our postgres db, to form our searchable content.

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

Info: Projects, the file names are prefix + epoch timestamps. for example `project_1533912654214.json` would be similar to the following sample project json itself. (The associated image uploaded image would be `image_1533912654214.png`.). 

FYI: it has a BTC address on the Project, to enable a donation to the Project directly.

Note: `image_1533912654214.png` and the `project_1533912654214.json` files are stored in the users preferred storage, thats facilitated through the Blockstack GAIA storage methods. 

In our example the `project_1533912654214.json` should also be appended into a master `my_projects.json` file specific to the user and the tags component. This is what we will index against into our postgres db, to form our searchable content.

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
      "stage":"In Progress",
      "color":"C4FAFF"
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
