#  Redirections:
## `[command] > [file]`  
Change the output of command to the file. **Overwrites**!
  
- `echo Julio > ReadMe.txt`     Writes "Julio" and > redirects to ReadMe.txt
                     
                     
                     
##   `[command] < [file]`
Change the input of command to the file.
- `wc < ReadMe.txt`       Reads the number of words from file
                      
                      
                      
## `[command] >> [file]`
Append the output of command to the file, add at the end
- `echo Julio >> ReadMe.txt`
                      
                      
##   `[command] | [command]`
PIPE command. Takes output of left command as input of right command.

## `[command] 2> [file]`  
Change the output of the error message to the file. **Overwrites?**
  
- `echo Julio 2> ErrorLog.txt`     Writes "Julio" and > redirects error to ErrorLog.txt

## `[command] &> [file]`  
Change the standard output and the error message to the file. **Overwrites?**
- `echo Julio &> AllOut.txt`     Writes "Julio" and > redirects both standard output and error to AllOut.txt
     