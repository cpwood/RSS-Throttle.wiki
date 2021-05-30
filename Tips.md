## Output feed titles, descriptions, copyright, etc

These will be copied over from the input feed.

## Missing input feed items

If the content provider’s input feed only contains 10 items, but they publish 20 items per day and you delay content to a single point in the week, you’ll miss out on most input feed items during that week.

RSS Throttle isn’t a miracle-worker and doesn’t cache input feed items. When it’s gone from the input feed, it’s gone forever.

## Including/Excluding and Delaying on the same input feed

It’s not possible to undertake two different `Mode` values against the same feed - I.e. you **can’t** do this:  `mode=Exclude,Delay`.

A workaround is to have a first `Exclude` feed and use its output as the input for a `Delay` feed.