This describes the working of News class with description of the used method and what data it returns

News class get the latest news about movie, tv etc like IMDb displays on their news page: https://www.imdb.com/news/movie/<br>
It returns a array of titles<br>
Thumbnail width and height are fixed 500x281

### Calling the class

`$imdb = new \Imdb\News();`<br>
`$results = $imdb->newsList();`

### newsList($listType)
* @note max 250 items are returned, this covers about a year
* @parameter $listType<br>
This defines which type of list is return like movie or tv shows<br>
Default is set to MOVIE<br>
Possible values for $listType:<br>
>     * CELEBRITY
>     * INDIE
>     * MOVIE
>     * TOP
>     * TV

@ return Array[] of array<br>
>           [id] =>             (string) (without ni)
>           [title] =>          (string) news item title
>           [author] =>         (string) 
>           [date] =>           (string) iso date string
>           [extUrl] =>         (string) 
>           [exturlLabel] =>    (string) label used for extUrl
>           [textHtml] =>       (string) 
>           [textText] =>       (string) 
>           [thumbnailUrl] =>   (string) 
