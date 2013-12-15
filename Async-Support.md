All public methods, which communicate with the Pocket servers are asynchronous. So they should be called with the preceding `await` keyword, and the encapsulated method marked with `async`.

_In PocketSharp versions < 1.0.0 all methods lacked async support and were blocking._

### Cancellation Token

All public methods implment a `cancellationToken` as parameter since v3.0, which can be used to cancel running requests.