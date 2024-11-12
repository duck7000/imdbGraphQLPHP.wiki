This describes the working of TitleCombined class with description of the used method main() and what data it returns

TitleCombined class is intended to combine different data types into one method call. It groups together relevant info that belongs to a certain type of information like seen on IMDb pages.
It returns an array of different data types.<br>

### main()
* This method combines all main data found inside the black top part of a imdb title page.

Return array contains this fields:<br>
* title         (string)<br>
* originalTitle (string)<br>
* imdbid        (string)<br>
* reDirectId    (string)<br>
* movieType     (string)<br>
* year          (int)<br>
* endYear       (int)<br>
* imgThumb      (string) 140x207<br>
* imgFull       (string)<br>
* runtime       (int)<br>
* rating        (float)<br>
* genre         (array)<br>
     mainGenre (string)<br>
     subGenre  (array)<br>
* plotoutline   (string)<br>
* credits       (array)<br>
     director  (array)<br>
     creator   (array) (TV series only<br>
     writer    (array)<br>
     star      (array)<br>