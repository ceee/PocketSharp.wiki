The PocketClient can call a user defined action before every request:

```csharp
Pocket.PreRequest = (endpoint =>
{
  Debug.WriteLine("Request on endpoint: " + endpoint);
  // do whatever you want here
});
```

### Debugging information

If you want to get the **last response headers and body** you can read the public properties `lastHeaders` and `lastResponseData`.