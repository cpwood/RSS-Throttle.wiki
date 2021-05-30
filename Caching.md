The `FeedService` constructor has an optional `ICache` parameter that allows you to provide the included [`BlobStorageCache`](https://github.com/cpwood/RSS-Throttle/blob/main/src/RssThrottle/BlobStorageCache.cs) implementation or your own custom `ICache` implementation. This is used in the `Delay` mode of operation only.

```csharp
var qs = req.QueryString.Value;

var blobServiceClient = new BlobServiceClient(Environment.GetEnvironmentVariable("RSS_CONN"));
var containerClient = blobServiceClient.GetBlobContainerClient("rss");

var service = new FeedService(new BlobStorageCache(containerClient));
var parameters = new Parameters();
parameters.Parse(qs);

var result = await service.ProcessAsync(parameters);

return new ContentResult
{
  Content = result.Content,
  ContentType = result.MimeType,
  StatusCode = (int)HttpStatusCode.OK
};
```

Caching can be used to improve performance - i.e. so you don't have to generate the output feed from scratch each time - and also to bring a little extra reliability to the handling of input feeds. 

Since RSS Throttle is very reliant on publication `datetime` values in the input feeds, and since not all content platforms publish *consistent*, *unchanging* publication date values, using a cache may mean you don't get *slightly* different content each time you generate the output feed and will also mean you don't get content "leaking through" during periods you want to be quiet.

If you'd like to write your own `ICache` provider, take a look at the [Azure Blob Storage provider](https://github.com/cpwood/RSS-Throttle/blob/main/src/RssThrottle/BlobStorageCache.cs) for inspiration.