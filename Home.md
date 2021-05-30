RSS Throttle is a .NET Core 3.1 Nuget package that allows you to control the timing and scope of an RSS or Atom feed. You can use it to:

* delay new content so it's not delivered until a day and time that suits you;
* limit the number of new items you receive;
* filter content by category - either narrowing the content to categories you care about, or removing the content in categories you don't care about; or
* only deliver content that was published in a specific window of time.

You can use this library to create your own RSS throttling service in an [Azure Function](https://github.com/cpwood/RSS-Throttle/tree/main/src/AzureFunction) in just a few minutes and for very little money!

## Use Case

Combined with a good feed reader, you can use this setup to live a less distracting life, freeing yourself from push notifications and compulsive refreshes for new content. I'd become reliant on Twitter for this kind of content; I've now eliminated my use of Twitter altogether.

Here are some examples of how I use RSS Throttle with [Reeder](https://reederapp.com/) app:

* to give me the top 5 news stories from the [Guardian](https://www.theguardian.com/) RSS feed at 6am and 8pm each day, combined with removing any other news apps from my phone;
* to give me new content about my hobbies, but held back until 12pm and 8pm at weekends when I have more free time;
* to give me sports news between Monday to Friday at 06:00 and 20:00, but not to give my any weekend stories because I can’t always watch games live and don’t want to know the scores.

## Quick Start

Install the `RssThrottle` package as follows:

```
Install-Package RssThrottle
```

Then, in a web application or Azure Function, do something like this:

```csharp
var qs = req.QueryString.Value;
var service = new FeedService();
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

Finally, make a request similar to the following:

```
GET https://site.net/api/feed?url=https://www.theguardian.com/uk/rss&when=*T0620&Mode=Delay&limit=5&timezone=Europe/London
```

Please take a moment to understand more about the available [parameters](Parameters), especially "[When](When)" parameters which are core to controlling timing.

You can also improve the performance and reliability of the `FeedService` using [caching](Caching).

A few common problems and scenarios are also described on the [Tips](tips) page. 
