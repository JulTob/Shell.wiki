# grep
##     Global Regular Expression Print
###     Returns the lines of file with certain data pattern (word)

     grep [OPTIONS] PATTERN [FILE...]
     grep shell 'dictionary.txt'            Returns all the lines with 'shell' at some place (seashell, shellac...)
     grep shell 'dictionary.txt' | less     Sends the lines to less to read easily
     curl -L 'http://google.com' | grep go  Searchs lines in Google.com for "go" 
     grep shell 'dictionary.txt' | wc       How many lines with shell in dictionary? (Word Count)
     grep -c shell 'dictionary.txt'         How many lines with shell in dictionary? (Count extention)
     grep --color shell 'dictionary.txt'    colors "shell" in the lines
     grep -n shell 'dictionary.txt'         line where found
     grep -i shell 'dictionary.txt'         ignore case sensitivity
     grep -w shell 'dictionary.txt'         lines WITHOUT pattern

### Metacharacters for patterns 
    .    Not an end of line     ma.      man max mar ...
