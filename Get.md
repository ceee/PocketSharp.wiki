Get list of all items:

```csharp
List<PocketItem> items = await _client.Get();
// equivalent to: await _client.Get(RetrieveFilter.All)
```

Get a list with specific parameters (explanation in the [Pocket Docs](http://getpocket.com/developer/docs/v3/retrieve)):

```csharp
List<PocketItem> items = await _client.Get(
  State? state = null,
  bool? favorite = null,
  string tag = null,
  ContentType? contentType = null,
  Sort? sort = null,
  string search = null,
  string domain = null,
  DateTime? since = null,
  int? count = null,
  int? offset = null 
);
```

It's best to use parameters as _named parameters_, to avoid typing `null` values:

```csharp
List<PocketItem> items = await _client.Get(count: 10, offset: 20, sort: Sort.oldest);
```

Get item by ID:

```csharp
PocketItem item = await _client.Get("1298198");
```

Find items by a tag:

```csharp
List<PocketItem> items = await _client.SearchByTag("tutorial");
```

Find items by a search string.
<br>PocketSharp uses an internal search, which is significantly faster than the Search API by Pocket.

```csharp
List<PocketItem> items = await _client.Search("css");
```

Find items by a search string by already available items:

```csharp
List<PocketItem> items = await _client.Search(myPocketItemList, "css");
```

Get all tags:

```csharp
List<PocketTag> items = await _client.GetTags();
```

Get a filtered list:

```csharp
List<PocketItem> items = await _client.Get(RetrieveFilter.Favorite);
// returns favorites only
```

The RetrieveFilter Enum is specified as follows:

```csharp
enum RetrieveFilter { All, Unread, Archive, Favorite, Article, Video, Image }
```