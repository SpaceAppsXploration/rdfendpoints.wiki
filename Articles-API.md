REST interface version 0.3 to serve paged articles tweets and media. All the articles are indexed by keywords. Keywords are taken from NASA-STI Subject and Category Guides.

#### Urls

* JSON API: http://hypermedia.projectchronos.eu/visualize/articles/?api=true
* HTML page: http://hypermedia.projectchronos.eu/visualize/articles/

#### Example of paged articles
```
GET /visualize/articles/?api=true
{
    "articles": [
        {
            "title": "Materials, structure and stages / Launcher Technology / Launchers ...",
            "url": "http://www.esa.int/Our_Activities/Launchers/Launcher_Technology/Materials_structure_and_stages",
            "abstract": "composite structures; friction stir welding; improvements in stage "            
			"keywords_url": "http://hypermedia.projectchronos.eu/visualize/articles/?api=true&url=http://www.esa.int/Our_Activities/Launchers/Launcher_Technology/Materials_structure_and_stages",
            "stored": "2015-09-01T17:07:55",
            "published": null
        },
        ...
     ]
     "next": "http://hypermedia.projectchronos.eu/visualize/articles/?api=true&bookmark=CjISLGoQZX5jaHJvbm9zdHJpcGxlc3IYCxILV2ViUmVzb3VyY2UYgICAgKvLgQgMGAAgAA=="
}
```
In the JSON structure, high level properties:
* `articles`: the array of the articles/tweets/media/links, each element is an *Article object*
* `next`: the link to the next page of 25 articles

Properties in any *Article object*: 
* `title`: title of the article
* `url`: url to the article
* `abstract`: abstract (if present, else `""` void string)
* `keywords_url`: url to the array of keywords connected to this *Article object*, `[]` if no keyword
* `stored`: date-time of storage, `ISO 8601` format
* `published`: date-time of publishing `ISO 8601` format, else `null`

The `next` property is the link to the next page (each page 25 articles).

#### Example of keywords related to an article
Follow the `keywords_url` property in any *Article object*:
```
GET /visualize/articles/?api=true&url=http://www.esa.int/Our_Activities/Launchers/Launcher_Technology/Materials_structure_and_stages

["friction stir welding"]
```
To get the keywords related to that object.



NOTE: 
* entries with no abstract nor title are media and links
* entries with an id (integer) as title are tweets, content of the tweet is in abstract
* the rest are plain articles as in the example
