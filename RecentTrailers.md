This describes the working of RecentTrailers class with description of the used method and what data it returns.

RecentTrailers class get lists of recently added trailers like IMDb displays on their trailers page: https://www.imdb.com/trailers/
It returns an array of titles<br>

### recentVideo()
* It will return max 100 items (more is not possible)<br>
* playbackUrl is playable in browser.
@ return Array[] of array<br>
>    [videoId] =>       (string or NULL)) like vi4205431065<br>
>    [title] =>         (string or NULL)) Name of title where this trailer belongs to<br>
>    [runtime] =>       (int or NULL)) (in seconds)<br>
>    [playbackUrl] =>   (string or NULL)) This url will playback in browser)<br>
>    [thumbnailUrl] =>  (string or NULL)) (thumbnail image of the trailer)<br>
>    [releaseDate] =>   (string or NULL) (date string: December 4, 2024)<br>