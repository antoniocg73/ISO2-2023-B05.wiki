# Índice
- Gestión de Cambios
- Gestión de Versiones
- Almacenamiento de incrementos y versionado
- Ramificación
- Construcción del sistema
- Liberalización

# Gestión de Cambios
El director abrirá **issues** según las tareas que se deban realizar y las asignará a los integrantes que deban realizarlas. A la hora de gestionar los **cambios** en los componentes del sistema, los miembros del equipo cerrarán sus correspondientes issues y realizarán los commits en las fechas indicadas en la planificación a no ser que, una vez cerrados los issues, se les indique lo contrario.

Ante las peticiones de pull-requests, el director valorará si se deben realizar o no.

### Nomenclatura de los commits
La nomenclatura de los archivos será ***"Disciplina Sigla v.X.Y.Z"***:
- ***Disciplina***: Requisitos, Análisis, Diseño, Implementación o Pruebas.
- ***Sigla***: SR, OD, OI, GE o AE.
- ***Versión del trabajo de cada disciplina***: v.0.1.0, v.0.2.0, etc. 

La versión del commit **inicial** de cada disciplina debe ser la versión esperada del sistema para esa iteración. 

La **versión Z (Patch)** cambiará según los fallos que surjan en la misma disciplina o las correcciones que deban realizarse para dar por concluida la disciplina en cuestión.

Algunos ejemplos de nombres de commits son: "Implementación OD v.0.2.0" , "Análisis OI v.0.2.0", "Requisitos SR v.0.3.0", "Pruebas AE v.0.1.0", "Diseño GE v.0.1.0", "Implementación OD v.0.2.1", etc.

# Gestión de Versiones
Cada versión de cada sistema se representará mediante ***Semantic Versioning***, es decir, por **X.Y.Z** siendo:
- **X - Major**. Cambios que rompen con la compatibilidad.
- **Y - Minor**. Cambios que amplían las funcionalidades de la aplicación.
- **Z - Patch**. Cambios para arreglar fallos.

A continuación se detallan, las versiones de cada uno de los sistemas según el cumplimiento de las iteraciones:

### Organizadores docentes
|**Versión** |**Iteración** |**Caso de uso** | **Nombre** | **Requisito Funcional** |
| :-: | :-: | :-: | :-: | :-: |
|***v.0.1.0*** | Cumplida la ***it1*** | CDU.OD.01 | Apertura de eventos | RF1 |
| ***v.0.2.0*** | Cumplida la ***it3*** | CDU.OD.02 | Gestión de encuestas Docentes | RF2 |

### Organizadores informativos y divulgativos
|**Versión** |**Iteración** |**Caso de uso** | **Nombre** | **Requisito Funcional** |
| :-: | :-: | :-: | :-: | :-: |
| ***v.0.1.0*** | Cumplida la ***it2*** | CDU.OI.01 | Gestión de eventos Informativos | RF3 |
| ***v.0.2.0*** | Cumplida la ***it4*** | CDU.OI.02 | Gestión de encuestas de calidad | RF4 |

### Gestores de eventos
|**Versión** |**Iteración** |**Caso de uso** | **Nombre** | **Requisito Funcional** |
| :-: | :-: | :-: | :-: | :-: |
| ***v.0.1.0*** | Cumplida la ***it5*** | CDU.GE.01 | Asignación de alumnos y profesores | RF5 |

### Asistentes a eventos
|**Versión** |**Iteración** |**Caso de uso** | **Nombre** | **Requisito Funcional** |
| :-: | :-: | :-: | :-: | :-: |
| ***v.0.1.0*** | Cumplida la ***it7*** | CDU.AE.01 | Consulta de eventos | RF6 |
| ***v.0.2.0*** | Cumplida la ***it8*** | CDU.AE.02 | Registro en eventos | RF7 |
| ***v.0.3.0*** | Cumplida la ***it9*** | CDU.AE.03 | Valoración de eventos | RF8 |

### Servidor 
|**Versión** |**Iteración** |**Caso de uso** | **Nombre** | **Requisito Funcional** |
| :-: | :-: | :-: | :-: | :-: |
| ***v.0.1.0*** | Cumplida la ***it1*** | CDU.SR.01 | Gestión de Eventos OD | RF9 |
| ***v.0.2.0*** | Cumplida la ***it2*** | CDU.SR.02 | Gestión de Eventos OI | RF10 |
| ***v.0.3.0*** | Cumplida la ***it3*** | CDU.SR.05 | Gestión de Encuestas OD | RF13 |
| ***v.0.4.0*** | Cumplida la ***it4*** | CDU.SR.06 | Gestión de Encuestas OI | RF14 |
| ***v.0.5.0*** | Cumplida la ***it5*** | CDU.SR.04 | Gestión de Eventos GE | RF12 |
| ***v.0.6.0*** | Cumplida la ***it6*** | CDU.SR.07 | Login | RF15 |
| ***v.0.7.0*** | Cumplida la ***it7*** | CDU.SR.03 | Gestión de Eventos AE | RF11 |

Ver [Planificación_Lab_Word](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/daniel_ayuso2_alu_uclm_es/Documents/Planificaci%C3%B3n_Lab_Word.docx?d=w92b19df77ae645d98a88dd8d02d989a8&csf=1&web=1&e=2NfXHH).

## Aprendizaje

En las dos últimas semanas del trabajo hemos conseguido entender algunos factores muy importantes como la organización de un proyecto en módulos.
Planteamos dividir el servidor en módulos donde cada módulo se encargaba de trabajar con cada sistema cliente, además de un módulo extra para el main.
Por falta de tiempo, decididmos no llevar esto a acabo y simplemente dejarlo indicado aquí.

Tras descubir cómo dividir los proyectos en módulos, nos dimos cuenta de que nuestra planificación de las versiones tampoco era correcta.
Habría que tener más granularidad y especificar en qué versión se encontraba cada módulo en cada iteración.

### Gestión de Versiones en el repositorio de Visual Paradigm Online
Se crearán 5 ramas en el repositorio de VPP: **una para cada sistema.**

La nomenclatura de los archivos será ***"Sigla v.X.Y.Z.vpp"***:
- ***Sigla***: SR, OD, OI, GE o AE.
- ***Versión del diagrama de cada sistema***: v.0.1.0, v.0.2.0, etc. 
- ***.vpp***: extensión de los archivos de Visual Paradigm.

Así, por ejemplo, para la **it1** se subirán:
- Archivo denominado ***"SR v.0.1.0.vpp"*** a la rama server/main
- Archivo llamado ***"OD v.0.1.0.vpp"*** a la rama od_asistencia/main.


# Almacenamiento de incrementos y versionado
**Usaremos dos repositorios** para almacenar los incrementos de las versiones: uno de **GitHub** y otro de **Visual Paradigm Online**. 

Se usará la versión más reciente de un componente almacenado en el repositorio de GitHub para trabajar en la siguiente versión del mismo. La versión más reciente de un componente corresponde a aquella cuyo número de versión sea más alto. El repositorio de Visual Paradigm Online nos permite trabajar a todos directamente sobre el mismo archivo de manera que no tenemos que pasarlo al equipo por cada cambio que se realice, por mínimo que sea.

Así, conseguiremos identificar fácilmente las versiones de nuestros componentes, visualizaremos los cambios rápidamente mediante el registro y conseguiremos un desarrollo independiente además de colaborativo: 

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/93132109-c766-498c-af97-16235641becd)

# Ramificación
- Una rama **master** o rama de producción
- Una rama **hotfixes** para errores urgentes
- Una rama **releases** o ramas de pre - producción
- Una rama **develop** o rama de desarrollo

**NOTA**. ***Deberíamos haber aplicado los 4 tipos de rama mencionados para cada uno de los sistemas. Hemos utilizado la rama main de cada sistema como si fuera la rama develop de cada uno porque tomamos como ejemplo el Git Flow general mostrado en teoría e intentamos aplicarlo. Sin embargo, en teoría era en un mismo sistema.***

- Cinco ramas **main** o ramas de sistemas que representen cada uno de los sistemas a desarrollar. **Estas ramas se abren desde la rama develop**:
    - Una rama que represente el sistema de los organizadores docentes: **od_asistencia/main**
    - Una rama que represente el sistema de los organizadores informativos y divulgativos: **oi_asistencia/main**
    - Una rama que represente el sistema de los gestores de eventos: **ge_asistencia/main**
    - Una rama que represente el sistema de los asistentes a eventos: **ae_asistencia/main**
    - Una rama que represente el sistema del servidor: **server/main**
- Las ramas **feature** o ramas de características **se abren desde cada uno de los sistemas que se trabajan en cada iteración**. Por ejemplo, si en la it1 se trabajan los sistemas del servidor y de los organizadores docentes, se abrirá una rama de características en server/main y otra en od_asistencia/main.

En la siguiente imagen, se muestran las **interacciones** entre la **rama de desarrollo**, las **ramas de sistemas** y las **ramas de características**:

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/81b70290-4c2c-4377-a05b-7f559e4416d4)


# Construcción del sistema
La construcción del sistema es el proceso de creación del ejecutable del sistema completo. Con **Maven**, lograremos compilar y vincular los componentes de los sistemas de manera que conseguiremos la integración de todos los sistemas en un solo ejecutable.

# Liberalización
El proceso de liberalización del proyecto consistirá en el lanzamiento de tres releases:
- **Alpha** ***(v.0.6.0-alpha)***. La integración de las versiones de los distintos sistemas excepto el sistema relacionado con los asistentes a eventos, es decir, el sistema en conjunto hasta la it6 incluida.
- **Beta** ***(v.1.0.0-beta)***. La corrección de los defectos de la versión alpha, el cumplimiento de las iteraciones restantes y la integración de los componentes.
- **Final** ***(v.1.0.X-final)***. El sistema resultante al corregir los defectos de la versión beta y al transcurrir el periodo de garantía con el cliente.
 
