### Description of the working
You can use this class to make advanced searches on imdb GraphQL API

The default parameters are all empty as you need to provide search input.<br>
Calling advancedSearch Without any parameters an empty array is returned<br>
At least one parameter of those types: ($genres, $types, $creditId) has to be provided!<br>

### Calling the class

`$imdb = new \Imdb\TitleSearchAdvanced();`<br>
`$results = $imdb->advancedSearch($genres, $types, $creditId, $startDate, $endDate);`

### Options
There are 3 fixed options:<br>
Results: 250<br>
SortBy: POPULARITY<br>
SortOrder: ASC<br>
Those options will possibly be added to the config but for now it will do<br>

### Search parameters

* genres: search on specific genres (can be more then one, separate by ,) (Horror,Action etc) It works by using genreId's:<br>
>            Action, Adult, Adventure, Animation, Biography, Comedy, Crime,
>            Documentary, Drama, Family, Fantasy, Film-Noir, Game-Show,
>            History, Horror, Music, Musical, Mystery, News, Reality-TV,
>            Romance, Sci-Fi, Short, Sport, Talk-Show, Thriller, War, Western


* types: search on specific titleTypes (can be more then one, separate by ,) (movie,tvSeries etc) It works by using titleTypeId's:<br>
>            movie, tvSeries, short, tvEpisode, tvMiniSeries, tvMovie, tvSpecial,
>            tvShort, videoGame, video, musicVideo, podcastSeries, podcastEpisode

* creditId: search on specific person (actor or producer etc) single person id only, it works by using creditId's:<br>
>            Example Peter Fonda has creditId nm0001228 so use 'nm0001228' as creditId

* ReleaseDate: Search on specific start and/or end date. Dates must be in iso form like this: '1950-01-01' (year-month-day)<br>
>            $startDate: if provided search start at this date until present date (1950 - present date)
>            $endDate: if provided search start at this date and earlier (1955 - older)
>            If both $startDate and $endDate are provided search will be limited within this date period
>            If no $startDate or $endDate is provided search will use (0001-01-01 - present server date)

### Results

@return Title[] array of Titles<br>
     array[]
>           ['imdbid']          string      imdbid from the found title<br>
>           ['originalTitle']   string      originalTitle from the found title<br>
>           ['title']           string      title from the found title<br>
>           ['year']            string      year or year span from the found title<br>
>           ['movietype']       string      titleType from the found title<br>
>           ['rank']            int         rank number from the found title<br>
>           ['rating']          float/int   rating from the found title<br>
>           ['plot']            string      plot from the found title<br>
>           ['imgUrl']          string      image url from the found title (full image)<br>