REST interface version 0.3 to serve crawled articles and tweets, all the articles are indexed by the semantic third party API. Keywords are taken from NASA-STI Subject and Category Guides:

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

#### Example of keywords related to an article
Follow the `keywords_url` property:
```
GET /visualize/articles/?api=true&url=http://www.esa.int/Our_Activities/Launchers/Launcher_Technology/Materials_structure_and_stages

["friction stir welding"]
```
Main properties are: 
* `title`: title of the article
* `url`: url of the article
* `abstract`: abstract (if present, else "" void string)
* `keywords_url`: (url to the array of keywords connected to this article)
* `stored`: (date-time of storage)
* `published`: (date-time of publishing, else null)

The `next` property is the link to the next page (each page 25 articles).

NOTE: 
* entries with no abstract nor title are media and links
* entries with an id (integer) as title are tweets, content of the tweet is in abstract
* the rest are plain articles as in the example
