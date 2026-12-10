### Description of the working
You can use this class to search specifically on keywords at imdb GraphQL API<br>
Results will be just like imdb is doing on their keyword search page:<br>
https://www.imdb.com/find/?s=kw&q=nihilism

### Calling the class

`$imdb = new \Imdb\KeywordSearch();`<br>
`$results = $imdb->searchKeyword("nihilism");`

### Config Option:
* $keywordSearchAmount: 30 (this limits the search results, default: 30)
* Range: 1-9999

### Search parameters

* @param string $keywords: input keywords string including double quotes e.g ("nihilism" or "sex drugs")
* @note use specific keywords, words like sex or drugs will not be very useful, as those are to common
* @note Results array indexes can be used as keyword input in TitleSearchAdvanced class

### Results

* @return array
>     [nihilism] array
>         [keywordId]     string|null
>         [totalTitles]   int|null
>     [referenceToNihilism] array
>         [keywordId]     string|null
>         [totalTitles]   int|null