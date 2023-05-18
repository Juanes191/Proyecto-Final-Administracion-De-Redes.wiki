Welcome to the Proyecto-Final-Administracion-De-Redes wiki!

### By Juan Esteban Villalobos, Juan Sebastián Viracachá

## VIDEO
[VIDEO SOLUCIÓN](https://youtu.be/07O5Pay7uro)

# Parte 1 Elaboracion Escrito

**PARADIGMAS DE REDES DEFINIDOS POR SOFTWARE “SDN”**

Juan S. Viracacha – Juan E. Villalobos 

**1. ¿Qué es SDN?**

SDN (Software-Defined Networking) o Redes Definidas por Software se trata acerca de u paradigma de diseño y también de gestión de redes de computadoras que separa el plano de control del plano de datos, este nos propone el centralizar el control de la red en u controlador el cual estaría encargado de tomar las decisiones respecto a temas como el enrutamiento y políticas de tráfico de red, todo esto en vez de usar o tener dispositivos de red con funcionalidad integrada. A partir del uso de este paradigma la infraestructura (Ti) de red se vuelve más programable y sumándole un plus se le pueden implementar políticas y configuraciones de forma más flexible y escalable lo cual nos brinda adaptabilidad, eficiencia, personalización, escalabilidad y oportunidades de experimentación y desarrollo, lo que resulta en una gestión más ágil y optimizada de la red.

Igualmente, SDN se basa en la separación del plano de control y el plano de datos de una red. El plano de control se refiere a la lógica y las decisiones que determinan cómo se enruta y gestiona el tráfico en la red, mientras que el plano de datos se encarga del envío de los paquetes de datos en la red. En SDN, los controladores de software actúan como el cerebro de la red, y se comunican con los dispositivos de red a través de API (interfaces de programación de aplicaciones), estas API permiten que los controladores establezcan y gestionen políticas y reglas de enrutamiento en los dispositivos de red, dirigiendo así el tráfico según los requisitos y objetivos establecidos. 

**2. ¿Por qué  es importante SDN?**

SDN es de suma importancia debido a que nos ofrece varias ventajas en términos de flexibilidad, eficiencia y administración de redes. Al generar esta centralización de la que hable anteriormente, se simplifica la administración y se permite una configuración aún más rápida y dinámica de la red, en adición facilita la implementación de las políticas de seguridad y calidad de servicios y da paso a que exista una mayor adaptabilidad a las necesidades cambiantes de las aplicaciones y usuarios.

En el contexto de hoy en día las empresas buscan SDN para llevar los beneficios que este trae de la nube a la implementación y administración de redes, con la virtualización de redes, lar organizaciones dan paso a abrir la puerta a una mayor eficiencia a través de nuevas e innovadoras herramientas y tecnología, como lo es software del estilo de servicio (SaaS), infraestructura como servicio (IaaS) entre otros servicios de computación en la nube, así mismo como integrar por medio de una API con su red definida por software.

**3. ¿Cómo funciona SDN?**

En una arquitectura de red SDN típica, existe un controlador central que gestiona múltiples dispositivos de red, tales como switches y routers, los cuales se comunican con el controlador por medio de un protocolo como OpenFlow. El controlador toma todo tipo de decisiones con respecto al enrutamiento del tráfico, que políticas de seguridad aplicar además e incluyendo como configurar los dispositivos de red, ya en el caso de plano de datos, donde se da el tema de envió de paquetes se sigue las instrucciones del controlador.

Es de gran ayuda tener claridad con respecto a los componentes que se utilizan para armar una red definida por software (SDN):

* Tecnologías de código abierto: Protocolos de red programables (OpenFlow), dirigen el tráfico entre dispositivos de una red SDN.

* Dispositivos de red: Recibe instrucciones de los “Controladores” sobre como enrutar paquetes.

* Controladores SDN: Gestionan la comunicación con las “Aplicaciones” para determinar el destino de los paquetes de datos.

* Aplicaciones: Trasmiten información sobre la red o solicitudes de disponibilidad y/o asignación de recursos específicos.

**4. ¿Qué tipos de SDN existen?**

De SDN existen varias tecnologías y enfoques, por lo que mencionaré algunos de los más conocidos o populares:

* SDN basado en controlador centralizado: En este tipo, hay un controlador central el cual tiene la autoridad para tomar decisiones de control para toda la red.

* SDN basado en controlador distribuido: En este enfoque, se hace uso de diferentes controladores los cuales están distribuidos en diferentes ubicaciones para administrar partes de la red.

* SDN basado en routers virtuales: Este SDN utiliza routers virtuales así mismo como máquinas virtuales para poder proporcionar una infraestructura de red flexible y escalable.

* SDN basado en hipervisores: En este tipo de SDN se integra tecnologías de virtualización y hace uso de hipervisores para gestionar la conectividad de red en entornos de centros de datos virtualizados.

**5. ¿Cuáles son las ventajas & limitaciones de SDN?**

La arquitectura SDN tiene muchas ventajas, en gran parte debido a la centralización del control y la gestión de la red, como las siguientes:

* Facilidad control de red: La separación de las funciones de reenvío de paquetes del plano de datos permite una programación directa y un control de red más simple

* Agilidad & Flexibilidad: Como SDN permite el equilibrio de carga dinámico lo que reduce la latencia y aumenta la eficiencia de la red y debido a la capa de control basada en software, existe más flexibilidad para controlar la red.

* Control sobre la seguridad: SDN permite establecer políticas desde una ubicación central para determinar el control de acceso y las medidas de seguridad en toda la red.

* Modernización telecomunicaciones: SDN al combinarse con máquinas virtuales de redes ayuda a los proveedores posteriormente a mejorar u escalabilidad y proporcionar la demanda de ancho de banda a los clientes.

Igualmente, SDN tiene algunas limitaciones como lo son:

* Rendimiento & latencia: utilizar un controlador centralizado para tomar decisiones en toda la red, puede introducirse un retardo adicional por la comunicación entre controlador y dispositivos de red.

* Seguridad: Usa un controlador centralizado en la arquitectura de red puede crear nuevos puntos de ataque y aumentar la superficie de exposición.

* Dependencia controladora: Si el controlador falla o se congestiona, toda la red puede verse afectada. Esto crea un único punto de fallo y una dependencia crítica en el controlador.

**6. Referencias**

[1] L. Zhou, M. Dong, "Software-Defined Networking (SDN) and Network Function Virtualization (NFV) for Future Internet: A Review," Journal of Network and Computer Applications, vol. 86, pp. 14-28, March 2017.

[2] R. Raghavendra et al., "Software-Defined Networking: State-of-the-Art and Research Challenges," IEEE Communications Magazine, vol. 56, no. 12, pp. 198-204, December 2018.

[3] G. Hu et al., "Software-Defined Networking (SDN) and Network Function Virtualization (NFV) for 5G Cellular Systems: An Overview, Qualitative Analysis, and Quantitative Assessment," IEEE Access, vol. 6, pp. 37847-37865, July 2018.

[4] T. Nadeem, M. F. Zhani, R. Boutaba, "Software-Defined Networking: A Survey," IEEE Communications Surveys & Tutorials, vol. 17, no. 1, pp. 27-51, 2015.

[5] X. Jin et al., "Software-Defined Networking (SDN): A Survey," Journal of Network and Computer Applications, vol. 60, pp. 262-277, September 2015.

# Parte 2 Emulacion Red Empresarial En Mininet

## Primera Parte Proyecto 1

En primera instancia del proyecto teníamos que poder hacer uso de Mininet por lo que para esto tuvimos que seguir una sucesión de pasos que nos permitieron finalmente hacer uso de esta herramienta:

* Primero debíamos hacer la instalación de Vagrant y a su vez si no la teníamos ya instalada debíamos instalar una VirtualBox como el proveedor de nuestra máquina virtual.

* Segundo teníamos que descargar Vagrant debíamos iniciar Vagrant lo cual configuraría nuestra máquina virtual en algunos minutos.

* Tercero era necesario el ejecutar Vagrant SSH en el directorio para poder establecer la conexión SSH con nuestra máquina virtual.

* Cuarto validábamos que se hubiera instalado correctamente Mininet esto ejecutando "sudo mn --test pingall" dentro de la máquina virtual.

Para poder inicializar nuestra máquina virtual de Mininet, tuvimos que usar el comando "vagrant up" el cual sirve para inicializar la máquina virtual (VM), esto lo podemos ver evidenciado en la imagen 1.

![Inicializador VM Proyecto Redes](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/93295902/49c525af-f1b2-45ca-9f58-e4e9fd286421)

Imagen 1: Uso de comando "vagrant up" para inicializar la VM 

Además de lo anterior fue necesario el utilizar el comando "vagrant ssh" para poder conectarnos y administrar la máquina virtual a través de una conexión SSH (este permite acceder a otro ordenador a través de la red, ejecutar comandos en la máquina remota y mover ficheros entre dos máquinas), ya que nos permite acceder al shell de la máquina virtual y ejecutar comandos en ella como si estuvieras trabajando directamente en ella. El uso de este comando lo podemos apreciar en la Imagen 2.

![Conexion SSH Proyecto Redes](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/93295902/5046c3a3-59ca-42d7-b47c-f53ab716f545)

Imagen 2: Uso de comando "vagrant ssh" para establecer la conexion por medio de SSH 

![Topologia De Red Proyecto Final](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/93295902/2d1997b6-7f6a-4be1-af6d-a4fed7075a3e) 

Imagen 3: Topologia de red primera parte del proyecto.

Se generó la topología de red de la imagen 3 la cual se basaba en una red en la que se conectan 4 hosts a un switch, para poder implementar esta topología en Mininet tuvimos que hacer uso de diversos comandos como lo son:

- Mininet: Esta es la clase principal para crear y administrar una red.

- Topo: Esta es una clase base para topologías Mininet.

- dumpNodeConnections: Este vuelca las conexiones hacia/desde un conjunto de nodos.

- def build(self, n=4): Este es un método crea una plantilla que luego Mininet usa para crear la topología real.

- def test(): Este es un metodo que nos permite realizar pruebas para validar conexiones y comunicacion dentro de la red

- self.addHost:Este sirve para agregar un Host incluyendo su nombre en Topo e igualmente se le puede agregar una IP. 

- self.addSwitch: Este sirve para agregar un Switch incluyendo su nombre en Topo 

- self.addLink: Este agrega un enlace bidireccional en Topo entre los hosts y el siwtch esto a partir de nuestra topologia planteada.

- net.pingAll: Este sirve para probar la conectividad al intentar que todos los nodos se hagan ping entre sí.

- net.stop: Detiene la topología de red

- setLogLevel( 'info' | 'debug' | 'output' ): Este establece el nivel de salida predeterminado de Mininet, el más recomendado es 'info', ya que proporciona información útil.

- nano python3 project-1/topos/part1_2.py: Este comando sirve para poder acceder al controller y editar los archivos.

En la siguiente imagen podemos ver como los usamos para poder crear la topología de red de la primera parte:

![image](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/94433515/fd62cce7-f1e7-4d4f-9674-ecbcbb59e9fc)

Imagen 4: Configuracion topologia de red primera parte del proyecto.

En la Imagen 4 se ve como iniciamos importando las clases que requeríamos como: Topo, Mininet, dumpNodeConncetions, entre otras, después de esto comenzamos utilizando la clase Topo para poder crear la plantilla de la topología de red y definimos dentro de esta clase el build donde comenzamos a armar la topología por lo que utilizamos el self.addHost para crear los cuatro hosts de nuestra red agregándole el nombre y la Ip que escogimos, también con el self.addSwitch agregamos el único switch de nuestra topología con su respectivo nombre y además para completar la estructura generamos las conexiones entre los Hosts y el Switch según la topología definida. Además de esto definimos un método test para escribir automáticamente todos los códigos en Mininet para hacer la validación de que todo esté funcionando de manera correcta y a partir del setLogLevel('info') para proporcionar la información más útil del test.

Para poder ejecutar un archivo en Mininet es necesario utilizar el siguiente comando "sudo python3 project-1/topos/part1_2.py" este en nuetsro caso pero el nombre del proyecto y el .py cambia dependiendo del que se este usando, a contunuacion en la Imagen 5 podemos apreciar el uso de este comando.

![image](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/94433515/bea9c5eb-44ee-4deb-8be9-2507c0d0264e)

Imagen 5: Uso comando sudo para ver funcionamiento de la topologia.


## Segunda Parte Proyecto 1

![image](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/94433515/3ca870d1-3814-4532-ba22-c8111aad04e9)

Imagen 6: Topologia de red segunda parte del Proyecto 1. 

En esta segunda parte del Proyecto 1 lo que hicimos fue utilizar la topologia de la parte 1 del proyecto 1 pero incluyendo dentro de la topologia un controlador dentro del cual debiamos configurar un Firewall que mas adelante entramos en detalle, esto para poder admistrar el flujo de paquetes dentro de la topologia de red.
El repositorio proporcionaba la topología de Mininet, part2.py, para configurar su red que asume un controlador remoto que escucha en la dirección IP predeterminada y el número de puerto 127.0.0.1:6633. No necesita (y no debe) modificar este archivo. La topología que configurará este script es la siguiente. Tenga en cuenta que h1 y h4 están en la misma subred y en una diferente de h2 y h3.

![image](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/94433515/72d94248-d68f-498e-bc74-565a3f0faf18)

Imagen 7:Tabla explicacion funcioanmiento Firewall. 

![image](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/94433515/d87c4015-fb7a-4e2f-b74e-c1e5e8f85c52)

Imagen 8: Configuraciones implemnetadas en el Firewall. 

En al Imagen 8 podemos ver la configuracion que se realizo sobre el Firewall que debiamos establecer, donde el Firewall solo permitia el acceso dependiendo de los protocolos que tuvieran las IPs (esto se aprecia en la Imagen 7), fueron las siguientes:

- La primera que se ve es la configuracion del protocolo ICMP el cual tiene el tipo = 0x0800 y tiene una prioridad de 10 dentro del firewall, a aprtir de esto solamnete deja las Ips que tienen este protocolo que se distribuya en los puertos de la red.

- La segunda que se ve es la configuracion del protocolo ARP el cual tiene el tipo = 0x0806 y tiene una prioridad de 9 dentro del firewall, a aprtir de esto solamnete deja las Ips que tienen este protocolo que se distribuya en los puertos de la red.

- La tercera fue un añadido el cual no permite que una Ip de tipo Ipv6 no pueda entrar en la topologia de red y se pueda distribuir en los puertos por lo que termina devolviendo la Ip.

- La cuarta sirve para no permitir que una Ip de tipo Ipv4 no pueda entrar en la topologia de red y se pueda distribuir en los puertos por lo que termina devolviendo la Ip.

# Resultados Configuraciones & Verficacion Funcionamineto De La Red

![image](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/94433515/84598646-2c7a-452e-aa2b-f730304cd79e)

Imagen 9: Se muestra como se inicializa el controlador con el comando " sudo python3 ~/pox/pox.py misc.a1part2controller". 

![image](https://github.com/Juanes191/Proyecto-Final-Administracion-De-Redes/assets/94433515/3600b492-b7f9-4162-bbf8-1b9af477ed1c)

Imagen 10: Imagen validacion el flujo de red en la toplogia.

En la Imagen 10 se puede apreciar el flujo de red dentro del Switch teniendo presente las configuraciones que realizamos sobre el firewall solo permitiendo a las Ips que tuvieran el protocolo ARP o ICMP a la topología, por lo que como se aprecia en la imagen al hacer uso del comando "sudo python3 ~/topos/part2.py" vemos él fuljo que hubo en la red viendo cuantos paquetes lograron pasar y por cuál de los dos filtros si el de ICMP o ARP al igual que cuantos no accedieron y fueron devueltos.

# Conclusión


Gracias a este proyecto, se afianzaron conceptos clave relacionados con las redes definidas por software (SDN). Se logró comprender en profundidad la arquitectura y los principios fundamentales de SDN, así como también se adquirió experiencia práctica en su configuración e implementación.

Durante el desarrollo del proyecto, se exploraron y se trabajó con diversas herramientas y tecnologías. En particular, se destacan la utilización de Vagrant para crear y gestionar entornos de desarrollo virtualizados, la configuración de máquinas virtuales para simular redes complejas y la implementación de Mininet para emular topologías de red y realizar pruebas.

La instalación y configuración de estas herramientas representaron un desafío en sí mismo, ya que implicaron la comprensión de sus componentes, la resolución de posibles conflictos y la garantía de su correcto funcionamiento. Sin embargo, gracias a un enfoque metódico y a la dedicación del equipo, se logró superar con éxito estos obstáculos.

La culminación exitosa del proyecto no solo se limitó a la configuración y puesta en marcha de la infraestructura SDN, sino que también se logró desarrollar una solución efectiva y funcional. Se implementaron algoritmos de enrutamiento y se realizaron pruebas exhaustivas para verificar su desempeño y robustez en diferentes escenarios.

Además del logro técnico, este proyecto también permitió el fortalecimiento de habilidades de trabajo en equipo, colaboración y resolución de problemas. A través de la interacción y la comunicación constante entre los miembros del equipo, se pudo compartir conocimientos, superar desafíos y alcanzar los objetivos establecidos.

En resumen, este proyecto representó una oportunidad valiosa para adquirir conocimientos avanzados en redes SDN, explorar nuevas herramientas y tecnologías, así como también para demostrar la capacidad de implementar una solución eficiente y funcional. El trabajo en equipo y la dedicación demostrados durante el desarrollo del proyecto contribuyeron al logro exitoso de los objetivos propuestos.

# Acta de Reunión

‌29 de abril 2023: Se reunieron Juan Esteban Y Juan Sebastián para revisar el archivo donde se encontraba todo lo que sé pedía respecto al proyecto para definir los roles a lo largo del proyecto teniendo presente que iba a hacer cada uno.

6 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para comentar como estaban los avances de las tareas establecidas la reunión anterior y generamos un docs donde guardamos la información que íbamos recopilando para la Wiki.

13 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para mostrar los últimos avances generados en la semana.

17 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para crear la Wiki y adjuntar la información y avances que llevábamos del proyecto de la emulación además del escrito.

18 de mayo de 2023: Se reunieron Juan Esteban Y Juan Sebastián para terminar la Wiki.

## Roles ##

### **Juan Esteban Villalobos Clavijo:** Elaboracion Escrito-Wiki
### **Juan Sebastian Viracacha Suarez:** Topologia Mininet-Wiki

# Referencias

[1] Courses.cs.washington.edu, "CSEP 561: Advanced Operating Systems - Project 1," 2022. [Online]. Available: https://courses.cs.washington.edu/courses/csep561/22sp/projects/project1/. [Accessed: May 15, 2023]. 

[2] Gitlab.cs.washington.edu, "Mininet Environment - CSEP 561," [Online]. Available: https://gitlab.cs.washington.edu/561p-course-staff/mininet-environment. [Accessed: May 14, 2023].

[3] Noxrepo.github.io, "POX Documentation," [Online]. Available: https://noxrepo.github.io/pox-doc/html/. [Accessed: May 15, 2023]

[4] Mininet.org, "Mininet Walkthrough - Interact with Hosts and Switches," [Online]. Disponible: http://mininet.org/walkthrough/#interact-with-hosts-and-switches. [Accedido: 16 de mayo de 2023].

[5]Mininet GitHub, "Introduction to Mininet - Naming," [Online]. Disponible: https://github.com/mininet/mininet/wiki/Introduction-to-Mininet#naming. [Accedido: 15 de mayo de 2023].
