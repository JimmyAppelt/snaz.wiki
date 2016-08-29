# Table of Contents

* [Available format codes]()
* [Format examples]()
* [Change - Game / Status]()
* [Specific notes]() 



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


