
![Iteración 1](https://github.com/RedBed24/ISO2-2023-B05/assets/114737553/7e69afb0-9e9f-4fb6-8e39-aab6a62d8569)

**Anotación**: En análisis si algún diagrama sale como fecha de última modificación el 28 de noviembre, es debido a que hicimos una reorganización de ramas en Visual Paradigm.

# Requisitos
Realizado por Antonio y Noelia (27/11/2023).

Se han capturado los requisitos para la iteración y se han añadido como el flujo de eventos del caso de uso.
## Organizador Docente - Apertura de eventos
![Flujo principal OD](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/1ab00c43-ee05-4671-af5a-9342b7990754)

![Flujo alternativo OD](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/8e0b5b1e-0e66-4fa2-b276-7287ffd28f91)
## Servidor - Gestión de eventos OD
![Flujo principal servidor](https://github.com/RedBed24/ISO2-2023-B05/assets/114737553/ad6251c9-cd48-42b2-bf6c-b86e09d9a2fb)


# Análisis
Realizado por Antonio y Noelia (27/11/2023).

Se han creado los siguientes Diagramas de Clases de Análisis con las siguientes clases:
## Organizador Docente - Apertura de Eventos
* **IOrganizadorDocente**: clase encargada de la creación de eventos.

* **Control Eventos**: clase de control para las diferentes tareas relacionadas los eventos.

* **Evento**: datos del evento presencial u online.

* **IServidor**: clase que comunica con el servidor.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737553/7a959e58-026c-472d-94a9-98c8b70e09e1)


## Servidor - Gestión de Eventos OD

* **ISistemaOD**: clase que funciona como comunicación entre el sistema del organizador docente y el servidor

* **Control Eventos**: clase de control para las diferentes tareas relacionadas los eventos.

* **Evento**: datos del evento presencial u online.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/e03722b0-dc2f-4e6c-8e9e-cc2024e080fd)


# Diseño
Realizado por Marcelo y Samuel (30/11/2023).  
*Un día más tarde de lo que debería debido al retraso con la creación de ramas en Visual Paradigm que provocó inevitablemente que nos restrasáramos nosotros también*

Se han creado los siguientes Diagramas de Clases de Dominio con las siguientes clases:
## Organizador Docente - Apertura de Eventos

* **InterfazEventoUsuario**: clase de la capa de presentación encargada de recoger los datos necesarios para crear un objeto Evento y hacerlo.

* **InterfazEventoServidor**: clase de la capa de presentación encargada de recoger el objeto Evento creado anteriormente y subirlo al Servidor.

* **Evento**: clase de la capa de dominio con los datos, constructor y métodos getter y setter de un Evento.

* **Presencialidad**: clase de la capa de dominio de tipo enum encargada de distinguir los tipos de presencialidad de un Evento.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114397907/0899fd08-7f29-4678-94b3-6bcaa464b65c)

## Servidor - Gestión de Eventos OD

- **ISistemaOD**: Clase que se encarga de recibir y analizar los paquetes recibidos y pide operaciones a ControlEventosDocentes.

- **ControlEventosDocentes**: Clase de dominio encargada de realizar la operación recibida de un cliente Docente.

- **EventoDocente**: Clase de dominio con los datos, constructor y métodos getter y setter de un Evento Docente.

- **Presencialidad**: Enum de dominio para de distinguir los tipos de presencialidad de un Evento.

![DC - Gestion Eventos Docentes de Server](https://github.com/RedBed24/ISO2-2023-B05/assets/69651116/be7604fb-ca43-4e4b-aa30-65dd28453547)

# Implementación

Realizado por Marcelo y Samuel (30/11/2023).

Se ha generado una estructura de código automáticamente con los diagramas antes mostrados.
En esta, se ha añadido un código simple para que se puedan hacer pruebas, se pueden buscar las etiquetas `TODO:` en los comentarios.

- [Rama de trabajo para el Organizador Docente](https://github.com/RedBed24/ISO2-2023-B05/tree/od_asistencia/feature/gestion_encuestas_docentes)
- [Rama de trabajo para el Servidor](https://github.com/RedBed24/ISO2-2023-B05/tree/server/feature/gestion_encuestas_docentes)

Se ha creado código redundante:

1. La clase Evento
2. El enum con el tipo de presencialidad

Se deja para discusión en la siguiente reunión.
También se considerará el crear excepciones para la creación de un Evento ya que actualmente se usa `RuntimeException` con mensajes.

# Pruebas

Realizado por Dani y Fran (01/12/2023).

Nos hemos retrasado en la realización de las pruebas correspondientes a la iteración 1 debido a distintos problemas generados por Maven y JUnit. Se han solventado los problemas después de 2 reuniones con los distintos integrantes del equipo de desarrollo.   

- Problemas enfrentados:  
    - Librerías JUnit.
    - Instalación y puesta en marcha de Maven. 

Hemos completado con éxito la fase de pruebas de la it1. Durante este proceso, hemos llevado a cabo pruebas para garantizar la integridad y funcionalidad del sistema recién implementado.  

Las pruebas realizadas abarcaron diversos escenarios y casos de uso, abordando tanto aspectos funcionales como no funcionales. Nos complace confirmar que todas las pruebas planificadas han sido superadas con éxito, validando así la robustez y estabilidad de la implementación realizada en esta primera iteración.

Tras descubrir los fallos respecto a Maven, se decidió realizar los cambios en todas las ramas de cada sistema. Luego se consideró que sería mejor que no aparecieran commits en esas ramas en ese momento ya que podría hacer pensar que se trabajó en estas durante la it0.
Por eso mismo, se restauraron, aún así, se pueden revisar los cambios en actividades, se usó `git push --force` por lo que se pueden encontrar con esta etiqueta.