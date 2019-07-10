## Objetivos
1. Entender de manera basica el poxis process API.
2. Interctuar con las llamadas fork, exec y wait.

## Resumen
En la siguiente sección a modo de repaso se mostrarán 4 ejemplos sencillos que abordan los principales conceptos básicos necesarios para el desarrollo de la práctica. Estos ejemplos se encuentran disponibles en el siguiente [enlace](https://github.com/so-udea/lab-procesos/tree/master/codigo).

### Ejemplo 1:
Hacer un programa que despliegue el PID de un proceso. Adicionalmente el programa deberá aumentar cada segundo una variable en el rango 0 a 2. 

**Solución**: En la siguiente figura se muestra la jerarquía de procesos simplificada. 

![fig_ex1_jer](https://github.com/so-udea/lab-procesos/blob/master/imagenes/ex1_fam.png?raw=true)

A continuación se muestra el código [example1.c](https://github.com/so-udea/lab-procesos/blob/master/codigo/example1.c) asociado:

```C

#include <stdio.h>
#include <unistd.h>

/*
gcc -Wall example1.c -o example1.out

-> sleep
-> getpid
*/

int main (void){
  int pid_proceso = getpid();
  printf("Empezando proceso %d\n", pid_proceso);
  for(int i = 0; i < 3; i++) {
    sleep(1);
    printf("i = %d\n", i);
  }
  printf("Finalizando proceso %d\n", pid_proceso);
  return 0;
}
```

### Ejemplo 2: 
Hacer un programa que genere dos procesos. Por un lado el proceso padre, el cual contará en el rango 0 a 2 cada segundo; por otro lado el proceso hijo, el cual contará también cada segundo números dentro del rango 0 a (2 + 3), es decir, 0 a 5. El programa padre no esperará a que el hijo culmine en caso de acabar primero. 

**Solución**: En la siguiente figura se muestra la jerarquía de procesos simplificada. 

![fig_ex2_jer](https://github.com/so-udea/lab-procesos/blob/master/imagenes/ex2_fam.png?raw=true)

En la siguiente figura, se muestra el comportamiento de los procesos tras la llamada fork:

![fig_ex2_calls](https://github.com/so-udea/lab-procesos/blob/master/imagenes/ex2_calls.png?raw=true)

Finalmente, a continuación se muestra el código [example2.c](https://github.com/so-udea/lab-procesos/blob/master/codigo/example2.c) asociado:

```

#include <stdio.h>
#include <unistd.h>

/*
gcc -Wall example2.c -o example2.out
-> sleep
-> getpid
-> fork
*/

int main (void){
  char rol;
  int fin = 2;
  int i;
  printf("Empezando proceso %d\n", getpid());  
  if(fork() == 0) {
     // Código hijo
     rol = 'H';
     printf("Empezando proceso %d\n", getpid()); 
     fin = fin + 3;
     for(i = 0; i < fin; i++) {
       sleep(1);
       printf("%c -> i = %d\n",rol ,i);
     }
   }
   else {
     // Código padre
     rol = 'P';
     for(i = 0; i < fin; i++) {
       sleep(1);
       printf("%c -> i = %d\n",rol ,i);
     }
   }
   // Código ejecutado por ambos (para el caso)
   printf("%c -> i = %d\n",rol ,i);
   printf("Finalizando proceso %d\n", getpid());
   return 0;
}
```

### Ejemplo 3: 
Hacer un programa que genere dos procesos. Por un lado el proceso padre, el cual contará en el rango 0 a 2 cada segundo; por otro lado el proceso hijo, el cual contará también cada segundo números dentro del rango 0 a (2 + 3), es decir, 0 a 5. El programa padre esperará a que el hijo culmine en caso de acabar primero. 

**Solución**: En la siguiente figura se muestra la jerarquía de procesos simplificada. 

![fig_ex3_jer](https://github.com/so-udea/lab-procesos/blob/master/imagenes/ex3_fam.png?raw=true)

En la siguiente figura, se muestra el comportamiento de los procesos tras la llamadas fork y wait:

![fig_ex3_calls](https://github.com/so-udea/lab-procesos/blob/master/imagenes/ex3_calls.png?raw=true)

Finalmente, a continuación se muestra el código [example3.c](https://github.com/so-udea/lab-procesos/blob/master/codigo/example3.c) asociado:

```C

#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

/*
gcc -Wall example3.c -o example3.out

-> sleep
-> getpid
-> fork
-> wait
*/
int main (void){
  char rol;
  int fin = 2;
  int i;
  int estado;
  printf("Empezando proceso %d\n", getpid());  
  if(fork() == 0) {
     // Código hijo
     rol = 'H';
     printf("Empezando proceso %d\n", getpid()); 
     fin = fin + 3;
     for(i = 0; i < fin; i++) {
       sleep(1);
       printf("%c -> i = %d\n",rol ,i);
     }
   }
   else {
     // Código padre
     rol = 'P';
     for(i = 0; i < fin; i++) {
       sleep(1);
       printf("%c -> i = %d\n",rol ,i);
     }
   }
   // Código ejecutado por ambos (para el caso)
   printf("%c -> i = %d\n",rol ,i);
   // Espera del padre
   int pid_h_espera = wait(&estado);
   if (pid_h_espera == 0) {
     printf("Bien chino - status: %d\n",estado);
     printf("Finish him: %d\n", pid_h_espera);
   }
   else {
     printf("Esperando al chino - status: %d\n",estado);
     printf("pid espera: %d\n", pid_h_espera);
   }   
   printf("\n");
   printf("Finalizando proceso %d\n", getpid());
   return 0;
}
```

### Ejemplo 4: 
Hacer un programa que genere dos procesos, sin embargo cada uno de estos tendrá su propia imagen. En lo que respecta al padre, cuando el proceso asociado a este mostrará un mensaje que diga Padre en pantalla, por otro lado, el proceso hijo desplegará de una variable entre 0 y 2 como en el caso del ejemplo 1. Para el caso, el padre deberá llamar al hijo con fork() y luego sobreescribir el clon hijo generado empleando exec().

**Solución**: En la siguiente figura se muestra la jerarquía de procesos simplificada. 

![fig_ex4_jer](https://github.com/so-udea/lab-procesos/blob/master/imagenes/ex4_fam.png?raw=true)

En la siguiente figura, se muestra el comportamiento de los procesos tras la llamadas fork y wait:

![fig_ex4_calls](https://github.com/so-udea/lab-procesos/blob/master/imagenes/ex4_calls.png?raw=true)

Finalmente, a continuación se muestran los códigos asociados al padre y al hijo.

**Código del proceso padre**: [example4_p.c](https://github.com/so-udea/lab-procesos/blob/master/codigo/example4_p.c)

```

#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

/*
gcc -Wall example4_p.c -o example4_p.out

-> sleep
-> getpid
*/
int main (void){
  int *status_code;
  printf("Padre -> \n");
  switch(fork()) {
    case 0:
      // Código del proceso hijo
      execl("./example4_h.out", "./example4_h.out", NULL);
    case -1: 
      // Error
      printf("ERROR!!!");
      break;
  }
  wait(status_code); // Ensayar sin comentarlo y comentándolo a ver que pasa
  printf("Esto no lo ejecutará el hijo\n");
  return 0;
}
```

**Código del proceso hijo**: [example4_h.c](https://github.com/so-udea/lab-procesos/blob/master/codigo/example4_h.c)

```C
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

/*
gcc -Wall example4_h.c -o example4_h.out

-> sleep
-> getpid
*/

int main (void){
  for(int i = 0; i < 3; i++) {
    sleep(1);
    printf("i = %d\n", i);
  }
  return 0;
}
```

Tomado de: https://docs.google.com/document/d/1PUFHytTmvH3coZrD5KEhvLmvlfA1GVFFfFyiwbVpoKo/edit#