# Table of Contents

* [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Twitch#available-format-codes)
* [Format examples](https://github.com/JimmyAppelt/Snaz/wiki/Twitch#format-examples)
* [Change - Game / Status](https://github.com/JimmyAppelt/Snaz/wiki/Twitch#change---game--status)
* [Specific notes](https://github.com/JimmyAppelt/Snaz/wiki/Twitch#specific-notes) 

# Available format codes

Code | Outputs
------------ | -------------
$viewers | amount of current viewers  

# Format examples

Example format | Live output
------------ | -------------
$viewers | 1423
Viewers: $viewers | Viewers: 1423 
Foo: $viewers | Foo: 1423 

# Change - Game / Status

### Custom game
The file where you can add predefined game names can be found in `~/Data/games-custom.json`

File contents:

```json
{
  "Games": {
    "1": "My custom game name",
    "2": "My second custom game name"       
  }
}
```

# Specific notes

* It's recommended to set the request time to 60 seconds or higher 


