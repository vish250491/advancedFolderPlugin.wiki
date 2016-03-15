

#1. Architecture/Technology stacks:

* [BuildFire APIs](https://github.com/BuildFire/sdk/blob/master/scripts/buildfire.js)
* [AngularJS](https://docs.angularjs.org/guide)
* [angular-ui-tree] (https://github.com/angular-ui-tree/angular-ui-tree)

BuildFire will provide us with methods for fetching and updating information on the server. 
Advance Folder API will provide us with verification and streaming of the Advance Folder tracks.
In AngularJS, we will follow MVVM design pattern. 

Included methods of BuildFire’s API are 
* [buildfire.datastore](https://github.com/BuildFire/sdk/wiki/How-to-use-Datastore)
* [buildfire.imageLib](https://github.com/BuildFire/sdk/wiki/How-to-use-ImageLib)
* [buildfire.navigation](https://github.com/BuildFire/sdk/wiki/How-to-use-Navigation)
* [buildfire.spinner](https://github.com/BuildFire/sdk/wiki/Spinners)
* [buildfire.components.carousel](https://github.com/BuildFire/sdk/wiki/BuildFire-Carousel-Component)
* [buildfire.messaging](https://github.com/BuildFire/sdk/wiki/How-to-use-Messaging-to-sync-your-Control-to-Widget)

For more information refer to BuildFire Wiki.

Angular-Animate is the angularjs module that will help us on performing animations. Angular-Route is used to navigate to different view in app.


#2.  Standardization:

* **Lazy Loading**: We will use ngInfiniteScroll for lazy loading. We will fetch 15 items on every single hit. 

* **Caching**: Caching will be done by buildfire API mainly. It includes Image caching API buildfire.imageLib.

* **Refreshing**: Refreshing will be disabled for this plugin. We are using 
* **buildfire.datastore.onUpdate**: to subscribe to changes in buildfire database. Whenever there is change in the data, it will be updated in the widget/simulator.

* **Styling**: UI Design will be done using [BuildFire-Style-Helper-Documentation](https://github.com/BuildFire/sdk/wiki/BuildFire-Style-Helper-Documentation). It has pre build style classes that we can use to improve UX of the plugin.



#3. DataBase Model: 


Database model is not directly exposed to the user. BuildFire provides buildfire.datastore to fetch and update data on server. It is a black box for user. 

The database should be unique as appId,pluginId, instanceId, tag and obj. Here the composite key of appId and pluginId should be every single app.

The Database schema is as follows:
Tag Name - “AdvanceFolderInfo”

    {
    "content": {
    "carouselImages": [{
            "url": "",
            "title": "",
            "link": ""
        }],
        "body": "",
        "entity": [{
                "id": 1,
                "title": "folder1",
                link: ‘’ "items": [{
                    "id": 11,
                    "title": "folder1.1",
                    "items": [{
                        "id": 111,
                        "title": "plugin1.1.1",
                        "items": []
                    }]
                }, {
                    "id": 12,
                    "title": "plugin1.2",
                    "items": []
                }]
            }

        ],

        "design": {
            "itemListLayout": "",
            "bgImageMostDevices": "",
            "bgImageIphone": "",
            "bgImageIpad": "",
            "bgImageTablet": ""
        }
    }


#4. Front-end:

The plugin is divided into three main sections:

##a. Control Panel(CP) :
This will provide user with basic CRUD operations for the data to be shown on the widget section. 

CP is further divided into two sections:

###1 Content section
		



This section contains CRUD for carousel images to be shown on widget part. Images can be sorted manually. It also provides a “wysiwyg” text editor for body content. Last part is the “Plugin Details”, where a user can create a new folder and Add a new plugin instance.
On clicking create folder , user is asked to enter a title for newly created folder.
Created folder can be placed anywhere inside another folder. These folder list can be dragged and dropped for doing the same operation. Each item (folder ) can be deleted or moved upside hierarchy or downside hierarchy.


###2 . Design section



This section lets user to choose the appearance of the data in widget section.

There are two options to modify the look and feel of the widget:
Item List Layout
Item List Background Image


















c. Widget Panel(App): PENDING


#6. Unit Testing Framework and Test Runner:
	
Karma : A test runner.
Jasmine : A behavior-driven development framework for testing JavaScript code  mostly used in angularJS unit testing.

