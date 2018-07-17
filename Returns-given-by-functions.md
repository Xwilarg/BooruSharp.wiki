GetImage and GetRandomImage both return a BooruSharp.Search.SearchResult.

It is a struct containing various informations about the images:

- string fileUrl: URL to the image found
- string previewUrl: A preview of the image found
- BooruSharp.Search.Rating rating: the rating of the image (Safe, Questionable, Explicit)
- string[] tags: The list of all the tags on the image