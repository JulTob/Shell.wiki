# Environment Variables

    export [variablename]=[Value]  Builds or rebuilds a var
    $[variablename]                Reference to variable value
    export [var]=...:[var]         Appends
    env                            Shows all environment variables 
    echo $[var]                    Shows value of var

***

`$COLUMNS`    
##### The columns size
___
`$LINES `     
##### The Lines size.
___
` $PATH`       
##### Where your Program Files are
######   Add a directory to your path:

`PATH=$PATH:/new/dir/here `    
###### Adds the new PATH to search as a Shell's Variable (will be lost when closed)

___
`$LOGNAME`    
##### User's name logged in



# General Variables

    [variablename]=[Value]         Builds or rebuilds a var
    $[variablename]                Reference to variable value
    numbers='one two three'        Makes a list 
    echo $numbers                  Prints the list as writen
