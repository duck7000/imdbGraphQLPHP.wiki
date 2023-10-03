This describes the working of Calendar class with description of the used method comingSoon() and what data it returns

Calendar class get information of upcoming releases like IMDb displays on their calendar page: https://www.imdb.com/calendar/
It returns a array of titles found within the given date span with a (possible?) limit of 100 titles.

### comingSoon()
* This method gets info from upcoming releases.
* @parameter $region<br>This defines which country's releases are returned like DE, NL, US, etc. Default is set to "US"

* @parameter $type<br>This defines which type is returned, MOVIE, TV or TV_EPISODE (Only one type possible)<br>Default is set to MOVIE

* @parameter $startDateOverride<br>This defines the startDate override like +3 or -5.<br>Start is current date (for example 2023-10-05)<br>With this parameter you can alter the start day so day can be +5 (example will become 2023-10-10) or -3 (example will become 2023-10-02).<br>EndDate is fixed set to one year ahead of the startDate Including startDateOverride.<br>Default is set to 0

* @parameter $filter<br>This defines if disablePopularityFilter is set or not<br>set to false shows all releases<br>set to true only returns popular releases so the results within the given date span are far less.<br>Default is set to true.

* @parameter $thumb<br>This defines if imgUrl contains thumb or full image, set to true gets thumb image url (50x74), set to false gets full image url (can be very large!)

* there seems to be a limit of 100 titles in documentation but more titles seems to be possible. Maybe this limit has to do whether $filter is set or not?
 
* @return array of array(title| string, imdbid|string, releaseDate|array, genres|array, cast|array, imgUrl|string)