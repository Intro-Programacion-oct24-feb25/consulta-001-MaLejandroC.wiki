## Entornos de virtualización para pruebas y desarrollo Docker.
Primero que nada, necesitamos reconocer algunos términos:
La virtualización es la tecnología que permite crear y ejecutar múltiples máquinas virtuales (Vms) en una sola máquina física, estas maquinas virtuales son son flexibles, escalables y rentables, en el desarrollo de software estos entornos son necesarios para así verificar que el código se ejecute de la mejor manera y principalmente para conocer bien esto se realizan pruebas y así simular comportamientos.  

Ahora bien, una vez conocida esa información, vamos con el Docker:  

**Docker** se basa en la producción de contenedores. Se trata de unidades ejecutables que funcionan como entornos virtuales, empaquetando el código de la aplicación que se crea en conjunto con sus dependencias y bibliotecas. De esta manera, la ejecución del código puede llevarse a cabo en un escritorio, en la nube o en otros lados.
De acuerdo con los expertos, los contenedores brindan la funcionalidad de las máquinas virtuales (disponibilidad, escalabilidad, aislamiento de aplicaciones) pero con beneficios como más eficiencia, mejor productividad y un peso más liviano.
**Docker** es una plataforma de virtualización a nivel de sistema operativo, el término virtualización ya nos está dando una pista de cómo funciona este sistema. En realidad, estamos hablando de una evolución del concepto de virtualización con importantes diferencias que inclinan la balanza del lado de los contenedores. 

Docker en el entorno de pruebas es una plataforma que utiliza la tecnología de **contenedorización** para crear y ejecutar aplicaciones ligeras y portátiles.
### La contenedorización es un tipo de virtualización en el que todos los componentes de una aplicación se agrupan en una única imagen de contenedor y se pueden ejecutar en un espacio de usuario aislado en el mismo sistema operativo compartido.

La tecnología cliente-servidor que se usa para la construcción y la contenerización de las aplicaciones se conoce como Docker Engine. Lo que hace es posibilitar el desarrollo de todas las acciones que están vinculadas con la ejecución de la aplicación que se basa en el contenedor. 

* Una ventaja de utilizar Docker es la rápida implementación, las opciones de restauración con las capas de las imágenes Docker, la modularidad posibilitada por los microservicios y la portabilidad simplificada también están entre los beneficios de Docker.

* Entre las desventajas, en tanto, se mencionan la necesidad de aprender la línea de comandos ya que no ejecuta aplicaciones con GUI (interfaz gráfica de usuario); la menor velocidad en comparación a un servidor físico; y el hecho de que la ejecución de los contenedores se produce en el sistema operativo de un anfitrión (lo cual acarrea ciertos riesgos de seguridad).

## BIBLIOGRAFIA
Check Point. (n.d.). ¿Qué es la Contenedorización?. Check Point Software Technologies. De https://www.checkpoint.com

LinkedIn. (n.d.). ¿Cómo puede mejorar la virtualización la seguridad y privacidad?. LinkedIn. De https://es.linkedin.com

Definicion.de. (n.d.). Definición de Docker. De https://definicion.de/docker/.