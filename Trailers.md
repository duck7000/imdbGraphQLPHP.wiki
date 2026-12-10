This describes the working of Trailers class with description of the used method and what data it returns.

Trailers class get info about trailers like IMDb displays on their trailers page: https://www.imdb.com/trailers/
It returns an array of titles<br>

### Calling the class

`$imdb = new \Imdb\Trailers();`<br>
`$results = $imdb->recentVideo();`

### recentVideo()
* Get the latest/recent trailers as seen on IMDb https://www.imdb.com/trailers/
* @note max 100 items are returned (more is not possible)
* playbackUrl is playable in browser
* @return array
>      [0] array
>          [videoId]                     string|null
>          [titleId]                     string|null
>          [title]                       string|null
>          [trailerCreateDate]           string|null
>          [trailerRuntime]              int|null (in seconds)
>          [playbackUrl]                 string|null  This url will playback in browser only
>          [fullPlaybackUrls] array
>              [0] array
>                  [url]           string|null
>                  [mimeType]      string|null
>                  [definition]    string|null
>          [fullPreviewUrls] array
>              [0] array
>                  [url]           string|null
>                  [mimeType]      string|null
>                  [definition]    string|null
>          [thumbnailUrl]                string|null
>          [releaseDate]                 string|null
>          [contentType]                 string|null


### trendingVideo()
* Get trending trailers as seen on IMDb https://www.imdb.com/trailers/
* @note returns max 250 items
* @note title is skipped when there is no videoId
* @note playbackUrl is playable in browser
* @return array
>      [0] array
>          [videoId]                     string|null
>          [titleId]                     string|null
>          [title]                       string|null
>          [trailerCreateDate]           string|null
>          [trailerRuntime]              int|null (in seconds)
>          [playbackUrl]                 string|null  This url will playback in browser only
>          [fullPlaybackUrls] array
>              [0] array
>                  [url]           string|null
>                  [mimeType]      string|null
>                  [definition]    string|null
>          [fullPreviewUrls] array
>              [0] array
>                  [url]           string|null
>                  [mimeType]      string|null
>                  [definition]    string|null
>          [thumbnailUrl]                string|null
>          [releaseDate]                 string|null
>          [contentType]                 string|null