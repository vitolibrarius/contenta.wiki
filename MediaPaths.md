# Media Paths

An application like contenta is all about various media artifacts.  The content (CBZ) is one obvious item, but other elements like issue and series thumbnails, or character and publisher icons.  The question is where and how to store these artifacts.  Naturally there several options available, well actually, there are 2 worth considering.

1. Store media in the database as blob(s)
2. Store media on the filesystem

## Database

This seems like an appealing option, but it has some negatives.  Clearly storing artifacts that are large (1Mb -> 100Mb or more) would suck.  My current test set of CBZ files average about 40Mb but I am also testing with some files that are over 500Mb.  Placing these into a database for a project like this introduces far to much overhead.

What about smaller artifacts.  Thumbnails, icons .. items sized under 50Kb, many of them under 5Kb.  That could work, although it introduces some complexity and displaying the artifacts will require a database hit (caching the artifact will help)

## Filesystem

Storing all content on the filesystem seems pretty straight forward, but also has some issues.  Lets start with the basic plan.  We have an artifact named 
>  green lantern new guardians 006 2012 (2 covers).cbz

breaking the file down we have

    Series: Green Lantern: New Guardians
    Issue:  006
    Year:   2012

Query [ComicVine][guardians] and we also have

    Publisher: DC Comics
    Issue Name: Rage of Angels

### Initial Design

So there will be artifacts for the publisher, series and publication.  My initial design might be
<pre>
+ media root
+ -- DC Comics
|   + -- PublisherIcon.png 
|   + -- Green Lantern New Guardians
|       + -- SeriesIcon.png 
|       + -- 2012
|           + -- 006
|               + -- Green Lantern New Guardians - 006 - 2012.cbz
|               + -- IssueIcon.png 
|               + -- IssueThumbnail.png 
|           + -- 007
|               + -- Green Lantern New Guardians - 007 - 2012.cbz
|               + -- IssueIcon.png 
|               + -- IssueThumbnail.png 
|           ...
+ -- Marvel
+ ..
</pre>

That's not bad, but lets examine potential issues.  Starting at the top, suppose the user renames `DC Comics` as `DC: Comics` or just `DC`.  Not to bad, we just have to rename teh directory .. except suppose they use a unicode character that is unsupported by the filesystem (is that an issue anymore?) like a `:` on MacOSX.  So we have to translate the publisher name `DC: Comics` to `DC_ Comics` or even `DC-Comics` or `dc-comics`.  So do we sanitize the name _every_ time we want to use it?  Or do we store it in the publisher table?  Do we store the sanitized _publisher_ path in the _series_ record as well?  Or is the series path dependent on the _publisher_ record?  This means to find the issue data we have to hit the database for the entire tree (issue->series->publisher).  A full path can be described as 

``` [Config Media Root] / [Publisher->path] / [Series->path] / [Series->year] / [Issue->num] / [Issue->name] ```

### Interaction

All this is based on the presumption the user will interact with the media database in some direct way instead of using only the Contenta application.  I have to admit I have done this, but as the project matures I do it less and less.  Most of my interaction with the media data is to validate the code is properly storing content.  But lets examine a simpler solution that does not use any user editable data to constuct paths.  For this scheme we will use the database generate primary key for each record to create a unique media bucket.  Using the example above we have

| Record | Name | id |
|---|---|---|
| publisher | DC Comics | 6 |
| series | Green Lantern New Guardians | 57 |
| issue | 006 - Rage of Angels | 6397 |

Well obviously `id` values are only unique for the table they are used, so lets also use that for buckets.  Next the value for the issue is getting high.  Assuming there are actually 6397 issue artifacts, that means 6397 directories, which is starting to get to a level that could be a problem.  What about adding a hash of the `id` to create a partion bucket.  If we convert the `id` to hex then we get `18fd`.  Which is helpful, but lets limit our hash buckets to 256 (buckets 00 -> FF) by modulo with 256.  Using these 256 buckets, each bucket will slowly fill in the order of ```Num Items / 256```.  So for 10,000 items, each bucket will have a maximum of 39 sub-items.  To get 256 sub-items, we need ```256 * 256 = 65,536```, but the buckets won't really be an issue until the sub-items start hitting the multiple thousands.  So for 4,096 sub-items, we need a total of ```256 * 4096 = 1,048,576```  That's a lot of comics.

| id | Hex | id % 256 | Hex(id % 256)|Hash|Sample Path|
|--:|:-:|--:|:-:|---|---|
|1|1|1|01|`/01/1/` |`publisher/01/1/` |
|568|238|58|3a|`/3a/568/` |`series/3a/568/` |
|1135|46f|115|73|`/73/1135/` |`character/73/1135/` |
|1702|6a6|172|ac|`/ac/1702/` |`character/ac/1702/` |
|2269|8dd|229|e5|`/e5/2269/` |`publisher/e5/2269/` |
|2836|b14|31|1f|`/1f/2836/` |`character/1f/2836/` |
|3403|d4b|88|58|`/58/3403/` |`character/58/3403/` |
|3970|f82|145|91|`/91/3970/` |`publisher/91/3970/` |
|4537|11b9|202|ca|`/ca/4537/` |`series/ca/4537/` |
|202|ca|202|ca|`/ca/202/` |`publication/ca/202/` |
|457|1c9|202|ca|`/ca/457/` |`publication/ca/457/` |
|967|3c7|202|ca|`/ca/967/` |`publication/ca/967/` |
|1222|4c6|202|ca|`/ca/1222/` |`publication/ca/1222/` |
|2242|8c2|202|ca|`/ca/2242/` |`publication/ca/2242/` |
|3007|bbf|202|ca|`/ca/3007/` |`publication/ca/3007/` |
|3517|dbd|202|ca|`/ca/3517/` |`publication/ca/3517/` |
|3772|ebc|202|ca|`/ca/3772/` |`publication/ca/3772/` |
|9073|2371|148|94|`/94/9073/` |`series/94/9073/` |
|9640|25a8|205|cd|`/cd/9640/` |`series/cd/9640/` |

So, given a table name and an ID value and some idea of the desired content, we don't even have to hit the database.  For example, an image link in the site might be

  ```<img src='/contenta/Image/thumbnail/publication/967' />```

which we can translate into the file content as

  ```[media root]/publication/ca/967/Thumbnail.png```
  
## Conclusion

I started down the path of using meaningful path structures, but as I progressed the complexity of managing those paths when user entered values changed pushed me to this solution.  I'm going to migrate in this direction and see how it effect performance and design. YMMV.



[guardians]: http://www.comicvine.com/green-lantern-new-guardians-6-rage-of-angels/4000-316564/