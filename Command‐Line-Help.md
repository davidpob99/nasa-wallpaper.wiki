`nasa-wallpaper` is a command-line program that changes the desktop wallpaper to a NASA image.

**Usage**: `nasa-wallpaper [COMMAND]`

**Commands**:
  - `apod`: Set the APOD (Astronomical Picture of the Day)
  - `nasa_image`: Set a random image from the [NASA Image Library](https://images.nasa.gov/) that matches the given filters
  - `unsplash`: Set a random image from [NASA's account on Unsplash](https://unsplash.com/@nasa) (currently unavailable)
  - `license`: Print the licence of this program
  - `help`: Print the general help, or the help of the given command (e.g. `nasa-wallpaper help apod`)

**Options**:
  - `-h`, `--help`: Print help
  - `-V`, `--version`: Print version

For backwards compatibility, `-a` can be used instead of `apod` and `-n` instead of `nasa_image`. They must be the first argument (e.g. `nasa-wallpaper -a -l`).

## Commands

### `apod`

Sets the [APOD (Astronomical Picture of the Day)](https://science.nasa.gov/apod/) as wallpaper.

**Usage**: `nasa-wallpaper apod [OPTIONS]`

**Options**:
  - `-d`, `--date <DATE>`: Date of the APOD, in `YYYY-MM-DD` format. Default: today in US Eastern time
  - `-l`, `--low`: Use a lower resolution image (1024 pixels wide), when NASA's server can resize it. Otherwise, the full-size image is used
  - `-k`, `--key <API_KEY>`: **Deprecated.** The API no longer needs a key. This option is ignored and prints a warning
  - `-h`, `--help`: Print help

If the APOD for that date is not an image (e.g. a video), the wallpaper is not changed and a link to the original content is printed.

**Examples**:

```bash
# Today's APOD
nasa-wallpaper apod

# The APOD for 27 March 1999
nasa-wallpaper apod -d 1999-03-27

# Today's APOD in lower resolution
nasa-wallpaper apod -l
```

### `nasa_image`

Sets an image from the [NASA Image Library](https://images.nasa.gov/) as wallpaper. If more than one image matches the filters, a random one is chosen. All filters are optional and can be combined.

**Usage**: `nasa-wallpaper nasa_image [OPTIONS]`

**Options**:
  - `-q`, `--query <Q>`: Free text search terms to compare to all indexed metadata
  - `-c`, `--center <CENTER>`: NASA centre which published the media (e.g. `JSC`)
  - `-o`, `--location <LOCATION>`: Terms to search for in “Location” fields
  - `-i`, `--nasa_id <NASA_ID>`: The media asset's NASA ID
  - `-p`, `--phtographer <PHOTOGRAPHER>`: The primary photographer's name. The long option is currently misspelled in the program, so `-p` is recommended
  - `-t`, `--title <TITLE>`: Terms to search for in “Title” fields
  - `--year_start <YEAR_START>`: The start year for results, in `YYYY` format. Default: 1900
  - `--year_end <YEAR_END>`: The end year for results, in `YYYY` format. Default: the current year
  - `-h`, `--help`: Print help

**Examples**:

```bash
# Any image
nasa-wallpaper nasa_image

# An image related to Earth
nasa-wallpaper nasa_image -q earth

# An image with "moon" in the title, published by JSC between 1969 and 1972
nasa-wallpaper nasa_image --title moon --center JSC --year_start 1969 --year_end 1972
```

### `unsplash`

> **Currently unavailable:** the Unsplash endpoint used by the program no longer responds, so this command fails.

Sets a random image from [NASA's account on Unsplash](https://unsplash.com/@nasa) as wallpaper.

**Usage**: `nasa-wallpaper unsplash`

**Options**:
  - `-h`, `--help`: Print help

### `license`

Prints the licence of this program (Apache License 2.0).

**Usage**: `nasa-wallpaper license`

**Options**:
  - `-h`, `--help`: Print help
