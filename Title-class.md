List of all methods, with descriptions and what data they return

### titleYearMovietype()
* This method gets title, originalTitle, year, endYear and movietype.
* @note: this method replaces title(), originalTitle(), year(), endYear() and movietype().
* @return array
>     [title]          string|null
>     [originalTitle]  string|null
>     [year]           int|null
>     [endYear]        int|null
>     [movietype]      string|null

### runtime()
* This method gets all runtimes as displayed on title/technical page
* @note annotations: extra comments
* @return array
>     [0] array
>         [time]          int|null
>         [annotations]   array
>         [country]       string|null

### ratingVotes()
* This method gets rating and Votes as displayed on title page
* @note: this method replaces rating() and votes()
* @returns array
>     [rating] float|0
>     [votes]  int|0

### metacritic()
* This method gets all metacritic data as displayed on title page
* @note: output is changed from int to array()
* @return array
>     [url]            string|null
>     [score]          int|0
>     [reviewCount]    int|0
>     [reviews]        array
>         [0]
>             [reviewer]    string|null
>             [score]       int|0
>             [quote]       string|null
>             [siteName]    string|null
>             [siteUrl]     string|null

### rank()
* This method gets popularity rank, change direction and difference
* @return array
>     [currentRank]        int|null
>     [changeDirection]    string|null
>     [difference]         int|null

### faq()
* This method gets all frequently asked questions of a title incl questions without a answer
* @param bool $spoiler include spoilers or not
* @return array
>     [0] array
>         [question]      string|null
>         [answer]        string|null
>         [isSpoiler]     bool

### recommendation()
* This method gets 12 recommended titles related to the current title
* @note image thumbnail is cropped from center, 140x207 pixels
* @note thumbnail width and height are set in config, keep ratio in mind!
* @return array
>     [0] array
>         [title]     string|null
>         [imdbid]    string|null
>         [rating]    float|0
>         [img]       string|null
>         [year]      int|null

### language()
* This method gets all languages spoken in this title
* @return array
>     [0] array
>         [id]    string|null
>         [text]  string|null

### genre()
* This method gets all main and sub genres this title is registered for
* @return array
>     [0] array
>         [mainGenre] string|null
>         [subGenre] array
>             [0] string|null
>             [1] string|null

### plotoutline()
* This method gets the main Plot outline for this movie as displayed on top of title page
* @return string

### photo($thumb = true)
* This method gets the main photo image url for thumbnail or full size
* @note thumbnail is cropped from center, 190x281 pixels, full is max 1000 pixels
* @note thumbnail width and height are set in config, keep ratio in mind!
* @param bool $thumb true: thumbnail (height: 281), false: large (max 1000 pixels)
* @return string

### country()
* This method gets all countries from this title
* @return array
>     [0] array
>         [id]    string|null
>         [text]  string|null

### releaseDate()
* This method gets all release dates of this title
* @return array
>     [0] array
>         [country]   string|null
>         [day]       int|null
>         [month]     int|null
>         [year]      int|null
>         [attributes] array
>             [0] string|null

### alsoknow()
* This method gets title alternative names based on different countries
* @note First item in output array will always be original title
* @note Ordered Ascending by Country
* @return array
>     [0] array
>         [title]         string|null First element is always original title of this title
>         [country]       string|null First element is always text: 'Original Title'
>         [countryId]     string|null
>         [language]      string|null
>         [languageId]    string|null
>         [comment] array

### mpaa()
* This method Gets the MPAA rating / Parental Guidance / Age rating for this title by country
* @return array
>     [0] array
>         [country]   string|null
>         [rating]    string|null
>         [comment]   array

### parentsGuide($spoil = false)
* This method Gets Info for parents like Violence, Drugs. Alcohol etc
* @param $spoil bool include spoilers or not
* @return array (categorized)
>      [nudity] array
>          [severity]              string|null
>          [severityVotedFor]      int|null
>          [totalSeverityVotes]    int|null
>          [guideItems] array
>              [0] array
>                  [isSpoiler]     bool
>                  [guideText]     string

### top250()
* This method gets the position of a movie or tv show in the top 250 rank
* @note if no data is found or not in top250 0 is returned
* @return int

### plot($spoil = false)
* This method gets all title plots without Synopsis
* @param bool $poil include spoilers or not
* @return array
>     [0] array
>         [plot]      string|null
>         [author]    string|null

### tagline()
* This method gets all taglines from this title
* @return array
>      [0] string

### principalCredits()
* This method gets principal credits
* @note Limited to 3 items for each category
* @return array
>     [Director] array
>         [0] array
>             [name]      string|null
>             [imdbid]    string|null

### cast()
* This method gets all cast members, their played characters, Image url and comments
* @note thumbnail is cropped from center, set in config, default: 32x44 pixels
* @return array
>      [0] array
>          [imdb]          string|null
>          [name]          string|null
>          [alias]         string|null
>          [credited]      bool
>          [character]     array
>              [0] string|null
>          [comment] array
>          [thumb] string|null


### director()
* This method gets all directors of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### cinematographer()
* This method gets all cinematographers of this title
* Returns array of array(imdb: string , name: string , jobs: array[], attributes: array[], episode: array(total, year, endYear), titleFullImageUrl, titleThumbImageUrl)
* thumbnail size 140x207 fixed

### writer()
* This method gets all writers of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### producer()
* This method gets all producers of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### composer()
* This method gets all composers of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### stunts()
* This method gets all stunts credits of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### thanks()
* This method gets all thanks credits of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### visualEffects()
* This method gets all Visual Effects credits of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### specialEffects()
* This method gets all Special Effects credits of this title
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### voiceActor()
* This method gets all voice actors credits of this title
* @note those are normally listed under miscellaneous but now under voice actor - dubbing 
* @note thumbnail size is fixed 140x207
* @return array
>      [0] => Array
>          [imdb]                  string|null
>          [name]                  string|null
>          [jobs]                  array
>          [attributes]            array
>          [episode]               array
>              [total]     int|null
>              [year]      int|null
>              [endYear]   int|null
>          [titleFullImageUrl]     string|null
>          [titleThumbImageUrl]    string|null

### crazyCredit()
* This method gets all crazy credits of this title
* @return array
>      [0] string

### episode($thumb = true, $yearbased = false)
* This method gets all seasons/years and all episodes of this title
* **@NOTE! parameter $yearbased is changed to bool, default is false: season based**
* @note array indexes reflects the real season, year and Episode numbers
* @note they can start at 0 (pilot episode) Season/year/episode can be -1 (unknown episode)
* @note thumbnail width and height are in config, keep ratio in mind when changing!
* @param $thumb bool true: thumbnail is cropped from center, 224x126, false: full max width 1000p
* @param $yearbased bool episodes sorted, true: by year, false: by season, default: false
* @return array
>      [1] array        can be season number, year or -1 (Unknown)
>          [1] array          can be episode number or -1 (Unknown)
>              [imdbid]        string|null
>              [title]         string|null
>              [airdate]       string (e.g. 7 jun. 2010)
>              [airdateParts]  array
>                  [day]    int|null
>                  [month]  int|null
>                  [year]   int|null
>              [plot]     string|null
>              [season]   string can be season number, year or -1 (Unknown)
>              [episode]  string can be episode number or -1 (Unknown)
>              [imgUrl]   string|null

### isOngoing()
* This method returns whether a tv series is ended or still running.
* @return boolean (true: still running, false: ended or not a tv series)

### goof($spoil = false)
* This method gets all goofs from goofs page of this title
* @param $spoil false: exclude spoilers, true: include spoilers
* @return array
>      [factualError] array
>          [0] array
>              [content] string|null
>              [isSpoiler] bool|false

### quote()
* This method gets all quotes from quotes page of this title.
* @return array
>      [0] array
>          [0] string

### trivia($spoil = false)
* This method gets all trivia from trivia page of this title. Default spoilers are excluded.
* @param bool $spoil include spoilers or not
* @return array
>      [uncategorized] array
>          [0] array
>              [content]       string|null
>              [names]         array
>              [trademark]     string|null
>              [isSpoiler]     bool|false

### soundtrack()
* This method gets all soundtracks listed at the soundtrack page of this title.
* @note [credits]: all credit lines as text, each index one creditline
* @note [creditSplit]: credits split by type, name, nameId and attribute
* @note [comment]: if not a credited person, it is considered comment as plain text
* @return array
>      [0] array
>          [soundtrack]  string Dangerous
>              [credits] array
>                  [0]  string Performed by The Doobie Brothers
>                  [1]  string Written by Patrick Simmons (as Pat Simmons)
>                  [2]  string Published by Soquel Songs and ASCAP
>                  [3]  string Courtesy of Capitol Records
>              [creditSplit] array
>                  [creditors] array
>                      [0] array
>                          [creditType]  string Written by
>                          [name]        string Patrick Simmons
>                          [nameId]      string 2003944
>                          [attribute]   string as Pat Simmons
>                  [comment] array
>                      [0]  string Courtesy of Capitol Records

### location()
* This method gets all filming locations listed at the locations page of this title.
* @note real: the actual real location, movie: the scene in the movie
* @return array
>      [0] array
>          [real] string|null
>          [movie] array
>              [0] string|null

### prodcompany()
* This method gets all production companies that worked on this title
* @return array
>     [0] array
>         [name]          string|null
>         [id]            string|null
>         [country]       string|null
>         [attribute]     array
>             [0] string|null
>         [year]           int|null

### distcompany()
* This method gets all distribution companies that worked on this title
* @return array
>     [0] array
>         [name]          string|null
>         [id]            string|null
>         [country]       string|null
>         [attribute]     array
>             [0] string|null
>         [year]           int|null

### specialcompany()
* This method gets all special effects companies that worked on this title
* @return array
>     [0] array
>         [name]          string|null
>         [id]            string|null
>         [country]       string|null
>         [attribute]     array
>             [0] string|null
>         [year]           int|null

### othercompany()
* This method gets all miscellaneous companies that worked on this title
* @return array
>     [0] array
>         [name]          string|null
>         [id]            string|null
>         [country]       string|null
>         [attribute]     array
>             [0] string|null
>         [year]           int|null

### connection()
* This method gets all connections from this title related to other titles.
* @return array
>     [featuredIn] array
>         [0] array
>             [titleId]       string|null
>             [titleName]     string|null
>             [titleType]     string|null
>             [year]          int|null
>             [endYear]       int|null
>             [seriesName]    string|null
>             [description]   string|null

### extSites()
* This method gets external websites with info of this title, excluding external reviews.
* @return array
>     [misc] array
>        [0] array
>            [label]     string|null
>            [url]       string|null
>            [language]  array
>                [0] string|null

### budget()
* This method gets production budget
* @return array
>     [amount]     int|null
>     [currency]   string|null

### gross()
* This method gets Info about Grosses, ranked by amount
* @note areatype: part of the world for this gross (world wide, domestic etc)
* @return array
>     [0] array
>         [areatype]  string|null
>         [amount]    int|null
>         [currency]  string|null

### interests()
* This method gets the real interests (incl language interests) like found on top titlepage
* @note interests are not in public GraphQL API, this is an almost perfect alternative
* @return array
>     [0] array
>         [interestId]    string in0000095
>         [displayName]   string Dark Fantasy

### interestingKeywords()
* This method is an alternative for interests() based on interesting keywords
* @note It is a mix of interesting keywords and main genres
* @return array
>     [0] string Dark Fantasy
>     [1] string Psychological Horror

### keyword()
* This method gets all keywords listed at keywords page of this title
* @return array
>     [subgenre] array
>         [0] array
>             [id]     string|null kw0531435
>             [text]   string|null zombie horror

### alternateversion()
* This method gets all alternative versions of this title
* @return array
>     [0] string

### mainphoto($amount = 6)
* @note THIS METHOD IS CHANGED
* This method gets (default 6) photo’s from photo page of this title
* @note thumbUrl quality level 75, height set in config, variable width (default: 100px)
* @note largeUrl quality level 100, max width 1000 pixels
* @note fullUrl untouched as is url, Warning this can be a very large image!
* @parameter int $amount controls how many photos are returned (max 9999)
* @return array
>      [0] array
>          [id]                string rm3498209025
>          [origImgWidth]      int 1100
>          [origImgHeight]     int 733
>          [thumbUrl]          string (e.g. @._V1_QL75_UX151_.jpg)
>          [largeUrl]          string (e.g. @._V1_QL100_UX1000_.jpg)
>          [fullUrl]           string (e.g. @._.jpg)

### video()
* This method gets all videos from videos page of this title
* Thumbnail width and height are set in config, default: 250x140px
* Include mature content or not is set in config, default: true (include mature content)
* To include only trailers is set in config, 'all' (all videos), 'trailer' (trailers only) default: trailer
* Returns categorized array of videos
*     [Trailer] => Array
*          [0] => Array()
*              [id] =>          (string) (videoId) 4030506521
*              [name] =>        (string) (Name of the video) A Clockwork Orange
*              [runtime] =>     (int) (in seconds!) 130
*              [description] => (string) description text
*              [titleName] =>   (string) (name of the title) A Clockwork Orange
*              [titleYear] =>   (int) 1971
*              [playbackUrl] => (string) https://www.imdb.com/video/vi4030506521/ (this is playable in browser)
*              [fullPlaybackUrls] => Array()
*                  [0] => array()
*                      [url] =>        string
*                      [mimeType] =>   string MP4
*                      [definition] => string DEF_SD
*              [fullPreviewUrls] => Array[]
*                  [0] => array()
*                      [url] =>        string
*                      [mimeType] =>   string MP4
*                      [definition] => string DEF_SD
*              [imageUrl] =>           string 

### mainaward()
* This method gets prestigious Award Summary. Those are the listed on the title page, it includes only prestigious ones.
* Returns array ([award]: string , [nomination]: int , [wins]: int)

### award()
* This method gets all awards from a title
* Sort is fixed by: PRESTIGIOUS, order: DESC (prestigious first, highest first, just like the imdb awards page)
* This method uses 2 parameters, $winsOnly and $event:
>       @parm $winsOnly Default: false Set to true will only get won awards
>       @param $event Default: "" with this you can limit the results to specific events like oscar
>           Possible values for $event:
>           "ev0000003" (Academy Awards USA) (Oscar)
>           "ev0000223" (Primetime Emmy Awards) (Emmy Award)
>           "ev0000292" (Golden Globes USA) (Golden Globe)
>           "ev0000471" (National Society of Film Critics Awards, USA)
>           "ev0000004" (Academy of Science Fiction, Fantasy & Horror Films, USA)
>           "ev0000123" (BAFTA Awards)
>           "ev0000296" (Satellite Awards)
>           "ev0000453" (MTV Movie + TV Awards)
>           "ev0000511" (Online Film Critics Society Awards)
>           "ev0000786" (Empire Awards, UK)
>           "ev0001644" (DVD Exclusive Awards)
>           "ev0002704" (Online Film & Television Association)
>           "ev0002990" (Awards Circuit Community Awards)
>           "ev0003023" (Golden Schmoes Awards)
>           "ev0000133" (Critics Choice Awards)
>           "ev0000403" (London Critics Circle Film Awards)
>           "ev0000530" (People's Choice Awards, USA)
>           There are even more..

* Returns array[festivalName][0..n] of  of array(
* awardYear: int (-1 if no data) The year of the event
* awardWinner: Bool true or false True if won
* awardCategory: The category from the award like best actor
* awardName: Name of the award like Oscar
* awardPerons array:
    * creditId Id of the credited person
    * creditName Name of the credited person
    * creditNote Any comments added
    * nameFullImageUrl (string) max width 1000 pixels
    * nameThumbImageUrl (string) 140x207 pixels fixed
* awardNotes: Any notes like Based on the novel
* awardOutcome: Like Nominee or Winner
* total array
    * win Total wins (int)
    * nom Total Nominated (int)

### sound()
* This method gets all sound formats of this title
* Returns array of array(type: string, attributes: array())

### color()
* This method gets all color formats of this title
* Returns array of array(type: string, attributes: array())

### aspectRatio()
* This method gets all aspect ratio formats of this title
* Returns array of array(type: string, attributes: array())

### camera()
* This method gets all camera types used in this title
* Returns array of array(type: string, attributes: array())

### featuredReview()
* This method gets 5 featured reviews of a title. (only 5 available)
* Returns:  array of array(authorNickName|string, authorRating|int, summaryText|string, reviewText|string, submissionDate|iso date string)

### isAdult()
* This method gets adult status of this title
* Returns bool

### watchOption()
* watch options by category for this title
* @Note: (DEC 2024) Only Amazon providers are returned, no others!
* logo thumbnail is PNG, fixed 250x250 pixels
* @return categorized array()

> * [rent/buy] => Array()
> *     [0] => Array
> *         [providerId] =>     (string) amzn1.imdb.w2w.provider.prime_video
> *         [providerName] =>   (string) Prime Video
> *         [logoUrl] =>        (string) (PNG!) https://m.media/*/6e._V1_QL100_UX250_.png

### productionStatus()
* This method Get current production status of a title<br>
      e.g. Released, In Development, Pre-Production, Complete, Production etc.
* Returns string

### news()
* Get news items about this title, max 100 items!
* Thumbnail, fixed 500x281 pixels
* @return array() of array()

> *      [id] =>                 (string)
> *      [title] =>              (string) e.g. The best movies on Netflix right now
> *      [author] =>             (string) e.g. The A.V. Club
> *      [date] =>               (string) e.g. 2024-12-01T02:00:00Z
> *      [extUrl] =>             (string) e.g. https://www.avclub.com/1842540580
> *      [extHomepageUrl] =>     (string) e.g. http://www.avclub.com/content/home
> *      [extHomepageLabel] =>   (string) e.g. avclub.com
> *      [textHtml] =>           (string) (including html)
> *      [textText] =>           (string)
> *      [thumbnailUrl] =>       (string)

### checkRedirect()
* This method is a helper that Checks if imdbid is redirected to another id or not.
* It sometimes happens that imdb redirects an existing id to a new id.
* If user uses search class this check isn't necessary as the returned results already contain a possible new imdbid
* @var $this->imdbID The imdbid used to call this class
* @var $titleImdbId the returned imdbid from Graphql call (in some cases this can be different)
* @return $titleImdbId (the new redirected imdbId) or false (no redirect)<br>
Extra info about this:

> IMDb data is constantly being updated, both with the addition of new data and enhancement of the quality of existing data. While there is only ever one unique IMDb identifier, there are, on occasion, instances where there might be duplicate entries for the same entity. This could happen, for instance, if multiple users have contributed data for the same entity (e.g. the same person) under different identifiers (e.g. different name ids). In this case IMDb maintains both identifiers in the data set, effectively duplicating the data. This allows you to continue using any matching you have between IMDb identifiers and other identifiers. To identify when this is the case a remappedTo field is included in the bulk data sets and the title.meta.canonicalId and name.meta.canonicalId field is included in the API. From these fields, you get the new preferred identifier for that entity.

> The Big Bang Theory pilot episode has multiple Title ID entries referring to the same episode: tt1044014 (the Title ID that has been remapped) and tt0775431 (the preferred Title ID). When you retrieve either the remappedTo value from the Bulk Data or the title.meta.canonicalId for Title ID tt1044014, you will receive the preferred Title ID tt0775431.
