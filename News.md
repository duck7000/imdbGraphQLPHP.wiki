This describes the working of News class with description of the used method and what data it returns

News class get the latest news about movie, tv etc like IMDb displays on their news page: https://www.imdb.com/news/movie/
* @note Thumbnail width and height are fixed 500x281

### Calling the class

`$imdb = new \Imdb\News();`<br>
`$results = $imdb->newsList();`

### newsList($listType)
* @note max 250 items are returned, this covers about a year
* @parameter string $listType default: MOVIE
>     Possible values for $listType
>       CELEBRITY
>       INDIE
>       MOVIE
>       TOP
>       TV

* @return array
>      [0] array
>          [id]              string|null
>          [title]           string|null
>          [author]          string|null
>          [date]            string|null
>          [extUrl]          string|null
>          [exturlLabel]     string|null
>          [textHtml]        string|null
>          [textText]        string|null
>          [thumbnailUrl]    string|null
