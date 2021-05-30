Parameters are passed to an `RssThrottle.FeedService` instance’s `ProcessAsync` method using an `RssThrottle.Parameters` object. 

The `RssThrottle.Parameters` class has a `.Parse(string querystring)` method, allowing you to parse these values easily from a URL. 

>  When used in a URL, parameters use **camelCase**.

### Required Parameters

#### Url

This is the URL of the input RSS or Atom feed.

#### When

See the [detailed guidance](When) and the examples below.

#### Mode

Either `Delay`, `Include` or `Exclude`.

In `Delay` mode, any new input feed items will be held until the next available day and/or time. For example, the following `When` value will result in input feed items being held back until 06:00 and 18:00 each day. 

```
*T0618
```

When 06:00 occurs, anything published up to that time will appear in the output feed. If a an item is subsequently published to the input feed at 06:01, it won’t be available in the output feed until 18:00.

In  `Include` mode, only input feed items published _within_ one-or-more windows of time are included in the output feed. For example, to include input feed items published between midnight on Monday to 6pm on Friday, the `When` value would be:

```
1T00-5T18
```

In `Exclude` mode, only input feed items published _outside_ one-or-more windows of time are included in the output feed. The same `When` notations are used as for `Include` mode, above.

### Optional Parameters

#### Timezone

The time zone to use when interpreting `When` values. 

Any [IANA Timezone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) is allowed - e.g. `Europe/London`. 

If this parameter isn't specified, the `UTC` timezone will be used.

#### Categories

This is an array of strings that will filters the input feed items by category. If this parameter isn’t specified, all input feed categories will be included in the output feed.

A category may be prefixed with with `!` to indicate it _shouldn’t_ include a category, for example to exclude boats, `!Boats`

Categories for _inclusion_ are treated as “**or**” conditions, for example, a querystring value of `Planes,Trains,Automobiles` is interpreted as “planes or trains or automobiles”.

Categories for _exclusion_ are treated as “**and**” conditions, for example `!Boats,!Bicycles` is interpreted as “not boats and not bicycles”.

Included and excluded categories can be mixed. Included categories will be processed _before_ excluded categories. 

For example, `!Boats,!Bicycles,Transport,Travel` would be interpreted as “include anything from the Transport and Travel categories in an initial short list, but then remove anything that is also categorised under Boats and Bicycles from that short list”.

#### EnforceChronology & Limit

`EnforceChronology` will sort input feed items by the published date in descending order if set to `true`.

`Limit` is a positive integer value and will mean that the input items added to the output feed will be limited to the first _n_ items appearing in the short list of input feed items. 

For the avoidance of doubt, the input feed items _aren’t_ sorted prior to the limit taking effect unless `EnforceChronology` is set to `true`. The original ordering in the input feed is used when this value isn’t set.

If a `Limit` value isn't specified, _all_ the available short list items will be returned.

### Read-Only Parameters

#### Hash

This provides a hash of the parameter values. This can be used to generate an identifier for the set of parameters that can then be used in an `ICache` implementation as part of a filename.