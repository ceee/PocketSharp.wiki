PocketSharp 3.0 added the `SendActions` method, which allows you to send multiple actions at once, as specified in the [Pocket API /send endpoint](http://getpocket.com/developer/docs/v3/modify).

The signature looks like the following:

```csharp
Task<bool> SendActions(List<PocketAction> actions)
```

### List of actions

**add, archive, readd, favorite, unfavorite, delete, tags_add, tags_remove, tags_replace, tags_clear, tags_rename**

Please check the [Pocket docs](http://getpocket.com/developer/docs/v3/modify) for further explanation on how to use the `PocketAction` parameters.