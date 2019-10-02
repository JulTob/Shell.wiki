# Shell Scripts
 #### Shell commands as a script

They start with  
`       #! `

And the kind of shell to execute

`#!/bin/sh`

#### Number of arguments
    $#

#### Arguments
     $0   Name of script
     $1   Arguments
     $2


### Exit
     exit 0     No errors
     exit n     Some error (check Error codes)

### Variables
#### Declaration
   VARIABLE=value
#### Call
   $VARIABLE
#### Assign from comand
   $(Cmd) or inverted tildes  `cmd`
   NOW=`date`
   DIR=$(pwd)