### Description of the working
You can use those classes to get predefined lists and User defined lists on IMDb API<br>
@Note: All methods don't use any parameters<br>

### Calling the class

`$imdb = new \Imdb\User();`<br><br>

### Calling Predefined lists methods
`$results = $imdb->watch();`<br>
`$results = $imdb->favoriteActors();`<br>
`$results = $imdb->notInterested();`<br>
`$results = $imdb->seen();`<br><br>

### Results

@return array[]<br>
     array()
>           [id]                                        int         TMDb id
>           [name/title]                                string      name/title
>           [originalName/originalTitle]                string      original name/title
>           [releaseDate/firstAirDate]                  string      release date/ first air date
>           [popularity]                                float       rank
>           [voteCount]                                 int         Omitted in Person class 
>           [voteAverage]                               float       Omitted in Person class
>           [knownFor]                                  array       Omitted in Movie and Tv class
>           [posterImgUrl/profileImgUrl]                string      poster/profile img url

### Calling User made lists methods
`$results = $imdb->userTitles();`<br>
`$results = $imdb->userPeople();`<br>

### Results

@return array[]<br>
>       array[0]
>           [id]                                        string      IMDb list id
>           [name]                                      string      list name
>           [createdDate]                               string      list created date
>           [lastModifiedDate]                          string      list last modified date
>           [listTypeId]                                string      like PEOPLE or TITLES
>           [authorId]                                  string      author id (ur152552172)
>           [authorNickname]                            string      author nickname
>           [items]                                     array
>               [names]                                 array       for people: names, for titles: title
>                   [0]                                 array
>                       [id]                            string      nameId: nm1200566, titleId: tt45007835
>                       [name/title]                    string      person name/title name
>                       [titleType]                     string      title type (OMITTED for names)
>                       [thumb] => 