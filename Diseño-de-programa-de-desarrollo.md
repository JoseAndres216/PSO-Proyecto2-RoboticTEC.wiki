El proyecto fue desarrollado con un enfoque modular, en el cual cada componente del sistema cumple un rol específico y se comunica de forma controlada con las demás capas.

### Diseño del Hardware
El prototipo físico consiste en una estructura que se mueve en un espacio determinado, simulando ser el espacio del teclado. Se utilizaron servomotores controlados mediante Arduino, con la comunicación dada por los pines del mismo. Cada vez que se obtiene la palabra a escribir, el sistema mueve un lapicero en un espacio que simula un teclado.

### Driver
Se desarrolló un módulo del kernel en C que gestiona la comunicación entre el sistema operativo y el dispositivo físico. Este driver implementa funciones como la conexión entre el Arduino y el programa, escritura de comandos de movimiento y cierre del canal de comunicación. Se validó su funcionamiento mediante herramientas como dmesg y lsmod.

### Biblioteca
Se creó una biblioteca en C que encapsula las llamadas al driver, ofreciendo funciones necesarias para controlar el hardware y que este realice todos los movimientos necesarios. Se generó un archivo .a con las funciones y encabezados documentados.

### Clúster de procesamiento
Los nodos del clúster fueron coordinados por un computador servidor, seguido de 3 computadores nodos. En cada nodo se puede realizar la conexión con el servidor, para dar la palabra codificada importante. Se verificó el paralelismo mediante pruebas controladas con archivos de diferentes tamaños.

### Cliente-Servidor
El cliente cifra un archivo de texto carácter por carácter y lo envía al servidor. El servidor divide el archivo en partes y las distribuye a nodos del clúster utilizando OpenMPI. Cada nodo descifra su parte y realiza un conteo de palabras. Finalmente, se identifica la palabra más repetida y se envía como comando al hardware para ser escrita.

### Diagrama UML
![Diagrama en blanco - Página 1](https://github.com/user-attachments/assets/3fc67bc0-340b-42e1-9c7d-9300d0cec263)

### Diagrama de Flujo
![Diagrama en blanco - Página 1 (1)](https://github.com/user-attachments/assets/cd987c51-d2d0-4c1e-8b4a-d0cacdbcbe0b)
