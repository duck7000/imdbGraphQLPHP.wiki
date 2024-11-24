### Description of the working
You can use this class to make advanced names searches on imdb GraphQL API<br>
Adult Names are included.<br>

The default parameters are all empty as you need to provide search input.<br>
Calling advancedNameSearch without any parameters returns empty array, no point to search, so at least one parameter has to be provided!<br>

### Calling the class

`$imdb = new \Imdb\NameSearchAdvanced();`<br>
`$results = $imdb->advancedNameSearch($searchTerms, $birthDay, $birthDateRangeStart, $birthDateRangeEnd, $deathDateRangeStart, deathDateRangeEnd, $birthPlace);`

### Config Options:

nameSearchAdvancedAmount: 250 (limits the returned results, default: 250<br>

nameSortBy: default: "POPULARITY"<br>
*    BIRTH_DATE  (Sort names based on their birth date)<br>
*    DEATH_DATE  (Sort names based on their death date)<br>
*    NAME Sort   (Names alphabetically)<br>
*    POPULARITY  (Sort Names based on their starMeterCurrentWeekRank)<br>

SortOrder: "ASC" (default: "ASC")<br>
*    ASC   (Ascending order e.g. 1,2,3)    
*    DESC  (Descending order e.g. 3,2,1)

nameSearchAdvancedThumbnailWidth: Default: 140, can be set to just about anything but keep ratio in mind<br>

nameSearchAdvancedThumbnailHeight: Default: 207, can be set to just about anything but keep ratio in mind<br>


### Search parameters

* searchTerm: search on specific name text like "peter fonda" or "jack nicholson"<br>
              This searches only on nameText, not a general text search.<br>
              Matches names on original and regional name and affected by localization.

* birthDay: like (month-day (iso)) "--11-19" or "11-19" (both are supported) Can be combined with birthDateRange

* birthDateRange: Search on specific start and/or end date. Dates in iso form: '1950-01-01'<br>
>            $birthDateRangeStart: search start at this date until present date (1950 - present)
>            $birthDateRangeEnd: search start at this date and earlier (1955 - older)
>            If both $birthDateRangeStart and $birthDateRangeEnd search within this date period
>            If no $birthDateRangeStart or $birthDateRangeEnd search within all dates is used
>            Can be combined with birthDay.

* deathDateRange: Search on specific start and/or end date. Dates in iso form: '1950-01-01'<br>
>            $deathDateRangeStart: search start at this date until present date (1950 - present)
>            $deathDateRangeEnd: search start at this date and earlier (1955 - older)
>            If both $deathDateRangeStart and $deathDateRangeEnd: search within this date period
>            If no $deathDateRangeStart or $deathDateRangeEnd: search within all dates is used

* birthPlace: string birthplace like "Amsterdam"

### Results

return array() of array()<br>

*    array()
*        [totalFoundResults] => (int) 2 Total search query result,not the total returned results!
                                        Returned results will be limited by config nameSearchAdvancedAmount
*        [names] => Array()
*            [0] => Array()
*                [imdbid] => (string) 0001228 (without nm)
*                [name] =>   (string) Peter Fonda
*                [bio] =>    (string) Name bio text
*                [professions] => Array()
*                    [0] => (string) Actor
*                    [1] => (string) Director
*                    [2] => (string) Writer
*                [knownFor] => Array()
*                    [0] => Array()
*                        [titleId] =>    (string) 0064276 (without tt)
*                        [title] =>      (string) Easy Rider
*                        [year] =>       (int) 1969
*                        [endYear] =>    (int) (will be null if not available)
*                [imgUrl] => (string) ImageUrl for thumbnail
