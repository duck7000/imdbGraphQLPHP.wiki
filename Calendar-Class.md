This describes the working of Calendar class with description of the used method comingSoon() and what data it returns

Calendar class get information of upcoming releases like IMDb displays on their calendar page: https://www.imdb.com/calendar/
It returns a array of titles found within the given date span with a (possible?) limit of 100 titles.<br>

### comingSoon()
* @parameter $region<br>This defines which country/region releases are returned like DE, NL, US, etc.<br>Default is set to US

* @parameter $type<br>This defines which type is returned MOVIE, TV or TV_EPISODE (Only one type possible)<br>Default is set to MOVIE

* @parameter $startDateOverride<br>This defines the startDate override like +3 or -5 etc.<br>Start is current date (for example 2023-10-05)<br>Day can be +5 (example will become 2023-10-10)<br>Or -3 (example will become 2023-10-02).<br>EndDate is fixed set to one year ahead of the startDate Including startDateOverride.<br>Default is set to 0

* @parameter $filter<br>This defines if disablePopularityFilter is set or not<br>Set to true shows all releases<br>Set to false only returns popular releases so the results within the given date span are far less in that case.<br>Default is set to true

* @parameter $thumb<br>This defines if imgUrl contains thumb or full image.<br>Set to true gets thumb image url (50x74)<br>Set to false gets full image url (can be very large in pixels and storage size)<br>Default is set to true

* There seems to be a limit of 100 titles in the documentation but getting more titles seems to be possible. Maybe this limit has to do whether $filter is set or not?

Return array contains this fields:<br>
* title (string)<br>
* imdbid (string)<br>
* releaseDate array(day|null, mon|null, year|null)<br>
* genres array()<br>
* cast array()<br>
* imgUrl (string)<br>