# Table of Contents

1. [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Chrono-Up#1-available-format-codes)
2. [Format examples](https://github.com/JimmyAppelt/Snaz/wiki/Chrono-Up#2-format-examples)

### 1. Available format codes

Code | Outputs
------------ | -------------
$h | hours
$m | minutes 
$s | seconds
$s | seconds
$totalminutes | total minutes

### 2. Format examples

Example format | Live output
------------ | -------------
$h:$m | 10:15 
$h:$m:$s | 10:15:35
$totalminutes:$s | 25:35 *(Will count hours and minutes together 10:15:35 will be 25 minutes)*
Going live in: $h:$m:$s | Going live in: 10:15:35
$h foo $m minutes $s seconds| 10 foo 15 minutes 35 seconds
