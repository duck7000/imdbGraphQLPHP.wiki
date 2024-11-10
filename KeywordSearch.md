### Description of the working
You can use this class to search specifically on keywords at imdb GraphQL API<br>
Results will be just like imdb is doing on their keyword search page:<br>
https://www.imdb.com/find/?s=kw&q=nihilism

### Calling the class

`$imdb = new \Imdb\KeywordSearch();`<br>
`$results = $imdb->searchKeyword("nihilism");`

### Config Option:
* $keywordSearchAmount: 250 (this limits the search results, default: 250)<br>
* Range: 1-9999

### Search parameters

* $keywords: input keywords string including double quotes e.g ("nihilism" or "sex drugs")<br>
* use specific keywords, words like sex or drugs will not be very useful, as those are to common<br>

### Results<br>
Results array indexes can be used as keyword input in TitleSearchAdvanced class to get all titles with that specific keyword

@return<br>
Array<br>
*     [nihilism]
*         [keywordId] => 0022341 (without kw)
*         [totalTitles] => 517
*     [reference to nihilism]
*         [keywordId] => 0467796
*         [totalTitles] => 1