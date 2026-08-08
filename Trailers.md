This describes the working of Trailers class with description of the used method and what data it returns.

Trailers class get info about trailers like IMDb displays on their trailers page: https://www.imdb.com/trailers/
It returns an array of titles<br>

### Calling the class

`$imdb = new \Imdb\Trailers();`<br>
`$results = $imdb->recentVideo();`

### recentVideo()
* It will return max 100 items (more is not possible)<br>
* playbackUrl is playable in browser.<br>
> @ return Array[] of array<br>
>    [videoId] =>            (string or NULL) without vi<br>
>    [titleId] =>            (string or NULL) without tt<br>
>    [title] =>              (string or NULL) title where this trailer belongs to<br>
>    [trailerCreateDate] =>  (string or NULLL) (iso date string) 2024-11-17T13:16:18.708Z<br>
>    [trailerRuntime] =>     (int or NULL)  In seconds!<br>
>    [playbackUrl] =>        (string or NULL) url will playback in browser<br>
>    [fullPlaybackUrls] =>   Array()
>        [0] =>              Array()
>            [url] =>        string
>            [mimeType] =>   string MP4
>            [definition] => string DEF_SD
>    [fullPreviewUrls] =>    Array()
>        [0] =>              Array()
>            [url] =>        string 
>            [mimeType] =>   string M3U8
>            [definition] => string DEF_AUTO
>    [thumbnailUrl] =>       (string or NULL) thumbnail (140x207) image url of the title<br>
>    [releaseDate] =>        (string or NULL) date string like December 4, 2024<br>
>    [contentType] =>        (string or NULL) like Trailer Season 1 [OV]<br>


### trendingVideo()
* It will return max 250 items<br>
* Note that title is skipped when there is no videoId, so less than 250 items is possible
* playbackUrl is playable in browser.<br>
> @ return Array[] of array<br>
>    [videoId] =>            (string or NULL) without vi<br>
>    [titleId] =>            (string or NULL) without tt<br>
>    [title] =>              (string or NULL) title where this trailer belongs to<br>
>    [trailerCreateDate] =>  (string or NULLL) (iso date string) 2024-11-17T13:16:18.708Z<br>
>    [trailerRuntime] =>     (int or NULL)  In seconds!<br>
>    [playbackUrl] =>        (string or NULL) url will playback in browser<br>
>    [fullPlaybackUrls] =>   Array()
>        [0] =>              Array()
>            [url] =>        string
>            [mimeType] =>   string MP4
>            [definition] => string DEF_SD
>    [fullPreviewUrls] =>    Array()
>        [0] =>              Array()
>            [url] =>        string 
>            [mimeType] =>   string M3U8
>            [definition] => string DEF_AUTO
>    [thumbnailUrl] =>       (string or NULL) thumbnail (140x207) image url of the title<br>
>    [releaseDate] =>        (string or NULL) date string like December 4, 2024<br>
>    [contentType] =>        (string or NULL) like Trailer Season 1 [OV]<br>