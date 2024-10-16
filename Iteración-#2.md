
![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/1d6fdb53-6d6f-43cc-8b52-3d2cf0eeda6d)

**Aclaración:** Sale en algún diagrama de la iteración anterior que lo hemos modificado hoy y la realidad es que no. Intentaremos tener cuidado con esto para no seguir arrastrando este fallo en futuras iteraciones.
# Requisitos
Realizado por Antonio y Noelia (04/12/2023).

Se han capturado los requisitos para la iteración y se han añadido como el flujo de eventos del caso de uso.
## Organizador Informativo - Gestión de Eventos Informativos
![FLujo principal](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/712e654a-221a-4be1-9cd7-ae856429da16)

## Servidor - Gestión de eventos OI
![Flujo principal](https://github.com/RedBed24/ISO2-2023-B05/assets/114737627/e0f31ac6-9f43-446f-9647-f15ec6d40fbc)


# Análisis
Realizado por Antonio y Noelia (04/12/2023).

Se han creado los siguientes Diagramas de Clases de Análisis con las siguientes clases:
## Organizador Informativo - Gestión de Eventos Informativos
* **IOrganizadorInformativo**: clase encargada de la creación y gestión de eventos.

* **Control Eventos**: clase de control para las diferentes tareas relacionadas los eventos.

* **Evento**: datos del evento presencial u online.

* **IServidor**: clase que comunica con el servidor.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737553/1fc79f2c-48cf-4f41-84b8-705be084b3c6)


## Servidor - Gestión de eventos OI

* **ISistemaOI**: clase que funciona como comunicación entre el sistema del organizador informativo y el servidor

* **Control Eventos**: clase de control para las diferentes tareas relacionadas los eventos.

* **Evento**: datos del evento presencial u online.

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737553/dcfb2e5b-8888-45e2-82ac-c531b7f44e12)


# Diseño

Realizado por Samuel y Marcelo (7/12/2023).

Se han creado los siguientes diagramas de Diseño con las siguientes clases:

## CD - OI - Gestión Eventos Informativos

- **IOrganizadorInformativo**: Clase de presentación que se encarga de cargar datos y asegurar que sean correctos en forma.
- **TipoEventoInformativo**: Enumeración de dominio para distinguir entre charlas y conferencias.
- **EventoInformativo**: Clase de dominio encargada de mantener información sobre los eventos informativos.
- **ControlEventoInformativo**: Clase de dominio para parsear datos del usuario, validar la existencia de los datos y llevar a cabo las acciones que se requieran.

![CD - OI - Gestion Eventos Informativos](https://github.com/RedBed24/ISO2-2023-B05/assets/69651116/38e7ca64-6a8a-4f52-b75e-9e4236a80f29)

## CD - SRV - Gestión Eventos Informativos

- **ControlEventoInformativo**: Clase de dominio para recibir los mensajes del cliente, validar la existencia de los datos y llevar a cabo las acciones que se requieran.
- **EventoInformativo**: Clase de dominio encargada de mantener información sobre los eventos informativos.

![DC - SRV - Gestion Eventos OI](https://github.com/RedBed24/ISO2-2023-B05/assets/114397907/2f05f2e3-cdfc-4480-8f4f-1eb9619512a2)

## Eventos

Para intentar hacer una mayor reutilización de elementos, lo que ha llevado a crear un diagrama en la rama de la cual surgieron todas las otras del repositorio interno del VP.
Este es el digrama resultante:

![DC - Eventos](https://github.com/RedBed24/ISO2-2023-B05/assets/69651116/ce7614ed-4a09-46a5-a948-dd751b29fb0c)

Se ha intentado llevar este commit a las otras ramas.
Como prueba, se intentó hacer primero en la del servidor.
Pero se han traído cambios que no estaban previstos y se ha decidido esperar a la siguiente reunión para intentar solventar este problema entre todos.
Se puso en común previamente la idea de llevar a cabo estos cambios, pero no se estimó qué suponía.
Por ahora, quedan la rama del servidor y la original del laboratorio editadas.

# Implementación

Realizado por Samuel y Marcelo (7/12/2023).

Se pueden encontrar las ramas correspondientes al desarrollo en:

- [Servidor](https://github.com/RedBed24/ISO2-2023-B05/tree/server/feature/gestion_eventos_informativos)
- [Cliente Informativo](https://github.com/RedBed24/ISO2-2023-B05/tree/oi_asistencia/feature/gestion_eventos_informativos)

Se ha intentado hacer rutilización de paquetes mediante creación de otro proyecto maven para los eventos y sus excepciones.
Esto a llevado a la creación de otra rama:

- [Eventos](https://github.com/RedBed24/ISO2-2023-B05/tree/eventos/main)

Al intentar añadir este como dependencia a otros proyectos ha causado problemas ya que se debe subir a un repositorio.
No vale el repositorio local como se pensaba.
Tras hablar con Ismael descubrimos que se copiaría directamente el archivo .jar.
Todo esto se discute con mayor énfasis en las reuniones.

# Pruebas  
Realizado por Francisco Javier y Daniel (8/12/2023)  

El proceso de testing de la iteración 2 ha concluido satisfactoriamente. Sin embargo, lamentamos informar que hemos experimentado un ligero retraso de un día debido a un problema identificado durante la fase de implementación. Este retraso no afecta demasiado a la planificación global, debido que la iteración 3 se comienza este lunes 11 de diciembre (como estaba planeado). En lo único que este problema nos ha condicionado es en aplazar el trabajo del testing un día más.
