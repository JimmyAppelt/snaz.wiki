# Table of Contents

1. [Available format codes](https://github.com/JimmyAppelt/Snaz/wiki/Countdown#available-format-codes)
2. [Which is the Custom Capture window title for Foobar2000 ?](https://github.com/JimmyAppelt/Snaz/wiki/Foobar2000#which-is-the-custom-capture-window-title-for-foobar2000-)

### Available format codes

`$d` outputs `days`  
`$h` outputs `hours`  
`$m` outputs `minutes`  
`$s` outputs `seconds`  
`$totalminutes` outputs `total amount of minutes`

Code | Outputs
------------ | -------------
$d | days
$h | hours
$m | minutes 
$s | seconds 
$totalminutes | total amount of minutes   

### Format examples

Example format | Live output
------------ | -------------
$h hour $m minutes  $s seconds | 1 hour 15 minutes 35 seconds
$hh $mm $ss | 1h 15m 35s 
$h:$m:$s | 1:15:35 
$h:$m | 1:15
$totalminutes:$s | 75:15  

The Custom Capture notation `%title% '♫' %artist% '♫' %track artist%  '♫' %albumartist%`