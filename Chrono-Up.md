# Table of Contents

* [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Chrono-Up#available-format-codes)
* [Format examples](https://github.com/JimmyAppelt/Snaz/wiki/Chrono-Up#format-examples)

## Available format codes

Code | Outputs
------------ | -------------
$d | days
$h | hours
$m | minutes 
$s | seconds
$totalminutes | total minutes

## Format examples

Example format | Live output
------------ | -------------
$h:$m | 10:15 
$h:$m:$s | 10:15:35
$d days and $h:$m:$s | 2 days and 10:15:35
$d days $h hours $m minutes $s seconds | 2 days 10 hours 15 minutes 35 seconds
$totalminutes:$s | 25:35 *(e.g. 10:15:35 will be 25 minutes)*
$h foo $m minutes $s seconds| 10 foo 15 minutes 35 seconds
