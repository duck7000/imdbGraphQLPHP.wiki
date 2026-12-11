### Description of the working
You can use this class to make advanced names searches on imdb GraphQL API<br>
Adult Names are included.<br>

The default parameters are all empty as you need to provide search input.<br>
Calling advancedNameSearch without any parameters returns empty array, no point to search, so at least one parameter has to be provided!<br>

### Calling the class

`$imdb = new \Imdb\NameSearchAdvanced();`<br>
>     $results = $imdb->advancedNameSearch(
>         $searchTerms,
>         $birthDay,
>         $birthDateRangeStart,
>         $birthDateRangeEnd,
>         $deathDateRangeStart,
>         deathDateRangeEnd,
>         $birthPlace
>     );

### Config Options:
* nameSearchAdvancedAmount: 250 (limits the returned results, default: 250
* nameSortBy: default: "POPULARITY"
>     BIRTH_DATE  (Sort names based on their birth date)
>     DEATH_DATE  (Sort names based on their death date)
>     NAME        (Sort names alphabetically)
>     POPULARITY  (Sort Names based on their starMeterCurrentWeekRank)
* SortOrder: "ASC" (default: "ASC")
>     ASC   (Ascending order e.g. 1,2,3)    
>     DESC  (Descending order e.g. 3,2,1)
* nameSearchAdvancedThumbnailWidth: Default: 140, can be set to just about anything but keep ratio in mind
* nameSearchAdvancedThumbnailHeight: Default: 207, can be set to just about anything but keep ratio in mind

### Search parameters
* @param string $searchTerm: search on specific name text like "peter fonda" or "jack nicholson"<br>
              This searches only on nameText, not a general text search.<br>
              Matches names on original and regional name and affected by localization.
* @param string $birthDay: like (month-day (iso)) "--11-19" or "11-19" (both are supported) Can be combined with birthDateRange
* @param string $birthDateRange: Search on specific start and/or end date. Dates in iso form: '1950-01-01'<br>
>            $birthDateRangeStart: search start at this date until present date (1950 - present)
>            $birthDateRangeEnd: search start at this date and earlier (1955 - older)
>            If both $birthDateRangeStart and $birthDateRangeEnd search within this date period
>            If no $birthDateRangeStart or $birthDateRangeEnd search within all dates is used
>            Can be combined with birthDay.
* @param string $deathDateRange: Search on specific start and/or end date. Dates in iso form: '1950-01-01'<br>
>            $deathDateRangeStart: search start at this date until present date (1950 - present)
>            $deathDateRangeEnd: search start at this date and earlier (1955 - older)
>            If both $deathDateRangeStart and $deathDateRangeEnd: search within this date period
>            If no $deathDateRangeStart or $deathDateRangeEnd: search within all dates is used
* @param string $birthPlace: string birthplace like "Amsterdam"

### Results
* @return array
>      [totalFoundResults] int|null
>      [names] array
>          [0] array
>              [imdbid] string|null
>              [name]   string|null
>              [bio]    string|null
>              [professions] array
>                  [0] string
>              [knownFor] array
>                  [0] array
>                      [titleId]    string|null
>                      [title]      string|null
>                      [year]       int|null
>                      [endYear]    int|null
>              [imgUrl] string|null
