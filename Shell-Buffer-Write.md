## Shell Buffer Write ##

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>

    char buf[80];
    sprintf (buf, "Existe al menos un parametro que no es un numero\n");
    write (1, buf, strlen (buf));

Este codigo sirve para escribir un string por la shell usando la función write
y alamcenando en un string de char llamado "buf" todos los datos que queremos
sacar por la terminal.