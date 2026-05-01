## Segmentacion

Organizacion de la memoria:

La memoria se organiza en 
- bytes             --> 1 byte = 8 bits
- words
- double words
- cuadruple words

Los 8 bits es la unidad minima que permite representar información con sentido logico: Los caracteres del teclado y mas todavía.

Se construye hardware que permita trabajar con multiplos de esta unidad minima, el **byte**.

En lenguajes de tipado, el mismo tipado impone restricciones sobre el tamaño que va a ocupar la variable, en memoria.

El $\mu C$ utiliza memorias para organizar los programas, guardar datos, ejecute programas, etc. y estor equiere una organizacion que consta de dos opciones:

#### Segmentos
- Bloques de memoria de tamaño variable.
- Contienen informacion de la misma clase, por ejemplo: Codigo, datos, pila.
- Se contruye el mecanismo de protección.
- Intel basa el control de la memoria en la segmentacion, por eso **siempre está activada**.

##### Páginas
- Son trozos/bloques de longitud fija en los que la paginacion divide el espacio de memoria.
- En el Pentium, tienen un tamaño de 4KB ó 4MB.
- Es optaqtiva y funciona cuando es activada por el programador de sistemas.

Paginacion y segmentacion son tecnicas **complementarias**. Ambas introducen ventajas particulares en la gestión de la memoria virutal.

El uso de uno, no implica no usar el otro.

#### Modo de direccionamiento REAL

En el Pentium, cada vez que se reinicia o se pone en marcha comienza trabajando en **Modo Real** por cuestion de compatibilidad.

Caracteristicas principales:
- La memoria está restringida al espacio direccionado por las 20 lineas de menor peso del bus de direcciones 8086, que alcanza un rando de máximo 1MB.

- Hay zonas que son reservadas por el HW, obligatoriamente.

- La zona de memoria física comprendida entre la direccion 0 y 1024, estan reservadas para contener los 256 vectores de interrupcion, que referencian las rutinas con las que atienden las interrupciones y excepciones.

Los micros tenian un espacio de memoria mas reducido, como de 16-bits (En vez de 32/64). Con 16-bits, logro direccionar 65536 posiciones.
Si tengo un micro que se construye con un valor de registro de 16-bits, pero con un bus de datos de 20 lineas. $2^{20}$ me permite direccionar a 1MB.
Entonces, se tiene un micro que puede direccionar 1MB espacios de memoria, con registros de 16-bits

Un registro se lo considera como segmento
Se lo desplaza 4 bits a la izquierda
Y se le suma otro registro a los 16 menos significativos.
De esta manera se contruye la posibilidad de manejar un mega con un registro de 16-bits pero un bus de 20-bits.


Con la memoria en Modo Real me encuentro con

- 8 registro de proposito generales (AX, BX, CX, DX, SP, BP, SI y DI)
- 8 registros extendidos de 32 bits (EAX, EBX, ECX, EDX, ESP, EBP, ESI y EDI)
- Los registros de segmentos de memoria (CS, DS, SS, ES, FS y GS)

En este modo se contempla:
- Un espacio de direcciones directamtene accesibles por la CPU de 1MB. No hay concepto de virtualidad.
- Solo es posible aplicar la tecnica de segmentación.
- El tamaño máximo del segmento es de 64 KB.
