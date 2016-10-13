# Table of Contents

* [Available format codes](Spotify-Web-Player#available-format-codes)  
* [Format examples](Spotify-Web-Player#format-examples)  
* [Specific notes](Spotify-Web-Player#specific-notes)  

### Available format codes

Code | Outputs
------------ | -------------
$artist | artist name
$song | song name
$album | album name   

### Format examples

Example format | Live output
------------ | -------------
$artist - '$song' | Faith No More - 'Easy'
Artist: $artist Song: $song | Artist: Faith No More Song: Easy
$artist - '$song' - $album | Faith No More - 'Easy' - Angel Dust
$artist - foo - '$song' | Faith No More - foo - 'Easy'

### Specific notes

* Album and album art are queried from online database.