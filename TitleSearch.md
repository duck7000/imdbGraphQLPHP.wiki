### Description of the working
You can use this class to search on imdb GraphQL API<br>
Search on specific titleTypes is also supported like MOVIE or TV<br>
Search on exact match is supported through a parameter<br>
Results are sorted on exact match first<br>
Only $searchTerm is mandatory, the rest of the parameters are optional<br>

### Calling the class

`$imdb = new \Imdb\TitleSearch();`<br>
`$results = $imdb->search($searchTerms, $types, $startDate, $endDate, $exactMatch);`<br>
Example:<br>
`$results = $imdb->search("wendy", "MOVIE,TV", "1955-01-01", "2000-01-01", true);`

### Config Option:
* $titleSearchAmount: 10 (this limits the search results, default: 10)

### Search parameters

* @param string $searchTerm: input search string including<br>
* @param string $types: input wanted titleTypes like MOVIE or MOVIE,TV (separate by comma)<br>
* @note $types, default: null (search within all supported titleTypes)<br>
* @note $types possible values:<br>
>       MOVIE
>       MUSIC_VIDEO
>       PODCAST_EPISODE
>       PODCAST_SERIES
>       TV
>       TV_EPISODE
>       VIDEO_GAME
* ReleaseDate: Search on specific start and/or end date. Dates must be in iso form like this: '1950-01-01' (year-month-day)<br>
>              @param string $startDate: if provided search start at this date until present date (1950 - present date)
>              @param string $endDate: if provided search start at this date and earlier (1955 - older)
>              If both $startDate and $endDate are provided search will be limited within this date period
>              If no $startDate or $endDate is provided search within all dates is used<br>
* @param bool $exactMatch: true: only return results if exactly match searchTerm, default: false

### Results

@return array
>     [0]
>         [imdbid]             string|null      imdbid from the found title
>         [originalTitle]      string|null       originalTitle from the found title
>         [title]              string|null       title from the found title
>         [year]               string|null       year or year span from the found title
>         [movietype]          string|null       titleType from the found title
>         [imgUrl]             string|null       image url from the found title