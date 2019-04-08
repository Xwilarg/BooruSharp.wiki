HaveRelatedAPI return if the Booru have access to the tag related API
```Cs
bool HaveRelatedAPI();
```

HaveWikiAPI return if the Booru have access to the wiki API
```Cs
bool HaveWikiAPI();
```

HaveCommentAPI return if the Booru have access to the comment API
```Cs
bool HaveCommentAPI();
```

HaveTagByIdAPI return if the Booru can search tags by id
```Cs
bool HaveTagByIdAPI();
```

CheckAvailability() return if the Booru is currently available (throw a System.HttpRequestException if isn't)
```Cs
void CheckAvailability()
```