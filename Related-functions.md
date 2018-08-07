The following information allow you to interact with the related tags from the Booru websites

(Please make not that feature isn't available for all Booru.)

GetRelated return an array of tags related to the one given. The first element of the array is the tag given.
```Cs
Task<Search.Related.SearchResult[]> GetRelated(string tag);
```

BooruSharp.Related.SearchResult is a structure containing the following datas:

- string name: Name of the tag
- uint count: Number of images existing with this tag