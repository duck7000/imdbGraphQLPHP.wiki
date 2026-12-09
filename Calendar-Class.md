This describes the working of Calendar class with description of each method and what data they return

Calendar class get information of upcoming releases like IMDb displays on their calendar page: https://www.imdb.com/calendar/

### comingSoon()
* @parameter string $region which country/region releases are returned like DE, NL, US, Default: US
* @parameter string $type set if returned MOVIE, TV or TV_EPISODE (Only one type possible) Default: MOVIE
* @note EndDate Default is set to 0 (+1year)
* @parameter int $startDateOverride defines the startDate override like +3 or -5, Default: 0
* @parameter int $endDateOverride defines the endDate override, numbers 0-365 is supported
* @parameter string $disablePopularityFilter "true": show only popular results, "false": shows all results
* @config thumbnail width and height can be set in config, keep ratio in mind (default: 140x207 pixels)
* @note there seems to be a limit of 100 titles but getting more titles seems to be possible
* @return array categorized by release date, ASC
>      [11-15-2024] array
>          [0] array
>              [title]     string|null
>              [imdbid]    string|null
>              [genres]    array
>                  [0] string
>              [cast]      array
>                  [0] string
>              [imgUrl]    string|null

### comingSoonStreaming($listProviderId)
* Get upcoming releases from big streaming providers for current month.
* @see https://www.imdb.com/list/ls549391228/ (Netflix)
* @parameter string $listProviderId This is the streaming provider list id like (without ls)
>     Possible providerIds:
>         549391228 (Netflix)
>         549615961 (HBO MAX)
>         549641648 (Prime Video)
>         549359815 (Disney+)
>         549124072 (Hulu)
>         549641648 (Amazon Prime)
>         549617029 (Paramount+)
>         544306775 (TV and Streaming Calendar for current month for all providers)
* @config options
>     $streamSortBy, $streamSortOrder, $calendarThumbnailWidth, $calendarThumbnailHeight
* @return array
>      [listId]                  string|null
>      [listName]                string|null
>      [listCreateDate]          string|null
>      [listLastModifiedDate ]   string|null
>      [items] array
>          [0] array
>              [id]              string|null
>              [title]           string|null
>              [type]            string|null
>              [year]            int|null
>              [description]     string|null
>              [runtime]         int|null (in seconds)
>              [rating]          float|null
>              [votes]           int|null
>              [metacritic]      int|null
>              [plot]            string|null
>              [thumbUrl]        string|null
>              [credits] array
>                  [Stars] array
>                      [0] array
>                          [nameId]  string|null
>                          [name]    string|null