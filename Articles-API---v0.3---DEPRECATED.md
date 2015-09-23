This version is the old one, see [version 0.4](https://github.com/SpaceAppsXploration/rdfendpoints/wiki/Articles-API)

REST interface version 0.3 to serve paged articles tweets and media. All the articles are indexed by keywords. Keywords are taken from NASA-STI Subject and Category Guides.

#### Urls

* JSON API: http://hypermedia.projectchronos.eu/articles/?api=true
* HTML page: http://hypermedia.projectchronos.eu/articles/

#### Example of paged articles
```
GET /articles/?api=true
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

Properties of each *Article object* in the 'articles' array: 
* `title`: title of the article
* `url`: url to the article
* `abstract`: abstract (if present, else `""` void string)
* `keywords_url`: url to the array of keywords connected to this *Article object*, `[]` if no keyword
* `stored`: string for date-time of storage, `ISO 8601` format
* `published`: string for date-time of publishing `ISO 8601` format, else `null`

The `next` property is the link to the next page (each page 25 articles).

#### Example of keywords related to an article
Follow the `keywords_url` property in any *Article object*:
```
GET /articles/?api=true&url=http://www.esa.int/Our_Activities/Launchers/Launcher_Technology/Materials_structure_and_stages

["friction stir welding"]
```
to get the keywords related to that object.

#### Notes 
* entries with no abstract nor title are media or links
* entries with an id (integer) as title are tweets, content of the tweet is in abstract
* the rest are plain articles as in the example

#### API Description: YAML file
Swagger.io documentation (see [specs of Swagger](http://swagger.io/specification))
```
swagger: '2.0'
info:
  title: Articles API
  description: A REST service that provides space-related blog articles, indexed by keywords
  version: 0.3.0
host: hypermedia.projectchronos.eu
schemes:
  - http
basePath: /
produces:
  - application/json
paths:
  /articles/:
    get:
      summary: An array of Article objects and pagination
      description: |
        The Articles endpoint returns a JSON object containing 
        an array of 'articles' and a 'next' property for pagination.
      parameters:
        - name: api
          in: query
          description: defines the output format, if true the format is JSON
          required: true
          type: boolean
        - name: bookmark
          in: query
          description: defines pagination, see the 'next' property in the higher level of the data structure
          required: false
          type: string
        - name: url
          in: query
          description: if 'url' is set, the keywords related to that url are provided instead of the articles
          required: false
          type: string
      tags:
        - Articles
      responses:
        '200':
          description: An array of 'articles' and a link to pagination ('next')
          schema:
            type: object
            items:
              $ref: '#/definitions/Articles'
        default:
          description: Unexpected error
          schema:
            $ref: '#/definitions/Error'
```

#### Design Notes

_HATEOAS:_ The API was designed to have a [HATEOAS](https://en.wikipedia.org/wiki/HATEOAS) (hypermedia) approach.
Speaking easy: the client can find links inside the JSON objects and follow them to reach new view/endpoints of the API; the JSON not only carries chunks of information about what the client requested, but carries also pointers (urls) to connected resources.<br/>
The resources are not mapped 1-to-1 (one object in the db - one view) and a single endpoint can lead to different views.(in our case the /articles/ endpoint provides the articles and the keywords, by letting the user follow a link). In this way the client can 'follow a path' visiting consecutive urls it finds in the responses.
This implies that the client doesn't strictly knows all the endpoints since the beginning, but it can find them exploring the properties in the response.<br/>
In general the API was not designed for a 'traditional' way of consumption, but to let the navigation of the information to be more dynamical than just calling urls and receiving a response, but using the urls in the response (this approach is heavily used in the GH API for example, where you can find links to different endpoints in the same response) as hyperlinks.


#### TO-DO

##### Version 0.3
Actual version, single endpoint: 
* returns `articles` array 
* and `keywords` using the `url` parameter.
* the API doesn't express ancestorship

First prototype of the app should be implemented using this version. 

##### Version 0.4
Endpoint for searching by keyword

##### Version 0.5
_EDITED:_ Add ancestorship (media and links children of articles)<br/>
_EDITED:_ Add endpoint to fetch a single article<br/> 
Improved pagination

##### Version 0.6
Sorting
