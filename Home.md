Welcome to the Proyecto-Final-Administracion-De-Redes wiki!

### By Juan Esteban Villalobos, Juan Sebastián Viracachá

## ARCHIVO 

[SOLUCIÓN PACKET TRACER](https://unisabanaedu-my.sharepoint.com/:u:/g/personal/juanvirsu_unisabana_edu_co/EWwEm8Clft9Oj9wEPvKyS8QB28sPAQEJqDlMTaSE9v-FIw?e=NBO4WB)

## VIDEO 
[VIDEO SOLUCIÓN](https://youtu.be/yx4aH-78In4)

# Parte 1 Elaboracion Escrito


# Parte 2 Emulacion Red Empresarial En Mininet

## Primera Parte Proyecto 1

En primera intancia previo a realizar cualquier accion para comenzar con toplogias de red comandos y demas cosas relacionadas con la emulacion era necesario el poder inicializar nuestra maquina virtual de Mininet, por lo tanto tuvimos para poder hacer esto que usar el comando "vagrant up" el cual sirve para inicializar la maquina virtual (VM), esto lo podemos ver evidenciado en la imagen 1.

![Inicializador VM Proyecto Redes](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/93295902/49c525af-f1b2-45ca-9f58-e4e9fd286421)

Imagen 1: Uso de comando "vagrant up" para inicializar la VM 

Ademas de lo anterior fue necesario el utilizar el comando "vagrant ssh" para poder conectarnos y administrar la maquina virtual a tra vez de una conexion SSH (este permite acceder a otro ordenador a través de la red, ejecutar comandos en la máquina remota y mover ficheros entre dos máquinas) ya que nos permite acceder al shell de la máquina virtual y ejecutar comandos en ella como si estuvieras trabajando directamente en ella. El uso de este comando lo podemos apreciar en la Imagen 2.

![Conexion SSH Proyecto Redes](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/93295902/5046c3a3-59ca-42d7-b47c-f53ab716f545)

Imagen 2: Uso de comando "vagrant ssh" para establecer la conexion por medio de SSH 

![Topologia De Red Proyecto Final](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/93295902/2d1997b6-7f6a-4be1-af6d-a4fed7075a3e) 

Imagen 3: Topologia de red primera parte del proyecto.

Se generó la topología de red de la imagen 3 la cual se basaba en una red en la que se conectan 4 hosts a un switch, para poder implementar esta topología en Mininet tuvimos que hacer uso de diversos comandos como lo son:

- Mininet: Esta es la clase principal para crear y administrar una red.

- Topo: Esta es una clase base para topologías Mininet.

- dumpNodeConnections: Este vuelca las conexiones hacia/desde un conjunto de nodos.

- def build(self, n=4): Este es un método crea una plantilla que luego Mininet usa para crear la topología real.

- def test():

- self.addHost:Este sirve para agregar un Host incluyendo su nombre en Topo e igualmente se le puede agregar una IP. 

- self.addSwitch: Este sirve para agregar un Switch incluyendo su nombre en Topo 

- self.addLink: Este agrega un enlace bidireccional en Topo entre los hosts y el siwtch esto a partir de nuestra topologia planteada.

- net.pingAll: Este sirve para probar la conectividad al intentar que todos los nodos se hagan ping entre sí.

- net.stop: Detiene la topología de red

- setLogLevel( 'info' | 'debug' | 'output' ): Este establece el nivel de salida predeterminado de Mininet, el más recomendado es 'info', ya que proporciona información útil.

- nano python3 project-1/topos/part1_2.py: Este comando sirve para poder acceder al controler y editar los archivos.

En la siguiente miagen podemos ver como los usamos para poder crear la topologia de red de la primera parte:

![Configuracion Topologia De Red Proyecto Final](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/93295902/dccfa836-1cd0-48f7-830c-b3cc4b4f9396)

Imagen 4: Configuracion topologia de red primera parte del proyecto.

En la Imagen 4 se ve como iniciamos importando las clases que requeríamos como: Topo, Mininet, dumpNodeConncetions, entre otras, después de esto comenzamos utilizando la clase Topo para poder crear la plantilla de la topología de red y definimos dentro de esta clase el build donde comenzamos a armar la topología por lo que utilizamos el self.addHost para crear los cuatro hosts de nuestra red agregándole el nombre y la Ip que escogimos, también con el self.addSwitch agregamos el único switch de nuestra topología con su respectivo nombre y además para completar la estructura generamos las conexiones entre los Hosts y el Switch según la topología definida. Además de esto definimos un método test para escribir automáticamente todos los códigos en Mininet para hacer la validación de que todo esté funcionando de manera correcta y a partir del setLogLevel('info') para proporcionar la información más útil del test.

## Segunda Parte Proyecto 1



# Configuraciones

# Resultados Configuraciones & Verficacion Funcionamineto De La Red

# Conclusiones



# Acta de Reunión

‌5 de mayo 2023: Se reunieron Juan Esteban Y Juan Sebastián para revisar el trabajo y plantear el trabajo, donde decidimos trabajar de manera independiente para poder encontrar las fallas y faltas en las configuraciones del laboratorio anterior.

7 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para avisar y poder comenzar a dar solución a las diferentes configuraciones en las que teníamos las respectivas fallas o problemas.

8 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para dar inicio a lo pedido con respecto al laboratorio 3 ya teniendo solucionado los problemas de configuración de laboratorio pasado.

12 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para tratar de solucionar un problema que se nos generó al tratar de configurar el protocolo de red IPSec.

13 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para realizar el video y su respectiva wiki e igualmente dar solución al problema con IPSec.


## Roles ##

### **Juan Esteban Villalobos Clavijo:** Elaboracion Escrito-Wiki
### **Juan Sebastian Viracacha Suarez:** Topologia Mininet-Wiki

# Referencias

[1] 

[2] 

[3] 