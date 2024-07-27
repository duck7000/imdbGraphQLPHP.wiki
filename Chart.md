This describes the working of Chart class with description of the used method and what data it returns

Chart class get top250 lists of movie and tv shows releases like IMDb displays on their chart page: https://www.imdb.com/chart/
It returns a array of titles<br>

### top250List()
* @parameter $listType<br>
This defines which type of list is return like movie or tv shows<br>
Default is set to movies<br>
Possible values for $listType:<br>
>     * BOTTOM_100          (Overall IMDb Bottom 100 Feature List)
>     * TOP_50_BENGALI      (Top 50 Bengali Feature List)
>     * TOP_50_MALAYALAM    (Top 50 Malayalam Feature List)
>     * TOP_50_TAMIL        (Top 50 Tamil Feature List)
>     * TOP_50_TELUGU       (Top 50 Telugu Feature List)
>     * TOP_250             (Overall IMDb Top 250 Feature List) (Default)
>     * TOP_250_ENGLISH     (Top 250 English Feature List)
>     * TOP_250_INDIA       (Top 250 Indian Feature List)
>     * TOP_250_TV          (Overall IMDb Top 250 TV List)

* @parameter $thumb<br>
This defines if imgUrl contains thumb or full image.<br>
Set to true gets thumb image url (140x207)<br>
Set to false gets full image url (can be very large in pixels and storage size!)<br>
Default is set to true.

@ return Array[] of array<br>
>       [title] =>          (string) Breaking Bad
>       [imdbid] =>         (string) 0903747
>       [year] =>           (int)    2008
>       [rank] =>           (int)    1
>       [rating] =>         (float)  9.5
>       [votes] =>          (int)    2178109
>       [runtimeSeconds] => (int)    2700
>       [runtimeText] =>    (string) 45m
>       [imgUrl] =>         (string) https://m.media-amazon.com/images/M/MV5BYmQ4YWMxYjUtNjZmYi00MDQ1LWFjMjMtNjA5ZDdiYjdiODU5XkEyXkFqcGdeQXVyMTMzNDExODE5._V1_QL75_UX140_.jpg