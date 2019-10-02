# Environment Variables

    export [variablename]=[Value]  Builds or rebuilds a var
    $[variablename]                Reference to variable value
    export [var]=...:[var]         Appends
    env                            Shows all environment variables 
    echo $[var]                    Shows value of var

***

`$HOME`    
##### Personal directory
___
`$HOSTNAME `     
##### Machine's name
___
` $PATH`       
##### Where your Program Files are
######   Add a directory to your path:

`PATH=$PATH:/new/dir/here `    
###### Adds the new PATH to search as a Shell's Variable (will be lost when closed)

___
`$SHELL`    
##### Default shell
___
`$TERM`    
##### Terminal type
___
`$LOGNAME`    
##### User's name logged in
___
`$USER`    
##### User's name
___
`$?`    
##### Error respones
___
`$COLUMNS`    
##### The columns size
___
`$LINES `     
##### The Lines size.


# General Variables

    [variablename]=[Value]         Builds or rebuilds a var
    $[variablename]                Reference to variable value
    numbers='one two three'        Makes a list 
    echo $numbers                  Prints the list as writen
