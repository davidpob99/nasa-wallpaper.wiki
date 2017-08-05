# SYNOPSIS
`nasa-wallpaper <secondary options> [-T TARGET] [main options]`
# TARGET
Use gnome, cinnamon, lxde, xfce or mate according with your desktop enviroment.
# MAIN OPTIONS
## -a
Use the APOD (Astronomical Picture of the Day). https://apod.nasa.gov/apod/

## -n
Use the NASA Image Library. https://images.nasa.gov/

##-v
Print the version number.

## -r
Delete cache saved in $HOME/.nasa-wallpaper.

# SECONDARY OPTIONS
## FOR THE APOD IMAGE (-a):
### `-d [YYYY-MM-DD]`
Select the date you want to use the APOD of that day.

### `-k [API_KEY]`
Change the dafault API key. You can get one in https://api.nasa.gov/index.html#apply-for-an-api-key

## FOR THE NASA IMAGE (-n):
### `-c [CENTER]`
Select the NASA center which published the media.

### `-p [PHOTOGRAPHER]`
Select the primary photographer's name.

### `-P [SECONDARY_CREATOR]`
Select A secondary photographer's name.

### `-y [YYYY]`
Select the start year for results.

### `-Y [YYYY]`
Select the end year for results.

### `-e [EXPLANATION]`
Search words in the picture's explanation. If there is more than one word, use quotes.

### `-E [SECONDARY_EXPLANATION]`
Just another explanation field.

### `-w [KEYWORDS]`
Search words in the picture's keywords. If there is more than one word, use commas. DO NOT use spaces.

### `-i [NASA_ID]`
Select the picture's NASA ID.

### `-q [GENERAL_SEARCH]`
Free text search terms to compare to all indexed metadata.

### `-l [LOCATION]`
Search the place where the photo was taken.

### `-t [TITLE]`
Search words in the title field. DO NOT use spaces.