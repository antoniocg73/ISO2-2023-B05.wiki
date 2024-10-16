# Introducción
Los pasos para abordar un proyecto mediante el Proceso Unificado de Desarrollo son:

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/1ca47690-bfe7-44b4-b8bd-2249cef7bbce)

# 1. Identificar los Requisitos Funcionales

### General
- **RF1.** ***Login***
    - Todos los usuarios deben poder autenticarse para acceder a la aplicación.

### Organizadores de eventos docentes
- **RF2.** ***Apertura de Eventos***
    - Deben poder abrir eventos para recoger la asistencia de los alumnos, indicando si son online o presenciales, y permitir la geolocalización y el registro mediante Bluetooth en eventos presenciales.
- **RF3.** ***Gestión de Encuestas***
    - Deben poder lanzar y gestionar encuestas de calidad para que los asistentes puedan valorar los eventos.

### Organizadores de eventos informativos o divulgativos 
- **RF4.** ***Gestión de Eventos***
    - Pueden crear y gestionar eventos informativos y divulgativos, como charlas y conferencias.
- **RF5.** ***Gestión de Encuestas de Calidad***
    - Pueden habilitar y gestionar encuestas de calidad para estos eventos.

### Gestores de eventos
- **RF6.** ***Asignación de Alumnos y Profesores***
    - Pueden asignar alumnos a cursos/asignaturas y profesores a cursos/asignaturas.

### Asistentes a eventos
- **RF7.** ***Consulta de Eventos***
    - Deben poder consultar los eventos disponibles en el calendario, según su tipo.
- **RF8.** ***Registro en Eventos***
    - Deben poder registrarse en eventos específicos lanzados por los organizadores correspondientes.
- **RF9.** ***Valoración de Eventos***
    - Pueden valorar los eventos si los organizadores habilitan los mecanismos de evaluación.

### Servidor
- **RF10.** ***Gestión de Usuarios***
    - Administra la autenticación de todos los usuarios y sus roles.
- **RF11.** ***Gestión de Eventos***
    - Administra la información de todos los eventos, su programación, asistencia y otros datos relacionados.
- **RF12.** ***Gestión de Encuestas***
    - Administra el lanzamiento y recopilación de encuestas de calidad para eventos.

# 2. Vinculación de los Requisitos escogidos a Casos de Uso

La nomenclatura de los casos de uso está relacionada con su correspondiente actor:

|**Requisito Funcional** |**Nombre** |**Caso de uso** |
| :-: | :-: | :-: |
|RF1 |Login |CDU.US.01 |
|RF2 |Apertura de eventos |CDU.OD.01 |
|RF3 |Gestión de encuestas |CDU.OD.02 |
|RF4 |Gestión de eventos |CDU.OI.01 |
|RF5 |Gestión de encuestas de calidad |CDU.OI.02 |
|RF6 |Asignación de alumnos y profesores |CDU.GE.01 |
|RF7 |Consulta de eventos |CDU.AE.01 |
|RF8 |Registro en eventos |CDU.AE.02 |
|RF9 |Valoración de eventos |CDU.AE.03 |
|RF10 |Gestión de usuarios |CDU.SR.01 |
|RF11 |Gestión de eventos |CDU.SR.02 |
|RF12 |Gestión de encuestas |CDU.SR.03 |

## Diagramas de Casos de Uso
### Organizadores de eventos docentes

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/c90e90f5-1f9d-4580-92c5-488bae609216)

### Organizadores de eventos informativos y/o divulgativos

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/8312bff4-75fe-4f6e-b3a8-c27946f13dcb)

### Gestores de eventos

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/1f8b5293-b8f8-4de3-9fe7-50aa7ba3103c)

### Asistentes a eventos

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/3950f800-b86b-414d-a7f5-d64b19e89aaa)

### Servidor

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/15a42abb-07ff-49fe-afea-b3f0870d10fe)


# 3. 4. Tabla de prioridades e iteraciones
|**Iteración** |**Caso de uso** |**Nombre** |**Prioridad** |
| :-: | :-: | :-: | :-: |
|It1 |CDU.OD.01 |Apertura de Eventos |1 |
|It2 |<p>CDU.OI.01 </p><p>CDU.SR.02</p>|Gestión de Eventos|1 |
|It3 |<p>CDU.OD.02</p><p>CDU.SR.03 </p>|Gestión de Encuestas (E Docentes)|2 |
|It4 |CDU.OI.02 |Gestión de Encuestas (E Informativos/Divulgativos)|2 |
|It5 |CDU.GE.01 |Asignación de Alumnos y Profesores |3 |
|It6 |<p>CDU.US.01</p><p>CDU.SR.01 </p>|Login y gestión de los usuarios |3 |
|It7 |CDU.AE.01 |Consulta de Eventos |4 |
|It8 |CDU.AE.02 |Registro en Eventos |4 |
|It9 |CDU.AE.03 |Valoración de Eventos |5 |

Se han usado **grupos funcionales** en las iteraciones 2, 3 y 6.

# 5. 6. Secuencia de las iteraciones junto a los esfuerzos de las disciplinas (RADIT)
[Excel Planificación](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/marcelo_chinarro_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B7AE50EF2-BDED-411D-A53E-D985E6989EE7%7D&file=iteraciones_lab.xlsx&action=default&mobileredirect=true)

# 7. Estimación del esfuerzo, duración y coste del proyecto
- Esfuerzo total: **453 horas**
- Coste total: **21950 €**
- Duración total: **30 días**
- Fecha de finalización del proyecto: **04/01/2024**

# 8. Simular el Proceso Software de la empresa
Es momento de comenzar el proyecto siguiendo la planificación establecida. 

Hemos realizado los siguientes **supuestos**:
- La jornada laboral son 8 horas de lunes a viernes.
- No se trabaja los días festivos: ni 6, 8 y 25 de diciembre ni 1 de enero.
- El horario de trabajo son 5 horas por la mañana y 3 por la tarde.

A partir de los supuestos, construimos dos calendarios:
- ***Calendario de entrega de iteraciones***
 
![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/1a4db2bd-0ceb-4fd5-a6af-b20a48adb0b5)

- ***Calendario de entrega de disciplinas de cada iteración***

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/4ddf6070-4c0c-4d93-adb4-201d9539a7e5)

*En un proyecto real, se debería respetar en su totalidad el calendario de las disciplinas*. Sin embargo, esto es una simulación y, aunque intentaremos respetarlo, el que seguiremos seriamente será el **calendario de las iteraciones**.

Ante imprevistos y fallos de planificación, actuaremos como consideremos para solucionarlos de la mejor forma posible. Todos esos posibles acontecimientos quedarán registrados en la wiki en caso de que se den.
