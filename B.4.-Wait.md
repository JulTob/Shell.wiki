# ⏳ Wait

```c
#include <sys/types.h> 
#include <sys/wait.h> 
pid_twait(int *status); 
pid_twaitpid(pid_tpid, int *status, intoptions);

```

Suspende la ejecución del proceso actual hasta que un proceso hijo ha terminado. 

`waitpid` suspende la ejecución del proceso en curso hasta que un hijo especificado por el argumento `pid` ha  terminado. 

El ID del proceso del hijo que terminó, o -1 en caso de error (errno se pone a un valor apropiado)