## Terminación normal del proceso
```c
#include <stdlib.h> 
void exit(int status); 
```
Terminación normal del proceso y devolución de status al proceso padre. 

Todos los flujos abiertos se vuelcan y cierran. 

EXIT_SUCCESS y EXIT_FAILURE. 

No devuelve nada ni regresa