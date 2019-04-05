Get trending articles:

```csharp
IEnumerable<PocketItem> items = await _client.GetTrendingArticles(count: 20, languageCode: "en");
```

Get trending topics:

```csharp
IEnumerable<PocketTopic> topics = await _client.GetTrendingTopics(languageCode: "en");
```