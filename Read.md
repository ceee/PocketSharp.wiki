PocketSharp 2.0 implements a new **Reader API**.

This API does _not _use the official (and private) Article View API by Pocket. It is based on a custom PCL port of NReadability and SgmlReader, which are included in the solution.

### What's it all about?

The Reader API extracts the main content of a website and returns the extracted content as HTML and it's associated title (which should already be available in the `PocketItem`).

This content can be encapsulated in a `<body>`-Tag and displayed as a readable website with a custom CSS (it's up to you!).

### Implementation

As with all PocketSharp implementations you have to require the main namespace and it's model namespace:

```csharp
using PocketSharp;
using PocketSharp.Models;
```

The `PocketReader` is a seperated class with it's own `HttpClient`. Create an instance of it:

```csharp
PocketReader reader = new PocketReader();
```

`PocketReader` needs a `PocketItem` as a parameter to correctly identify its `ID` and `Uri`. With this requirement you can successfully query for an articles content.<br>
Don't forget exception handling in case a website is down or not accessible.

```csharp
PocketArticle article;

try
{
  article = await reader.Read(myPocketItem);
  // PocketArticle: {
  //   int PocketItemID
  //   string Content
  //   string Title
  //   string NextPageUrl
  // }
}
catch (PocketException exc)
{
  // handle exception
}
```