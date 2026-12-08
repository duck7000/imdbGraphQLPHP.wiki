This describes the working of TitleCombined class with description of the used method main() and what data it returns

TitleCombined class is intended to combine different data types into one method call. It groups together relevant info that belongs to a certain type of information like seen on IMDb pages.
It returns an array of different data types.<br>

### main()
* This method combines main data found inside the black top part of a imdb title page
* @return array
>      [title]         string|null
>      [originalTitle] string|null
>      [imdbid]        string|null
>      [reDirectId]    string|false    (redirected ID or false)
>      [movieType]     string|null
>      [year]          int|null
>      [endYear]       int|null
>      [imgThumb]      string|null
>      [imgFull]       string|null
>      [runtime]       int|null (in minutes)
>      [rating]        float|null
>      [genre] array
>          [0] array
>              [mainGenre] string|null
>              [subGenre] array
>      [plotoutline] string|null
>      [credits] array
>          [Director] array
>              [0] array
>                  [name]   string|null
>                  [imdbid] string|null