
![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/ff444d99-70d7-4bd0-a98d-5ef09ac1be2d)

# Requisitos
Realizado por Antonio y Noelia (11/12/2023).

Se han capturado los requisitos para la iteración y se han añadido como el flujo de eventos del caso de uso.
## Organizador Docente - Gestión de Encuestas Docentes
![Flujo Principal](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/ae68a7a7-272d-455e-834b-88c288cb312c)


## Servidor - Gestión de encuestas OD
![Flujo Principal](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/a85f719b-4fef-41fe-981a-d03c25cacbf9)


# Análisis
Realizado por Antonio y Noelia (11/12/2023).

Se han creado los siguientes Diagramas de Clases de Análisis con las siguientes clases:
## Organizador Docente - Gestión de Encuestas Docentes
* **IOrganizadorDocente**: clase encargada de la creación y gestión de encuestas.

* **Control Encuestas**: clase de control para las diferentes tareas relacionadas con las encuestas.

* **Encuesta**: datos de las encuestas.

* **IServidor**: clase que comunica con el servidor.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737553/dec3ba5d-9702-4586-abe7-d485432d000f)


## Servidor - Gestión de encuestas OD

* **ISistemaOD**: clase que funciona como comunicación entre el sistema del organizador docente y el servidor.

* **Control Encuestas**: clase de control para las diferentes tareas relacionadas con las encuestas.

* **Encuesta**: datos de las encuestas.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737553/af6d0a11-f52f-48b6-a1bc-4e7b9f31aa31)


# Diseño

Realizado por Samuel y Marcelo (14/12/2023).

En al crear los diagramas, nos dimos cuenta de que en Análisis se había reusado las interfaces, tanto las gráficas como las de comunicación con el servidor.
No estamos seguros sobre si esto debería ser así ya que pensando en cómo podría ser gráficamente, lo lógico sería que existiera una pantalla para las encuentas y otra para los eventos.
Para la comunicación con el servidor se ha pensado algo muy parecido, ya que son comunicaciones de cosas diferentes, lo más probable es que esté en otra clase.
Por esto mismo, se ha decidido usar otras clases diferentes, en otros paquetes diferentes.
Esto se discutirá más a fondo en la reunión de la semana que viene.

## Organizador Docente - Gestión de Encuestas Docentes

- **IEncuestasOrganizadorDocente**: Clase de presentación que se encarga de comunicarse con el usuario y asegurar que los datos sean correctos en forma.
- **EncuestaDocente**: Clase de dominio que mantiene la información sobre las encuestas.
- **ControlEncuestaDocente**: Clase de dominio encargada de llevar a cabo las peticiones del usuario y pedir la comunicación con el servidor.

![DC - Gestión Encuentas Docentes](https://github.com/RedBed24/ISO2-2023-B05/assets/69651116/bde95a45-6008-4492-b812-d9f4d1aab196)


## Servidor - Gestión de encuestas OD

- **EncuestaDocente**: Clase de dominio que mantiene la información sobre las encuestas.
- **ControlEncuestaDocente**: Clase de dominio encargada de llevar a cabo las peticiones del usuario y controlar la comunicación con el cliente.

![DC - SRV - Gestion Encuestas Docentes](https://github.com/RedBed24/ISO2-2023-B05/assets/69651116/c6f665e1-d703-45a5-9dbf-16dbadf0f686)


# Implementación

Realizado por Samuel y Marcelo (14/12/2023).

- [Servidor](https://github.com/RedBed24/ISO2-2023-B05/tree/server/feature/gestion_encuestas_docentes)
- [Cliente Docente](https://github.com/RedBed24/ISO2-2023-B05/tree/od_asistencia/feature/gestion_encuestas_docentes)

Se ha visto cómo dividir proyectos en módulos.
Para ello, se ha planteado cambiar el servidor de packaging jar a pom y crear un módulo para los paquetes relativos a cada sistema, además de crear otro módulo para el main.
Es decir, los paquetes relativos a los docentes, irían en un módulo.
Se pondría una dependencia en el módulo del main respecto a los otros módulos.

# Pruebas
Realizado por Francisco Javier y Daniel (15/12/2023)  

Hemos completado con éxito la fase de testing de la iteración 3. Después de rigurosas pruebas y análisis exhaustivos, podemos confirmar que todas las funcionalidades han sido implementadas de manera correcta y eficiente.

Los resultados obtenidos durante el proceso de testing son altamente satisfactorios, demostrando la robustez y estabilidad del sistema. Se han abordado todas las incidencias identificadas durante las pruebas, y el producto final cumple con los requisitos especificados en el alcance del proyecto.
