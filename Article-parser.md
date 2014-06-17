The Article View API by Pocket is private and therefore only accessible for users with granted permissions.<br>
You can request access [here](http://getpocket.com/developer/docs/v3/article-view).

As soon as you have access you can use the implementation by PocketSharp like the following:

#### 1) Provide the `parserUri` in the `PocketClient` constructor.

```csharp
PocketClient client = new PocketClient(
  consumerKey: "[YOUR-CONSUMER-KEY]",
  callbackUri: "[YOUR-CALLBACK-URI]",
  parserUri: new Uri("...") // insert the URI here
);
```

_This is the most important part to consider, as without the Uri you can't access the private endpoint._

#### 2) Make a request!

```csharp
Uri uriFromArticle = new Uri("http://frontendplay.com/story/4015/string-indexer-for-text-resources-in-nancy");
PocketArticle article = await client.GetArticle(uriFromArticle);
```

**GetArticle parameters**

* `Uri` **uri**<br>The article URI
* `bool` **includeImages**<br>_See private documentation_
* `bool` **includeVideos**<br>_See private documentation_
* `bool` **forceRefresh**<br>_See private documentation_