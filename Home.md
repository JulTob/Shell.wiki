# SHELL
###     Interpreter
###     Comands are little programs
_____________

# Basic shells:

## $
Shell Prompt:
- Shell Expects commands

_______________
## 'single quotes'
###    Literally whats inside the ''
-           cd '..' goes to a directory named ..
____________
## [sqbrackets]   
### Arguments for notes
____________
## ;     
### Semicolon
____________
## _     
### Separator. Lets you concatenate commands.
____________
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



alias
_____   Renames a command

        alias     shows all aliases
        alias shellme= 'grep shell 'dictionary.txt''
        alias ll='ls -la' 
                          save in .bash_profile to have them permanently



Shell's Environment Variables
_______________
$COLUMNS    The columns size
$LINES      The Lines size
$PATH       Where your Program Files are
            Add a directory to your path:
            PATH=$PATH:/new/dir/here     Adds the new PATH to search as a Shell's Variable (will be lose when closed)
$LOGNAME    User's name logged in



Shell's General Variables
_________________________
    
                  [variablename]=[Value]
                  $[variablename]           Reference to variable value
                  numbers='one two three'   Makes a list 
                  echo $numbers             Prints the list as writen
                  
      
Shell Scripts
_____________  Shell commands as programming language
# in file .bash_profile
PATH=$PATH:Users/student/bin

   ...............
   #In Linux
   if (-f ~/.bashrc ] ; then
      source ~/.bashrc
   fi
   ...............
