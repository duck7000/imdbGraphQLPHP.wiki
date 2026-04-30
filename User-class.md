### Description of the working
You can use those classes to get predefined lists and User defined lists on IMDb API<br>
@Note: All methods don't use any parameters, only the class itself is called with userId<br>

### Calling the class
`$imdb = new \Imdb\User("$userId");`<br><br>

` @param string $userId User id eg. "ur105395432"`<br>
` $UserId can be tricky to find, best option is to Google the username, userId will be in the found links`

### Calling Predefined lists methods
`$results = $imdb->watch();`<br>
`$results = $imdb->favoriteActors();`<br>
`$results = $imdb->notInterested();`<br>
`$results = $imdb->seen();`<br>

### Results

@return array()<br>
>           [id]                                        string      IMDb list id
>           [name]                                      string      list name
>           [createdDate]                               string      list created date
>           [lastModifiedDate]                          string      list last modified date
>           [listTypeId]                                string      like PEOPLE or TITLES
>           [authorId]                                  string      author id (ur152552172)
>           [authorNickname]                            string      author nickname
>           [items]                                     array
>               [0]                                     array
>                   [id]                                string      titleId: tt45007835
>                   [title]                             string      title name
>                   [createdDate]                       string      item added date
>                   [lastModifiedDate]                  string      item last modified date
>                   [titleType]                         string      title type like movie or tv
>                   [thumb]                             string      image url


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
>                       [createdDate]                   string      item added date
>                       [lastModifiedDate]              string      item last modified date
>                       [titleType]                     string      title type (OMITTED for names)
>                       [thumb]                         string      image url