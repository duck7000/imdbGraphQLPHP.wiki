### Description of the working
You can use this class to search on imdb GraphQL API<br>
Search on specific titleTypes is also supported like MOVIE or TV<br>
$types default: null (search within all supported titleTypes<br>

### Calling the class

`$imdb = new \Imdb\TitleSearch();`<br>
`$results = $imdb->search("$searchTerm", "MOVIE,TV");`

### Config Option:
* $titleSearchAmount: 10 (this limits the search results, default: 10)

### Search parameters

* $searchTerm: input search string including double quotes<br>
* $types: input wanted titleTypes like MOVIE or MOVIE,TV (separate by comma)<br>
$types default: null (search within all supported titleTypes)<br>
$types values:<br>
>       MOVIE
>       MUSIC_VIDEO
>       PODCAST_EPISODE
>       PODCAST_SERIES
>       TV
>       TV_EPISODE
>       VIDEO_GAME

### Results

@return Title[] array of Titles<br>
     array[]
>           ['imdbid']          string      imdbid from the found title<br>
>           ['originalTitle']   string      originalTitle from the found title<br>
>           ['title']           string      title from the found title<br>
>           ['year']            string      year or year span from the found title<br>
>           ['movietype']       string      titleType from the found title<br>