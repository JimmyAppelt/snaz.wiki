# Table of Contents

* [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Twitch#available-format-codes)
* [Format examples](https://github.com/JimmyAppelt/Snaz/wiki/Twitch#format-examples)
* [Change - Game / Status](https://github.com/JimmyAppelt/Snaz/wiki/Twitch#change---game--status)
* [Specific notes](Twitch#specific-notes)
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

Original file contents:

```json
{
  "Games": {
    "1": "My custom game name",
    "2": "My second custom game name"       
  }
}
```

You can change or add you're predefined game title like so:

```json
{
  "Games": {
    "1": "My game title 1",
    "2": "My game title 2",
    "3": "My game title 3"      
  }
}
```

# Specific notes

* It's recommended to set the request time to 60 seconds or higher 


