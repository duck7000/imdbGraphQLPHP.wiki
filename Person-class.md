List of all methods, with descriptions and what data they return

### name()
* This method gets person name.
* Returns string

### photo()
* This method gets person image:
* small (height 98px, default)
* medium (height 931px)
* large (maximum available)
* @parameter $size small, medium, large
* Returns string URL
* Note if url from small or medium results in 404 or 401 (this will be checked) the full image url is returned!

### birthname()
* This method gets person birth name
* Returns string

### nickname()
* This method gets person nickname
* Returns string

### born()
* This method gets person birth date and birth location
* Returns array(
* day: int,
* month: string (month name),
* mon: int (month number),
* place: string (birth location)

### died()
* This method gets person death date, death location, death cause and death status
* Returns array(
* day: int,
* month: string (month name),
* mon: int (month number),
* place: string (birth location),
* cause: string,
* status: string (ALIVE,DEAD or PRESUMED_DEAD)

### height()
* This method gets person height, metric (in meters) and imperial (in feet and inches)
* Returns array([imperial]: string, [metric]: string)

### spouse()
* This method gets all spouses from person bio page
* Returns array of array(
* imdb: string,
* name: string,
* from: array(day: int , month: string month name , mon: int , year: int)
* to: array(day: int , month: string month name , mon: int , year: int)
* comment: string,
* children: int)

### bio()
* This method gets all biography stories from person bio page
* Returns array of array (desc: string , author: string)

### trivia()
* This method gets all trivia from person bio page
* Returns array of strings trivia

### quotes()
* This method gets all quotes from person bio page
* Returns array of strings quotes

### trademark()
* This method gets all trademarks from person bio page
* Returns array of strings trademarks

### salary()
* This method gets all salaries from person bio page
* Returns array of array(
* imdb: string,
* name: string,
* year: int,
* amount: int,
* currency: string,
* comment: array() each index is a string comment
* )

### pubprints()
* This method gets all printed publications of this person as listed on publicity page
* Returns array of array(
* title: string,
* author: string,
* publisher: string,
* isbn: int
* )

### pubmovies()
* This method gets all film biography of this person as listed on publicity page
* Returns array of array(
* title: string,
* id: string,
* year: int,
* seriesTitle: string,
* seriesSeason: string,
* seriesEpisodes: string
* )