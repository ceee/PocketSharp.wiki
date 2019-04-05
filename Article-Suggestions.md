In PocketSharp v5 you can get suggestions for an article you have already saved in your pocket list:

```csharp
IEnumerable<PocketItem> items = await _client.GetSuggestions(
  string itemId,
  int count = 3, 
  string languageCode = "en"
);
```

```csharp
IEnumerable<PocketItem> items = await _client.GetSuggestions("1290187238", count: 5);
```