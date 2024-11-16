This describes the working of Chart class with description of the used method and what data it returns

Chart class get top250 lists of movie and tv shows releases like IMDb displays on their chart page: https://www.imdb.com/chart/
It returns a array of titles<br>

### top250Title()
* @parameter $listType<br>
This defines which type of list is return like movie or tv shows<br>
Default is set to movies<br>
Possible values for $listType:<br>
>     * BOTTOM_100          (Overall IMDb Bottom 100 Feature List)
>     * TOP_250             (Overall IMDb Top 250 Feature List) (Default)
>     * TOP_250_TV          (Overall IMDb Top 250 TV List)

* Thumbnail width and height are now set in config for all methods in this class

@ return Array[] of array<br>
>       [title] =>          (string) Breaking Bad
>       [imdbid] =>         (string) 0903747
>       [year] =>           (int)    2008
>       [rank] =>           (int)    1
>       [rating] =>         (float)  9.5
>       [votes] =>          (int)    2178109
>       [runtimeSeconds] => (int)    2700
>       [runtimeText] =>    (string) 45m
>       [imgUrl] =>         (string) (default 140x207, set in config) https://m.media-amazon.com/images/M/MVDE5._V1_QL75_UX140_.jpg