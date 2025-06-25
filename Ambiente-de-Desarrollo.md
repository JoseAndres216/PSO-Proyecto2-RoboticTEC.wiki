Para la implementación del proyecto, se utilizó un conjunto de herramientas y tecnologías que permitieron el desarrollo modular de cada una de las capas que componen el sistema. A continuación se detallan los principales recursos utilizados:

Sistema operativo: Distribución Linux basada en Debian (Ubuntu 22.04), sin el uso de máquinas virtuales, cumpliendo con los requerimientos técnicos establecidos.

* **Lenguaje de programación:** C fue utilizado para la implementación del driver, biblioteca y módulos de procesamiento. También se utilizó Bash para automatización de pruebas y ejecución de scripts.

* **Entorno de desarrollo:** Visual Studio Code, con extensiones como C/C++, Remote - SSH y Makefile Tools para facilitar la escritura, navegación y compilación del código.

* **Compilador:** gcc para compilar los módulos en C, y make como herramienta de automatización de construcción.

* **Kernel headers de Linux:** necesarios para compilar correctamente el módulo del driver del dispositivo (módulo del kernel).

* **OpenMPI:** biblioteca para procesamiento distribuido en múltiples nodos, utilizada para dividir y paralelizar el descifrado del archivo de texto.

* **GitHub:** para el control de versiones y documentación externa a través de la wiki del repositorio.

* **Herramientas de monitoreo:** `htop` y `top` se emplearon para verificar el uso de CPU y memoria en cada uno de los nodos durante la ejecución del sistema.