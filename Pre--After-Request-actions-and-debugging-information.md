The PocketClient can call a user defined action before and after every request:

```csharp
Pocket.PreRequest = (endpoint =>
{
  Debug.WriteLine("Request on endpoint: " + endpoint);
  // do whatever you want here
});
```

```csharp
Pocket.AfterRequest = (responseString =>
{
  Debug.WriteLine("Raw JSON response is: " + responseString);
});
```

### Debugging information

If you want to get the **last response headers and body** you can read the public properties `lastHeaders` and `lastResponseData`.