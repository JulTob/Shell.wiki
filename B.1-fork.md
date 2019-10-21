# `fork`

Crear un proceso hijo.

```c
#include <sys/types.h> 
#include <unistd.h> 
pid_t fork(void);
```

## ⑃  Proceso hijo
Difiere de su proceso padre sólo en su **`PID`** y **`PPID`**. 

Usa páginas de copia-en-escritura (copy-on-write). 


En caso de éxito, se devuelve el PID del proceso hijo en el hilo de ejecución de su padre, y se devuelve un 0  en el hilo  de ejecución  del  hijo. 

En  caso de fallo, se devolverá un -1 en el contexto del padre, no se creará ningún proceso hijo, y se pondrá en _errno_ un valor apropiado. 

El punto del programa padre donde el proceso hijo comienza su ejecución es justo en el retorno de la función fork, al igualqueocurre con el padre.


```c
pid = fork();   
if (pid == -1){   
         perror("");   
         return -1;   
 }          
 elseif (pid == 0){ /* Child */   
         execvp(cmd->name, cmd->args);   
         perror(cmd->name);   
         exit(EXIT_FAILURE);  
 }         
 else /* Parent */  
         child_pid = wait(&status);
```
