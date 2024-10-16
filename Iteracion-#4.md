
![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/8a0ec103-07ee-41c3-a6f2-c3b0652e3f94)

# Requisitos
Realizado por Antonio y Noelia (18/12/2023).

Se han capturado los requisitos para la iteración y se han añadido como el flujo de eventos del caso de uso.
## Organizador Informativo - Gestión de Encuestas de Calidad
![Flujo Principal](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/120a550b-f413-4c15-b305-f51e528ae028)


## Servidor - Gestión de encuestas OI
![Flujo Principal](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/3902af4b-6d9a-4f1a-b015-26a22ee1c469)

# Análisis
Realizado por Antonio y Noelia (18/12/2023).

Se han creado los siguientes Diagramas de Clases de Análisis con las siguientes clases:
## Organizador Informativo - Gestión de Encuestas de Calidad
* **IOrganizadorInformativoEncuesta**: clase encargada de la creación y gestión de encuestas.

* **Control Encuestas**: clase de control para las diferentes tareas relacionadas con las encuestas.

* **Encuesta**: datos de las encuestas.

* **IServidorEncuesta**: clase que comunica con el servidor.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/877f4afa-585e-4518-a0c6-c6a6c257f81a)

## Servidor - Gestión de encuestas OI

* **ComSistemaOIEncuestas**: clase que funciona como comunicación entre el sistema del organizador docente y el servidor.

* **Control Encuestas**: clase de control para las diferentes tareas relacionadas con las encuestas.

* **Encuesta**: datos de las encuestas.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/7cdadf7b-5da7-4892-a102-e99167e15b58)

# Diseño

Realizado por Samuel y Marcelo (20/12/2023).

## Organizador Informativo - Gestión de Encuestas de Calidad

- **IOrganizadorInformativoEncuesta**: Clase de presentación encargada de validar los datos del usuario y pedir acciones al control.
- **Control Encuestas**: Clase de dominio que coordina las acciones del usuario y las comunicaciones con el servidor.
- **Encuesta**: Clase de dominio encargada de mantener la información sobre las encuestas.
- **IServidorEncuesta**: Clase de comunicación encargada de llevar a cabo las comunicaciones con el servidor.

![CD - OI - Gestión Encuestas Informativas](https://github.com/RedBed24/ISO2-2023-B05/assets/69651116/e3a44323-1a06-4814-8391-14860f8eaa35)

## Servidor - Gestión de encuestas OI

En este nos dimos cuenta que en iteraciones pasadas marcamos claramente que las clases de encuestas eran del docente, pero en el análisis de esta iteración se ha contemplado que son las mismas encuentas, por lo que se reusan las clases de control y de encuesta.
Esto nos ha llevado a tener que renombrar las clases de iterciones pasadas para porder usarlas.

- **ComSistemaOIEncuestas**: Clase de comunicación con el cliente informativo.
- **Control Encuestas**: Clase de domino reusada para llevar a cabo las operaciones pedidas a través de la comunicación.
- **Encuesta**: Clase de dominio reusada para mantener la informacións sobre las encuestas.

![DC - SRV - Gestión Encuestas Informativas](https://github.com/RedBed24/ISO2-2023-B05/assets/69651116/1689a14b-8c28-4d22-a15e-32f6b07109aa)

# Implementación

Realizado por Samuel y Marcelo (21/12/2023).

El problema antes mencionado en el [diseño del servidor](#servidor---gestic3b3n-de-encuestas-oi-2) implicaría crear un módulo nuevo de encuestas.
Y este módulo habría sido trabajado en 2 iteraciones, en la [3](Iteración-#3.md) <!-- El link no funciona porque Dani decidió usar # --> y esta, por lo que la versión de este sería la v.0.2.0.
*Como al final se determinó no dividir el servidor en módulos por tiempo, aunque se dijo cómo se haría, esta parte queda también especificada, pero no llevadada a cabo*.

- [Rama de trabajo para el organizador informativo](https://github.com/RedBed24/ISO2-2023-B05/tree/oi_asistencia/feature/gestion_encuestas_informativas)
- [Rama de trabajo para el servidor](https://github.com/RedBed24/ISO2-2023-B05/tree/server/feature/gestion_encuestas_informativas)

# Pruebas   
Realizado por Francisco Javier y Daniel (22/12/2023)

Hemos completado con éxito la fase de testing de la iteración 4. Después de rigurosas pruebas y análisis exhaustivos, podemos confirmar que todas las funcionalidades han sido implementadas de manera correcta y eficiente.

Los resultados obtenidos durante el proceso de testing son altamente satisfactorios, demostrando la robustez y estabilidad del sistema. Se han abordado todas las incidencias identificadas durante las pruebas, y el producto final cumple con los requisitos especificados en el alcance del proyecto.
El testing está oficialmente en el pasado, y IT4 ha finalizado sin contratiempos ni retrasos. ¡Excelente trabajo!
