The Articles app is a Browser and Android app to let users read and search the Web Resources stored in the Google datastore. In this way the user can read and explore articles and media using a tagging system based on technical keywords.

* Android app: it's a [native Android app](https://github.com/SpaceAppsXploration/android-xpreader)
* Browser app: it's a [BackBoneJS app](https://github.com/SpaceAppsXploration/xploration-client)

Both apps relies on the [Articles JSON API](https://github.com/SpaceAppsXploration/rdfendpoints/wiki/Articles-API) that serves the data in a compelling format. 

#### Resources:
* The data: [Articles API](http://hypermedia.projectchronos.eu/visualize/articles/?api=true)
* A mockup of the [Android app to take inspiration from](https://github.com/SpaceAppsXploration/android-xpreader/blob/master/README.md)
* A collection of graphic resources from our designers (icons, pictograms, fonts, palettes, videoanimations. To access this stuff, request the access to [this drive folder](https://drive.google.com/a/network.rca.ac.uk/folderview?id=0B1_yaR5rwjVVbF9lWTlCblRLU1U&usp=sharing)) 

#### Objectives:
* Improve the API about usability/documentation/user experience
* Develop a BackBoneJS app to navigate the data

#### Phase One:
* Discuss and design a UI to perform reading and exploring on the data (similar to the Android app?)
* Implement a basic working prototype of a BackBoneJS app

#### Phase Two:
* Improve the interaction and graphic experience with dynamic SVG (p5js.org and d3js.org)

EDITED: 
Basically, the user should:
* read the articles' headlines, with possibility to click the url in there, and see the related keywords (25 articles at time/per page)
* search for keyword (with an autocompletion search field?) in different pages
* search for words in the headlines or abstract (only for the 25 visualized articles in the page)
* extra feature: some articles/tweets have children entities (image, video or link), find the way to show these relations
