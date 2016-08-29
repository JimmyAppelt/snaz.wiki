# Table of Contents

1. [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Time#1-available-format-codes)
2. [Format examples](https://github.com/JimmyAppelt/Snaz/wiki/Time#2-format-examples)

### 1. Available format codes

Code | Outputs
------------ | -------------
$h | hours
$m | minutes 
$s | seconds
$tt | AM/PM  

(For $tt to work > enable `Times in Am/Pm($tt)` in the Time module)

### 2. Format examples

Example format | Live output
------------ | -------------
$h:$m:$s | 16:15:35
$h:$m | 16:15 
$h:$m:$s $tt | 04:15:35 PM 
$h:$m $tt | 04:15 PM
$h foo $m $tt | 04 foo 15 PM
