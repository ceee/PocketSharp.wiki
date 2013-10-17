All Modify methods accept either the itemID (as int) or a `PocketItem` as parameter.

Archive the specified item:

```csharp
bool isSuccess = await _client.Archive(myPocketItem);
```

Un-archive the specified item:

```csharp
bool isSuccess = await _client.Unarchive(myPocketItem);
```

Favorites the specified item:

```csharp
bool isSuccess = await _client.Favorite(myPocketItem);
```

Un-favorites the specified item:

```csharp
bool isSuccess = await _client.Unfavorite(myPocketItem);
```

Deletes the specified item:

```csharp
bool isSuccess = await _client.Delete(myPocketItem);
```