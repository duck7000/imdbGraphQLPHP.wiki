This describes the working of RecentTrailers class with description of the used method and what data it returns.

RecentTrailers class get lists of recently added trailers like IMDb displays on their trailers page: https://www.imdb.com/trailers/
It returns an array of titles<br>

### Calling the class

`$imdb = new \Imdb\RecentTrailers();`<br>
`$results = $imdb->recentVideo();`

### recentVideo()
* It will return max 100 items (more is not possible)<br>
* playbackUrl is playable in browser.<br>
> @ return Array[] of array<br>
>    [videoId] =>       (string or NULL) without vi<br>
>    [titleId] =>       (string or NULL) without tt<br>
>    [title] =>         (string or NULL) title where this trailer belongs to<br>
>    [runtime] =>       (int or NULL)    in seconds<br>
>    [playbackUrl] =>   (string or NULL) url will playback in browser<br>
>    [thumbnailUrl] =>  (string or NULL) thumbnail (140x207) image url of the title<br>
>    [releaseDate] =>   (string or NULL) date string like December 4, 2024<br>
>    [contentType] =>   (string or NULL) like Trailer Season 1 [OV]<br>