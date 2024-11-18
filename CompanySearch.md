### Description of the working
Search IMDb for companies matching input search string<br>
The results can be used as input for advancedTitleSearch class to get titles based on this company<br>
Or the results can be used as input for Company class to get company info<br>

### Calling the class

`$imdb = new \Imdb\CompanySearch();`<br>
`$results = $imdb->search("warner brothers");`

### Config Option:

* $companySearchAmount: 30 (this limits the search results, default: 30)

### Search parameter
* $company: input search string including double quotes<br>

### Results

@return Title[] array of Titles<br>
     array[]
>           ['id']         string      imdbid of the found company
>           ['name']       string      Name of the found company
>           ['country']    string      Country of the found company
>           ['type']       string      Company type like Distributor