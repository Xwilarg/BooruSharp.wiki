As said before, there are actually 7 Booru available, you can instantiate them like that:
```Cs
new BooruSharp.Booru.E621();
new BooruSharp.Booru.Gelbooru();
new BooruSharp.Booru.Konachan();
new BooruSharp.Booru.Lolibooru();
new BooruSharp.Booru.Rule34();
new BooruSharp.Booru.Safebooru();
new BooruSharp.Booru.Yandere();
```

If you want to use a Booru that isn't listed before, you can also instantiate a customBooru
For example, let's say we want to create a custom Booru using Gelbooru website:
```Cs
new BooruSharp.Booru.Custom.CustomBooru("https://gelbooru.com/index.php?page=dapi&s=post&q=index", 20000, false);
```
The first argument must be the link to the Booru.
It must lead to the API in XML format (not JSON)

The others arguments are optional, the second one is the number of image max.
For example in Gelbooru, going further than the image 20000 in the API would result in an error, even if there are way more images available. By default, it's set to null, meaning that there is no maximum.

The last argument must be set to true if you want to disable the verification check, by default when creating a custom Booru, the library will check if it can get the number of posts available.
If it can't, that mean the link isn't valide.