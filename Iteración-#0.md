# Introducción
Los pasos para abordar un proyecto mediante el Proceso Unificado de Desarrollo son:

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/1ca47690-bfe7-44b4-b8bd-2249cef7bbce)

# 1. Identificar los Requisitos Funcionales

### Organizadores de eventos docentes
- **RF1.** ***Apertura de Eventos***
    - Deben poder abrir eventos para recoger la asistencia de los alumnos, indicando si son online o presenciales, y permitir la geolocalización y el registro mediante Bluetooth en eventos presenciales.
- **RF2.** ***Gestión de Encuestas Docentes***
    - Deben poder lanzar y gestionar encuestas de calidad para que los asistentes puedan valorar los eventos.

### Organizadores de eventos informativos y/o divulgativos 
- **RF3.** ***Gestión de Eventos Informativos***
    - Pueden crear y gestionar eventos informativos y divulgativos, como charlas y conferencias.
- **RF4.** ***Gestión de Encuestas de Calidad***
    - Pueden habilitar y gestionar encuestas de calidad para estos eventos.

### Gestores de eventos
- **RF5.** ***Asignación de Alumnos y Profesores***
    - Pueden asignar alumnos a cursos/asignaturas y profesores a cursos/asignaturas.

### Asistentes a eventos
- **RF6.** ***Consulta de Eventos***
    - Deben poder consultar los eventos disponibles en el calendario, según su tipo.
- **RF7.** ***Registro en Eventos***
    - Deben poder registrarse en eventos específicos lanzados por los organizadores correspondientes.
- **RF8.** ***Valoración de Eventos***
    - Pueden valorar los eventos si los organizadores habilitan los mecanismos de evaluación.

### Servidor
- **RF9.** ***Gestión de Eventos OD***
    - Administra la información de todos los eventos, su programación, asistencia y otros datos relacionados con el **organizador docente**.
- **RF10.** ***Gestión de Eventos OI***
    - Administra la información de todos los eventos, su programación, asistencia y otros datos relacionados con el **organizador informativo y/o divulgativo**.
- **RF11.** ***Gestión de Eventos AE***
    - Administra la información de todos los eventos, su programación, asistencia y otros datos relacionados con el **asistente a eventos**.
- **RF12.** ***Gestión de Eventos GE***
    - Administra la información de todos los eventos, su programación, asistencia y otros datos relacionados con el **gestor de eventos**.
- **RF13.** ***Gestión de Encuestas OD***
    - Administra el lanzamiento y recopilación de encuestas de calidad para eventos por parte del **organizador docente**.
- **RF14.** ***Gestión de Encuestas OI***
    - Administra el lanzamiento y recopilación de encuestas de calidad para eventos por parte del **organizador informativo**.
- **RF15.** ***Login***
    - Administra la información de todos los eventos, su programación, asistencia y otros datos relacionados.

# 2. Vinculación de los Requisitos escogidos a Casos de Uso

### Organizadores de eventos docentes

|**Requisito Funcional** |**Nombre** |**Caso de uso** |
| :-: | :-: | :-: |
|RF1 |Apertura de eventos |CDU.OD.01 |
|RF2 |Gestión de Encuestas Docentes |CDU.OD.02 |

### Organizadores de eventos informativos y/o divulgativos

|**Requisito Funcional** |**Nombre** |**Caso de uso** |
| :-: | :-: | :-: |
|RF3 |Gestión de Eventos Informativos|CDU.OI.01 |
|RF4 |Gestión de Encuestas de Calidad |CDU.OI.02 |

### Gestores de Eventos

|**Requisito Funcional** |**Nombre** |**Caso de uso** |
| :-: | :-: | :-: |
|RF5 |Asignación de Alumnos y Profesores |CDU.GE.01 |

### Asistentes a Eventos

|**Requisito Funcional** |**Nombre** |**Caso de uso** |
| :-: | :-: | :-: |
|RF6 |Consulta de Eventos |CDU.AE.01 |
|RF7 |Registro en Eventos |CDU.AE.02 |
|RF8 |Valoración de Eventos |CDU.AE.03 |

### Servidor
|**Requisito Funcional** |**Nombre** |**Caso de uso** |
| :-: | :-: | :-: |
|RF9 |Gestión de Eventos OD |CDU.SR.01 |
|RF10 |Gestión de Eventos OI |CDU.SR.02 |
|RF11|Gestión de Eventos AE |CDU.SR.03 |
|RF12 |Gestión de Eventos GE |CDU.SR.04 |
|RF13 |Gestión de Encuestas OD |CDU.SR.05 |
|RF14 |Gestión de Encuestas OI |CDU.SR.06 |
|RF15 |Login |CDU.SR.07 |

## Diagramas de Casos de Uso
### Organizadores de eventos docentes

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/b819dd5b-7a1d-4711-8ea1-0dc8c1b1a61f)

### Organizadores de eventos informativos y/o divulgativos

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/79305eb7-241a-4ab4-af4f-ffd51b2f9b42)

### Gestores de eventos

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/d10cb88b-be6e-4d30-adc0-f1c42dedb61d)

### Asistentes a eventos

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/de7e797c-8856-481b-9615-d058a5f0dbcf)

### Servidor

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/cf3c32b4-3d47-4441-9d2c-de1091dd5d28)


# 3. 4. Tabla de prioridades e iteraciones

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/a63e5e94-d52c-45e8-b442-7213f110ffd1)

Se han usado **grupos funcionales** en la realización de las iteraciones.

# 5. 6. Secuencia de las iteraciones junto a los esfuerzos de las disciplinas (RADIT)
["Iteraciones_Lab"](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/marcelo_chinarro_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B7AE50EF2-BDED-411D-A53E-D985E6989EE7%7D&file=iteraciones_lab.xlsx&action=default&mobileredirect=true) incluye la secuencia de las iteraciones del proyecto y los esfuerzos de las disciplinas en cada iteración.

Un ciclo en PUD se compone de cuatro fases: inicio, elaboración, construcción y transición. Cada fase puede realizarse en una o varias iteraciones:

|***FASES PUD*** |**Fase de inicio** |**Fase de elaboración** |**Fase de construcción** |**Fase de transición** |
| :-: | :-: | :-: | :-: | :-: |
|**Iteraciones** |It0 |It1 - It6 | It7 - It9 | Periodo de garantía |
|**Obtenemos** |Planificación |Versión Alpha | Versión Beta |Versión Final |

# 7. Estimación del esfuerzo, duración y coste del proyecto
- Esfuerzo total: **601 horas**
- Coste total: **31930 €**
- Duración total: **41 días**
- Fecha de finalización del proyecto: **26/01/2024**

# 8. Simular el Proceso Software de la empresa
Es momento de comenzar el proyecto siguiendo la planificación establecida. 

Hemos realizado los siguientes **supuestos**:
- La jornada laboral son 8 horas de lunes a viernes.
- No se trabaja los días festivos: ni 6, 8 y 25 de diciembre ni 1 de enero.
- El horario de trabajo son 5 horas por la mañana y 3 por la tarde.

## Archivos adjuntos
Las diferentes versiones generadas de estos archivos quedarán registradas en [**Trazabilidad**](https://github.com/RedBed24/ISO2-2023-B05/wiki/Trazabilidad):
- [**"Iteraciones_Lab"**](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/marcelo_chinarro_alu_uclm_es/Documents/Calendario_Iteraciones_Lab.xlsx?d=w7ae50ef2bded411da53ed985e6989ee7&csf=1&web=1&e=UZXKLY) contiene la planificación de las iteraciones.

- [**"Planificación_Lab_Excel"**](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/samuel_espejo_alu_uclm_es/Documents/Planificacion_Lab_Excel.xlsx?d=w945ed3604da84831b0143068f9faf811&csf=1&web=1&e=joWMmn) contiene el calendario a seguir por la planificación.

- [**"Planificación_Lab_Word"**](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/daniel_ayuso2_alu_uclm_es/Documents/Planificaci%C3%B3n_Lab_Word.docx?d=w92b19df77ae645d98a88dd8d02d989a8&csf=1&web=1&e=9gAQCF) es el Word compartido que usamos para realizar poco a poco la planificación.

Ante imprevistos y fallos de planificación, actuaremos como consideremos para solucionarlos de la mejor forma posible. Todos esos posibles acontecimientos quedarán registrados en la wiki en caso de que se den.

La iteración #0 anteriormente documentada quedará registrada como [Iteración #0 antigua](https://github.com/RedBed24/ISO2-2023-B05/wiki/Iteraci%C3%B3n-%230-antigua) ya que nos percatamos de que hicimos una mala planificación y tuvimos que rehacerla.
