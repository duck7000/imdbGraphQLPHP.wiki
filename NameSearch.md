### Description of the working
You can use this class to search for names on imdb GraphQL API<br>

### Calling the class

`$imdb = new \Imdb\NameSearch();`<br>
`$results = $imdb->search("$searchTerm");`

### Config Option:
* $nameSearchAmount: 10 (this limits the search results, default: 10)

### Search parameters
* @param string $searchTerm: input search string including double quotes

### Results
* @return array
>      [0] array
>          [id]                    string|null
>          [name]                  string|null
>          [knownFor] array
>              [title]     string|null
>              [titleYear] int|null
>          [primaryProfession]     string|null