### Description of the working
You can use this class to search on imdb GraphQL API<br>

The only parameter is the input search string<br>

### Calling the class

`$imdb = new \Imdb\TitleSearch();`<br>
`$results = $imdb->search("$searchTerm");`

### Search parameter

* searchTerm: input search string including double quotes<br>