### Discription of the working of titleSearchAdvanced class
You can use this class to make advanced searches on imdb GraphQL API

The default parameters are all empty as you need to provide search input, it won't work without it.

### Calling the class

`$imdb = new \Imdb\TitleSearchAdvanced();`<br>
`$results = $imdb->advancedSearch($genres = '', $types = '', $creditId = '', $startDate = '', $endDate = '');`
