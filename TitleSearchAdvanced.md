### Description of the working
You can use this class to make advanced searches on imdb GraphQL API

The default parameters are all empty as you need to provide search input, without any parameters the results are random.

### Calling the class

`$imdb = new \Imdb\TitleSearchAdvanced();`<br>
`$results = $imdb->advancedSearch($genres, $types, $creditId, $startDate, $endDate);`

### Options
There are 3 fixed options:<br>
Results: 250<br>
SortBy: POPULARITY<br>
SortOrder: ASC<br>
Those options possible will be in config but for now it will do<br>

### Search parameters

* $genres: search on specific genres (can be more then one, separate by , without quotes) (Horror,Action etc) It works by using genreId's:<br>
>           Action, Adult, Adventure, Animation, Biography, Comedy, Crime,
>           Documentary, Drama, Family, Fantasy, Film-Noir, Game-Show,
>           History, Horror, Music, Musical, Mystery, News, Reality-TV,
>           Romance, Sci-Fi, Short, Sport, Talk-Show, Thriller, War, Western


* $types: search on specific titleTypes (can be more then one, separate by , without quotes) (movie,tvSeries etc) It works by using titleTypeId's:<br>
>             movie, tvSeries, short, tvEpisode, tvMiniSeries, tvMovie, tvSpecial,
>             tvShort, videoGame, video, musicVideo, podcastSeries, podcastEpisode