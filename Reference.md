## Synopsis
`nasa-wallpaper <secondary options> [main options]`

## Main options
### -a, --apod
Get the [APOD (Astronomical Picture of the Day)](https://apod.nasa.gov/apod/)

### -n, --nasa_image
Get an image from the [NASA Image Library](https://images.nasa.gov/)

### -u, --unsplash
Get a random image from the [NASA's account in Unsplash](https://unsplash.com/@nasa)

### -V, --version
Print the version number

### --license
Print the license agreement

## Secondary options
### For the APOD image (-a):
#### `-d [YYYY-MM-DD]`
Select the date you want to use the APOD of that day.

#### `-k [API_KEY]`
Change the dafault API key. You can get one in https://api.nasa.gov/index.html#apply-for-an-api-key

#### `-l`
Use the low definition image. It is faster than the HD photo

### For the NASA Image Library (-n):
#### `-q, --query [Q]`
Free text search terms to compare to all indexed metadata.

#### `-c, --center [CENTER]`
NASA center which published the media

#### `-o, --location [LOCATION]`
Terms to search for in "Location" fields

#### `-i, --nasa_id [NASA_ID]`
The media asset's NASA ID

#### `-p, --photographer [PHOTOGRAPHER]`
The primary photographer's name

#### `-t, --title [TITLE]`
Terms to search for in "Title" fields

#### `--year_start [YEAR]`
The start year for results. Format: YYYY

#### `--year_end [YEAR]`
The end year for results. Format: YYYY