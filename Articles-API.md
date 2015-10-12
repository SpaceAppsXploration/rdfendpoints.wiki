REST interface **version 0.4** to serve paged articles tweets and media. All the articles are indexed by keywords. Keywords are taken from NASA-STI Subject and Category Guides.

#### Urls

**Articles Endpoint:**
* returns a object containing articles (Web resources) paged in batch of 25 objects
* url: http://hypermedia.projectchronos.eu/articles/v04/
* parameter: `?url` > a url (resource) from which to retrieve the related keywords
* parameter: `?bookmark` > a key to retrieve a batch of 25 objects
* parameter: `?type_of` > a string to set which type of article to filter, see possible choices in properties description below

**Keywords Endpoint:**
* returns a object containing keywords related to a given Web resource 
* url: http://hypermedia.projectchronos.eu/articles/v04/keywords
* parameter: `?keyword` > a keyword from which to retrieve the related articles

#### Example of paged articles
```
GET /articles/v04/

{
    "articles": [
    {
        "in_graph": false,
        "uuid": 5372206297120768,
        "title": "10 Years of Haumea",
        "url": "http://www.universetoday.com/121759/10-years-of-haumea/",
        "abstract": "Remember the neat tidy solar system of the 20th century? As a child of the 1970s, we remember orderly planets, with circular orbits punctuated by the occasional asteroid or comet. They say ignorance is bliss, and the modern astronomical age of discovery in the 21st century has since revealed a cosmic terra incognita in our [?]",
        "keywords_url": "http://hypermedia.projectchronos.eu/articles/v04/?url=http://www.universetoday.com/121759/10-years-of-haumea/",
        "stored": "2015-09-17T01:09:01",
        "published": "2015-09-16T12:47:32",
        "type_of": "feed"
    },
    ...
    ],
    "next": "http://hypermedia.projectchronos.eu/articles/v04/?bookmark=CjISLGoQZX5jaHJvbm9zdHJpcGxlc3IYCxILV2ViUmVzb3VyY2UYgICAgK-8gQgMGAAgAA=="
}

```
In the JSON structure, high level properties:
* `articles`: the array of the articles/tweets/media/links, each element is an *Article object*
* `next`: the link to the next page of 25 articles, containing the `?bookmark` parameter to the next page

Properties of each *Article object* in the 'articles' array: 
* `title`: title of the article
* `url`: url to the article
* `abstract`: abstract (if present, else `""` void string)
* `keywords_url`: url to the array of keywords connected to this *Article object*, responds `{ "keywords": [] }` if no keyword
* `stored`: string for date-time of storage, `ISO 8601` format
* `published`: string for date-time of publishing `ISO 8601` format, else `null`
* `uuid`: the id of the indexed resource
* `in_graph`: a boolean stating if the object is present in the Graph API
* `type_of`: a string representing the type of the article: 
```
possible choices: ['feed', 'tweet', 'media', 'link', 'pdf', 'paper', 'fb', 'movie']
articles > objects with 'type_of': 'feed'
tweets > objects with 'type_of': 'tweets'
FB posts > objects with 'type_of': 'fb'
images > children resources of another object: 'type_of': 'media'
links > children resources of another object: 'type_of': 'link'
youtube documentary > 'type_of': 'movie'
PDF > 'type_of': 'pdf'
```
The `next` property is the link to the next page (each page 25 articles).

#### Example of keywords related to an article
Follow the `keywords_url` property in any *Article object*:
```
GET /articles/v04/?url=http://phys.org/news/2015-09-limits-lensless-imaging.html"
{
    "keywords": [
        {
            "related_urls": "http://hypermedia.projectchronos.eu/articles/v04/keywords?keyword=ultraviolet radiation (space)",
            "slug": "ultraviolet+radiation+(space)",
            "value": "ultraviolet radiation (space)"
        }
    ],
    "url": "http://phys.org/news/2015-09-limits-lensless-imaging.html",
    "uuid": 1423523452382345
}
```
to get an object containing the reference to the _Article object_ and the keywords related.
In the JSON structure, high level properties:
* `keywords`: the array of keywords related to the given *Article object*
* `url`: the url of the the indexed resource
* `uuid`: the id of the indexed resource

Properties of each *Keyword object* in the 'keywords' array:
* `value`: the string representing the keyword
* `slug`: the string slugified (+ instead of whitespaces, keywords can contain only letters, whitespaces and rounded parenthesis)
* `related_urls`: link to other resources having the same keyword associated

#### Notes 
* entries with no abstract nor title are media or links
* entries with an id (integer) as title are tweets or FB posts, content of the message is in abstract. FB posts are `type_of`: `fb`.
* the rest are plain articles as in the example above

#### API Description: YAML file
Swagger.io documentation (see [specs of Swagger](http://swagger.io/specification))

---to be added---

#### TO-DO

##### Version 0.3
Old version, single endpoint: 
* returns `articles` array 
* and `keywords` using the `url` parameter.

##### Version 0.4
Actual version:
* Endpoint for searching by keyword added to v0.3

##### Version 0.5
_EDITED:_ Add ancestorship (media and links children of articles)<br/>
_EDITED:_ Add endpoint to fetch a single article<br/> 
Improved pagination
Use id instead of urls

##### Version 0.6
Sorting