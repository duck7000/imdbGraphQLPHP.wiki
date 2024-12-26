### Description of the working
You can use this class to search for names on imdb GraphQL API<br>

### Calling the class

`$imdb = new \Imdb\NameSearch();`<br>
`$results = $imdb->search("$searchTerm");`

### Config Option:
* $nameSearchAmount: 10 (this limits the search results, default: 10)

### Search parameters

* $searchTerm: input search string including double quotes<br>

### Results

@return [] array of Names<br>
     array[]
> *        [0] => Array()
> *            [id] => 0001228
> *            [name] => Peter Fonda
> *            [knownFor] => Array()
> *                [title] => Easy Rider
> *                [titleYear] => 1969
> *            [primaryProfession] => Actor
> *            [nameSearchObject] => This is a NameSearchObject with id and name included