# Table of Contents

* [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Winamp#available-format-codes)  
* [Format examples](https://github.com/JimmyAppelt/Snaz/wiki/Winamp#format-examples)  
* [Specific notes](https://github.com/JimmyAppelt/Snaz/wiki/Winamp#specific-notes)  

### Available format codes

Code | Outputs
------------ | -------------
$artist | artist name
$song | song name
$album | album name
$artist_upper | ARTIST NAME
$song_upper | SONG NAME
$album_upper | ALBUM NAME   

### Format examples

Example format | Live output
------------ | -------------
$artist - '$song' | Faith No More - 'Easy'
Artist: $artist Song: $song | Artist: Faith No More Song: Easy
$artist - '$song' - $album | Faith No More - 'Easy' - Angel Dust
$artist - foo - '$song' | Faith No More - foo - 'Easy'
$artist_upper - foo - '$song' | FAITH NO MORE - foo - 'Easy'

### Specific notes

* Album and album art are queried from online API and requires [authentication](https://github.com/JimmyAppelt/Snaz/wiki/Spotify-API-credentials).