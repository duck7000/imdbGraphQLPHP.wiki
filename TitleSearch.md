### Description of the working
You can use this class to search on imdb GraphQL API<br>

The only parameter is the input search string<br>

### Calling the class

`$imdb = new \Imdb\TitleSearch();`<br>
`$results = $imdb->search("$searchTerm");`

### Config Option:
* $titleSearchAmount: 10 (this limits the search results, default: 10)

### Search parameter

* searchTerm: input search string including double quotes<br>

### Results

@return Title[] array of Titles<br>
     array[]
>           ['imdbid']          string      imdbid from the found title<br>
>           ['originalTitle']   string      originalTitle from the found title<br>
>           ['title']           string      title from the found title<br>
>           ['year']            string      year or year span from the found title<br>
>           ['movietype']       string      titleType from the found title<br>