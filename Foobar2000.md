# Table of Contents

* [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#available-format-codes)  
* [Format examples](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#format-examples)  
* [Specific notes](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#specific-notes)  
* [Which is the default window title notation of Foobar2000 ?](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#which-is-the-default-window-title-notation-of-foobar2000-)
* [Which is the Custom Capture window title for Foobar2000 ?](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#which-is-the-custom-capture-window-title-for-foobar2000-)
* [Why would i need to use Custom Capture ?](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#why-would-i-need-to-use-custom-capture-)
* [I don't get album data for a specific song, hows that ?](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#i-dont-get-album-data-for-a-specific-song-hows-that-)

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

### Which is the default window title notation of Foobar2000 ?

The default notation `[%album artist% - ]['['%album%[ CD%discnumber%][ #%tracknumber%]']' ]%title%[ '//' %track artist%]`

### Which is the Custom Capture window title for Foobar2000 ?

The Custom Capture notation `%title% '♫' %artist% '♫' %track artist%  '♫' %albumartist%`

### Why would i need to use Custom Capture ?

In case you have a large amount of songs that where snaz is unable to find the correct artist name and/or song name, u have this option to turn on (make sure you use the Custom Capture window title if you turn this feature on). I still advice to contact me if you have such an issue. Most probably you are using a custom window text title and not the default one. The window title notation however is very important to capture the correct data.

If you don't care ... you can always leave it in the custom capture notation and enjoy !

### I don't get album data for a specific song, hows that ?

If the artist and/or song name are incorrectly spelled it is perfectly normal that you are not receiving an album name or album image