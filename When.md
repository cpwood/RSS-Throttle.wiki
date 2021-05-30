These values are an important basic unit of how RSS Throttle works. They use a combination of day numbers (1-7) and hour numbers (00-23) either side of a “T”.

### Brief Examples

* Monday at 3pm: `1T15`
* Monday at 3pm and Saturday at 10am: `1T15,6T10`
* Monday, Tuesday, Wednesday, Thursday and Friday at 6pm: `1:5T18`
* Monday and Thursday at 4pm: `14T16`
* Every hour on Wednesday and Thursday: `34T*`
* Every day at 9am: `*T09`
* From midnight on Monday until 3pm on Friday, then from 3pm until 6pm on Saturday and Sunday: `1T00-5T15,6T15-6T18,7T15-7T18`

### Conventions

`When` values have the following notation:

```
<day(s)>T<hour(s)>
```

* Days are numeric values between `1` and `7` with Monday being `1` and `7` being Sunday.
* Hours are two-digit numeric values between `00` meaning midnight and `23` meaning 23:00 / 11pm.

```
1T15			Monday at 3pm
5T09			Friday at 9am
```

* Multiple values can appear either side of the `T`:

```
135T10		Monday, Wednesday and Friday at 10am
1T091218		Monday at 9am, 12pm and 6pm
12T1218		Monday and Tuesday at 12pm and 6pm
```

*  `*` can be used for Days or Hours and means “every day” or “each hour”.

```
*T15			Every day at 3pm
1T*			Monday at each hour
*T*			Every day at each hour
```

* Ranges of discrete values can be used for both Days and Hours using the `:` symbol. 

```
1:3T06		Monday, Tuesday and Wednesday at 6am
1T15:18		Monday at 3pm, 4pm, 5pm and 6pm
```

* Multiple `When` values can be presented by separating the values with commas.

```
1T15,3T18		Monday at 3pm and Wednesday at 6pm
```

* Windows of time can be expressed for `Include` and `Exclude` modes using the `-` symbol between two `When` values. NB: a **single value** must exist either side of `T` in this scenario.

```
6T00-1T00		From midnight on Saturday to midnight on Monday
```

* Day and Hour values are interpreted according to the UTC timezone, unless an alternative timezone is presented using a `Timezone` parameter.
* Minutes are _not_ supported.