# IF


 if [expr]
 then 
    <cmd>
 else
    <cmd2>
 fi



# Conditional expresions

    -n string      Evalúa si la longitud de la cadena stringes mayor que cero
    -z string      Evalúa si la longitud de la cadena stringes cero 
    str1 = str2    Evalúa si la cadena str1 es igual a la cadena str2
    str1 != str2   Evalúa si la cadena str1 es diferente a la cadena str2
    int1 –eq int2  Evalúa si el número int1 es igual al número int2
    int1 –gt int2  Evalúa si el número int1es mayor que el número int2 
    int1 –lt int2  Evalúa si el número int1es menor que el número int2
    -e file        Evalúa si el fichero file existe
    -d file        Evalúa si el fichero file existe y es un directorio
    ! expression   Evalúa si es falso