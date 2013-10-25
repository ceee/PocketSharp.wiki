The Pocket API supports retrieval of a simple statistics object, which returns item statistics for the current authenticated user.

```csharp
PocketStatistics statistics = await client.GetUserStatistics();
// PocketStatistics: [CountAll], [CountRead], [CountUnread]
```

There is also a method available (since 2.1.0), which supports retrieval of the **API usage limits** of the currently used Consumer Key:

```csharp
PocketLimits limits = await client.GetUsageLimits();
// PocketStatistics: 
//  [RateLimitForConsumerKey]
//  [RemainingCallsForConsumerKey]
//  [SecondsUntilLimitResetsForConsumerKey]
//  [RateLimitForUser]
//  [RemainingCallsForUser]
//  [SecondsUntilLimitResetsForUser]
```