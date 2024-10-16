# Reunión #0 (19/10/2023)
## Planificación de la reunión
1. Elegir una fecha para realizar las reuniones periódicamente
2. Identificar tareas a realizar
3. Crear los grupos de trabajo y asignar las tareas
4. Asignar roles del equipo de desarrollo
5. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Elegir una fecha para realizar las reuniones periódicamente
Escogimos **martes por la mañana** porque planteamos la posibilidad de reunirnos 1 hora antes antes y 15 minutos después de la clase de laboratorio de ISO2:  
- La hora previa la dedicaríamos a poner en común el trabajo de cada uno y tomar decisiones al respecto.   
- En la reunión posterior comentamos el trabajo que cada grupo llevará a cabo a lo largo de la semana. Realmente, nos sirve para planificar la siguiente reunión mientras no tengamos el calendario de trabajo ni la planificación del proyecto. Una vez los determinemos, probablemente suprimamos esta "reunión posterior", puesto que puede resultar innecesaria.

## 2. Identificar tareas a realizar
Entre todos y con la poca información de la que disponíamos en el momento, decidimos que las tareas más inmediatas eran las siguientes:
- **Informarse acerca de GitHub** y la manera de trabajar con la herramienta demandada por el proyecto: creación del repositorio, invitar a los participantes, aprender sobre el control de ramas, gestión de issues...
- Realizar una **lectura intensiva del Enunciado de Prácticas** e identificar los requisitos y su posible mapeo con CDU.
- **Ojear las wikis de los repositorios de alumnos anteriores** mostrados en clase para aprender y tomar ideas sobre la metodología de trabajo y la documentación realizada. ([Rosa María Fernandez](https://github.com/RosaMariaFdez/2022-ISO2-BC2) y [Gonzalo Arévalo](https://github.com/GonzaloArevalo0/ISO2-2022-A01)) 

## 3. Crear los grupos de trabajo y asignar las tareas
Bajo los criterios de conocimientos previos sobre el tema y afinidad de los compañeros, **definimos los grupos de trabajo** que iban a desempeñar las tareas seleccionadas. Planteamos la posibilidad de modificar las siguientes parejas tras la iteración 0:
- Grupo 1: *Marcelo y Daniel*
    - Tarea asignada: Ojear las wikis de los repositorios de alumnos anteriores  
      Concluida el [23/10/2023](https://github.com/RedBed24/ISO2-2023-B05/issues/2)
- Grupo 2: *Samuel y Francisco (Paco Moon)*
    - Tarea asignada: Informarse acerca de GitHub  
      Concluida el [24/10/2023](https://github.com/RedBed24/ISO2-2023-B05/issues/3)
- Grupo 3: *Antonio y Noelia*
    - Tarea asignada: Realizar una lectura intensiva del Enunciado de Prácticas  
      Concluida el [21/10/2023](https://github.com/RedBed24/ISO2-2023-B05/issues/1)

En el momento en el que cada pareja terminó su tarea, no sabíamos aún cómo abrir y cerrar issues. Por eso, las respectivas issues quedan completadas más tarde a cuando realmente se realizaron.

## 4. Asignar roles del equipo de desarrollo
Escogimos a los compañeros que iban a desempeñar los roles de Director y Secretario sin apenas dificultades ya que se propusieron ellos mismos como candidatos.
- Director: *Samuel* 
- Secretario: *Daniel*

## 5. Finalizar la reunión recopilando conclusiones constructivas
Cada uno expuso de manera activa sus puntos de vista. Se obtuvieron soluciones rápidas en cuanto a la división del trabajo, poniéndonos de acuerdo con facilidad y nos han surgido preguntas interesantes a realizar en la siguiente clase de laboratorio.

---

# Reunión #1 (24/10/2023)
## Planificación de la reunión
1. Esbozar el formato de nuestra wiki
2. Entender el enunciado de prácticas 
3. Acerca de GitHub
4. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Esbozar el formato de nuestra wiki
Tras analizar repositorios de de alumnos anteriores ([Rosa María Fernandez](https://github.com/RosaMariaFdez/2022-ISO2-BC2) y [Gonzalo Arévalo](https://github.com/GonzaloArevalo0/ISO2-2022-A01)) creemos conveniente dividir nuestra wiki de la siguiente manera:
 
![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/4f7d7cea-4797-49d9-9016-4b1291d83e94)

Así, la wiki estará compuesta por cinco apartados con sus correspondientes subapartados: **Home, Reuniones, Iteraciones, Plan de Configuración y Características de calidad**.

## 2. Entender el enunciado de prácticas
El enunciado de la práctica consiste en lanzar un servicio llamado *Asistencia* implementado con una **herramienta multidispositivo cliente/servidor** de manera que la aplicación estará enfocada tanto para **dispositivos móviles**, como **aplicación de escritorio** y como **aplicación web**. Por tanto, tenemos 4 sistemas: servidor y los tres tipos de clientes.

El servicio gestiona la asistencia a **4 tipos de eventos**:
- Eventos docentes
- Eventos divulgativos
- Eventos informativos
- Reuniones directivas

Hay **4 tipos de usuarios**:
- Organizadores de eventos docentes
- Organizadores de eventos informativos o divulgativos
- Gestores de eventos
- Asistentes a eventos

**En el enunciado identificamos 17 requisitos funcionales** por parte de los organizadores docentes, gestores de eventos y asistentes a eventos. También se indica qué tipos de asistentes pueden acudir a qué tipos de eventos.

Por último, *anotamos otras indicaciones* acerca de la **iteración 0 y final, del equipo de desarrollo, de la gestión de calidad y de la gestión de configuración**. *Se propuso una forma preliminar de afrontar los requisitos funcionales y mapearlos a casos de uso*, pero quedó descartada cuando caímos en que, aunque dos requisitos giren en torno a una misma parte del sistema (por ejemplo, lanzar encuestas de calidad y valorarlas), no podemos asumir que pueden ser englobados en un mismo caso de uso (cada funcionalidad la realiza un actor distinto, los flujos de evento serían diferentes, etc).

## 3. Acerca de GitHub
Este punto lo dejamos para el final de la reunión porque aún seguíamos sin estar suficientemente familiarizados con GitHub.

Se realizaron algunas pruebas de pull requests e issues en un repositorio aparte con el objetivo de entenderlas mejor. 

## 4. Finalizar la reunión recopilando conclusiones constructivas
Al acabar la reunión, nos dimos cuenta de que habíamos empleado tiempo de la reunión de más en contar el *formato de la wiki*. Creemos que mereció la pena para organizar correctamente la información, sobre todo, de las primeras reuniones que no estábamos documentando en el repositorio (#0 y #1).

En relación al *enunciado de prácticas*, fuimos más rápido debido a que, aunque las tareas fueron previamente asignadas a cada pareja, tuvimos tiempo las demás para poder realizar una lectura intensiva del mismo y contribuir al trabajo realizado por Antonio y Noelia. La propuesta preliminar mencionada nos sirvió para debatir acerca de los requisitos funcionales identificados e incluso para plantear una siguiente tarea: **identificar un número limitado de casos de uso** con el fin de reducir la complejidad del problema. Una última anotación que hicimos sobre este punto fue **el reconocimiento de los sistemas** que componen el servicio.

Para acabar, vimos que **debemos adaptarnos todos a GitHub** para poder ser más productivos, aunque sea poco a poco.

Concluida el [30/10/2023](https://github.com/RedBed24/ISO2-2023-B05/issues/4)

---

# Reunión #2 (31/10/2023)
## Planificación de la reunión
1. Identificar un número limitado de Requisitos Funcionales
2. Mapear Requisitos Funcionales a Casos de Uso
3. Tabla de prioridades e iteraciones
4. Vincular Visual Paradigm Online
5. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Identificar un número limitado de Requisitos Funcionales
El trabajo de los puntos 1, 2 y 3 de esta reunión fue realizado en un [Word compartido](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/daniel_ayuso2_alu_uclm_es/Documents/Planificaci%C3%B3n_Lab_Word.docx?d=w92b19df77ae645d98a88dd8d02d989a8&csf=1&web=1&e=G2fago) que quedará subido. Aunque en el documento tratemos todos los requisitos, somos conscientes de que debemos simplificar y hacer una selección para reducir la complejidad del proyecto. Por eso, **se han marcado en amarillo los requisitos con los que probablemente nos quedemos**. La propuesta realizada no quedará documentada porque pretendemos redactarla y tratarla más a fondo en el apartado correspondiente a la Iteración 0. Sí cabe destacar que *pretendemos escoger los requisitos de forma proporcional a la cantidad de usuarios que hay*, esto es, no elegiremos cuatro requisitos de los gestores de eventos y ninguno de los asistentes a eventos sino que seleccionaremos un poco de cada uno de los sistemas.

Además de los requisitos que se especifican de forma explícita en el enunciado de prácticas, **hemos agregado más requisitos** como la necesidad de un Login (presente en todos los usuarios) y otros relacionados con los organizadores de eventos divulgativos e informativos.

## 2. Mapear Requisitos Funcionales a Casos de Uso
Una vez que analizamos e identificamos los requisitos funcionales, es conveniente mapearlos a casos de uso. **En principio, el mapeo será 1:1** (1 RF = 1 CDU), salvo en algún caso de uso en el que es posible que englobemos más de un requisito funcional.

## 3. Tabla de prioridades e iteraciones
Se ha realizado una primera tabla con **todos** los Casos de Uso, sus prioridades, su descripción y la iteración en la que se trabajarían.

Sin embargo, estos tres primeros puntos tratan absolutamente todo el proyecto. ***La tarea que queda pendiente es simplificar el trabajo realizado entre todos los miembros del grupo para debatir sobre la Iteración 0.***

## 4. Vincular Visual Paradigm Online
Creamos un proyecto en Visual Paradigm Online e hicimos una retrospectiva en relación a la forma de trabajar con los proyectos en dicho programa en cursos anteriores. Tuvimos una experiencia en ISO1 donde cada cambio, ya fuera importante o irrelevante, provocaba que nos pasáramos constantemente la versión modificada. **Es decir, no teníamos un control adecuado sobre las versiones que producíamos.**

No queríamos repetir lo mismo e investigamos acerca de cómo podemos vincular el Visual Paradigm para poder trabajar a la vez en el proyecto. A continuación, se detalla el proceso que seguimos para ello:
1. Antonio creó un repositorio en Visual Paradigm Online y nos envió una invitación por el correo a todos los miembros del grupo.
2. Desde el correo, cada miembro accede a un enlace para **activar su cuenta de Visual Paradigm Online**.
3. En el mismo correo, aparece un **Workspace ID**. Es importante copiar ese ID para usarlo posteriormente.
4. Abrimos VP, vamos al menú *Help* y pinchamos sobre *Switch workspace*. Elegimos el directorio donde se guardará el repositorio en local.
5. Vamos al menú *Team* y pinchamos sobre *Select Repository*. Elegimos la opción *Existing registered user*.
6. Introducimos el Workspace ID copiado en el paso 3 e introducimos las credenciales del paso 2. VP se reiniciará y habremos completado el proceso.

## 5. Finalizar la reunión recopilando conclusiones constructivas
Expusimos nuestras opiniones acerca del trabajo realizado en el Word compartido y pretendemos tener para la siguiente reunión la correspondiente reducción del problema. Dedicamos gran parte de la reunión a debatir acerca de algunas dudas que surgieron en relación al sistema del servidor y algunos casos de uso. En la posterior clase de laboratorio, conseguimos solucionarlas.

A la hora de vincular el Visual Paradigm, colaboramos entre todos para no perder mucho tiempo en la configuración. Aún así, fue Samuel el que descubrió cómo hacerlo y nos dirigió en el proceso.

---

# Reunión #3 (10/11/2023)
## Planificación de la reunión
1. Juntar las iteraciones por grupos funcionales
2. Simplificar el trabajo de la iteración 0 
3. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
Esta reunión coincidió con la semana de Santa Tecla. Debido al horario de las actividades culturales y al no haber laboratorio, se realizó el jueves en lugar del martes. Además, algunos de los integrantes no pudieron asistir presencialmente al estar en sus respectivos pueblos pero aún así se conectaron de forma telemática. No tuvimos dificultades al llevar a cabo la reunión más allá de la conexión en algún momento puntual.
- Marcelo Chinarro Cabrero (online)
- Daniel Ayuso Del Campo
- Samuel Espejo Gil 
- Noelia Díaz-Alejo Alejo (online)
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Juntar las iteraciones por grupos funcionales
Nuestra aplicación requiere de una herramienta multidispositivo cliente/servidor. Hemos observado que los Casos de Uso (CDU) también tienen que implementarse en el servidor además de trabajarlos en el cliente en cuestión (organizadores, gestores, etc), es decir, los CDU en los diagramas tienen como actores al servidor y al usuario correspondiente. 

Los grupos funcionales agrupan características relacionadas de los sistemas para desarrollarlas en paralelo. Nos permiten incluir varios requisitos en la misma iteración y, así, reducir el número de iteraciones. 

Por ejemplo, la Gestión de Encuestas está relacionada con los organizadores de eventos docentes, informativos y divulgativos. El servidor también se ve involucrado en este CDU, entonces podemos definir una iteración que incluya el CDU de uno de los organizadores de eventos (docentes o informativos/divulgativos) y el CDU del servidor, en lugar de definir dos. Así, agrupamos en grupos funcionales las iteraciones que teníamos.

## 2. Simplificar el trabajo de la iteración 0
En la anterior reunión, los miembros del grupo comenzamos con la iteración 0. De la siguiente imagen, **realizamos los 6 primeros puntos y parte del séptimo**:

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/741837eb-580d-4f0a-ad30-1af9b165bf6b)

Sin embargo, nos salían más de 20 iteraciones ya que planificamos todo el enunciado en su totalidad para otro proyecto que trata el mismo problema (Trabajo Teórico de la asignatura de Ingeniería del Software 2). Decidimos aprovechar esa situación para reducir la carga de trabajo. En este caso, **simulamos ser el equipo de desarrollo que se encarga de desarrollar las 9 primeras iteraciones**. De esta forma, el trabajo queda simplificado y ya podemos seguir trabajando en la iteración 0.

## 3. Finalizar la reunión recopilando conclusiones constructivas
Al terminar, concluimos en que hay que terminar la iteración 0 cuanto antes y, para ello, debemos continuar modificando un [Excel compartido](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/marcelo_chinarro_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B7AE50EF2-BDED-411D-A53E-D985E6989EE7%7D&file=iteraciones_lab.xlsx&action=default&mobileredirect=true) que subimos para planificar la secuencia de iteraciones con los esfuerzos en las disciplinas (RADIT). Pretendemos usar el mismo Excel para el calendario de la planificación.

---
# Reunión #4 (14/11/2023)
## Planificación de la reunión
1. Cuestiones sobre la planificación y el calendario
2. Problemas con las estimaciones de los esfuerzos de las disciplinas
3. Ramificación o Branching
4. Respecto al versionado
5. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil 
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Cuestiones sobre la planificación y el calendario
En el Excel, solo sabíamos qué iteración tratábamos pero no qué CDU. Ahora, **colocaremos la iteración y, al lado, los CDU que trata**. Así, podemos definir mejor los esfuerzos de las disciplinas en cada iteración en función de la complejidad de los CDU que engloban.

Planteamos dos formas para realizar el calendario:
- Indicar el inicio y fin de cada iteración
- **Indicar el inicio y fin de cada disciplina en cada iteración**

Consideramos que la segunda forma es más adecuada si de una planificación se trata. Así sabremos para qué días deben estar acabadas las distintas disciplinas de las iteraciones.

## 2. Problemas con las estimaciones de los esfuerzos de las disciplinas
Empezamos a elaborar el calendario y no tardamos mucho en darnos cuenta de fallos graves en nuestra planificación. Inicialmente, establecimos los esfuerzos de las disciplinas como valores comprendidos entre los siguientes intervalos: 
- Requisitos: [1, 5]
- Análisis: [3, 9]
- Diseño: [5, 50]
- Implementación: [10, 70]
- Pruebas: [1, 10]

**Pero fue una mala decisión**. La fecha límite para finalizar el proyecto es el 29 de diciembre y nosotros pusimos *cifras exageradamente grandes para el tiempo que tenemos*. Teniendo en cuenta que la jornada laboral son 8 horas y a la semana hay 5 días de trabajo, es imposible llegar a tiempo. De hecho, con las estimaciones iniciales nos daría tiempo a realizar una iteración y media de nuestro proyecto.

Realmente, los proyectos reales pueden durar hasta años. En nuestro caso, no podemos establecer cifras que se adecúen a un proyecto real. La conclusión que sacamos es que, al igual que redujimos la complejidad del proyecto en la reunión anterior, **debemos reducir los esfuerzos de las disciplinas.** Si empezamos el 20 de noviembre la primera iteración tendríamos exactamente 6 semanas de trabajo. Ahora, las **horas totales máximas de cada iteración** no deben superar las siguientes cantidades:
- Las 3 iteraciones más prioritarias: [24, 32] -> Como máximo 4 días por iteración
- Las otras 6 iteraciones: [1, 24] -> Como máximo 3 días por iteración

De esta forma, **en la planificación menos optimista llegaríamos justo al 29/12/2023**. En ella, habría 3 iteraciones de 4 días y 6 iteraciones de 3 días. Haciendo cálculos desde el 20/11/2023: *3 x 4 + 6 x 3 = 30* = días de trabajo que nos quedan.

## 3. Ramificación o Branching
Hablamos un poco de Gestión de Configuración. En relación al Branching, creemos que de momento lo mejor es crear las siguientes ramas:
- Master o rama de producción
- Hotfixes para errores urgentes 
- Develop o rama de desarrollo
- Releases o ramas de pre - producción
- Features o ramas de características: *una rama feature por iteración*.

## 4. Respecto al versionado
Hemos pensado en diversas cuestiones respecto al versionado: determinar en la secuencia de iteraciones cuándo vamos a obtener las versiones alpha, beta y final y cómo vamos a ir aumentando sobre todo el minor (Major.Minor.Patch) según realicemos las iteraciones de la planificación.

## 5. Finalizar la reunión recopilando conclusiones constructivas
Fue un error grave lo mencionado acerca de los esfuerzos de las disciplinas en la secuencia de iteraciones, pero supimos identificarlo y ahora sí podemos trabajar en el calendario para tenerlo la semana que viene. Así, podremos estimar los datos globales de la planificación (esfuerzo, coste, duración y fecha final) y concluir la it0.

---
# Reunión #5 (21/11/2023)
## Planificación de la reunión
1. Sobre Maven y JUnit
2. Más sobre Gestión de Configuración
3. Características de calidad tratadas
4. Primeros cambios inesperados en la planificación realizada
5. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Daniel Ayuso Del Campo
- Samuel Espejo Gil 
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

Marcelo Chinarro Cabrero se encontraba enfermo y no pudo asistir a la reunión.

## 1. Sobre Maven y JUnit
Después de haber investigado acerca de Maven y JUnit la semana anterior, sacamos como primer tema las versiones que íbamos a usar de ambas. Aprovechamos para hablar, además, de las versiones de las herramientas que usaremos en el proyecto. Las herramientas usadas y sus versiones se pueden ver en la [página principal de nuestra wiki.](https://github.com/RedBed24/ISO2-2023-B05/wiki)

El versionado de las herramientas nos llevó a reflexionar y a revisar la Gestión de Configuración de nuestro proyecto para definirla en su totalidad.

## 2. Más sobre Gestión de Configuración
Quisimos aclarar en qué momentos obtendríamos cada una de las **releases**: alpha, beta y final. En principio será así:
- *Alpha:* la integración de las versiones de los distintos sistemas excepto el sistema relacionado con los asistentes a eventos, es decir, el sistema en conjunto hasta la it6 incluida.
- *Beta:* la corrección de los defectos de la versión alpha, el cumplimiento de las iteraciones restantes y la integración de los componentes.
- *Final:* el sistema resultante al transcurrir el periodo de garantía.

En la siguiente imagen, se muestra lo que incorpora cada una de las releases: 

![image](https://github.com/RedBed24/ISO2-2023-B05/assets/114737367/095b9029-a74d-42b9-879d-4c3e454fce66)

También hablamos del **versionado**. En esta reunión, tuvimos claro que cada componente evolucionaría de forma diferente según las versiones que se produzcan de dicho componente. Sin embargo, en muchas otras partes como la ramificación no y después de la clase de laboratorio de ese día nos daríamos cuenta a posteriori. Lo que acordamos del versionado en la reunión es *apuntar cómo iría evolucionado la versión minor en cada uno de los sistemas*.

## 3. Características de calidad tratadas
Aprovechamos la reunión para decidir en qué tres características de calidad se centrará nuestro sistema. En principio, estas serán:
- *Adecuación Funcional:* completitud, corrección y persistencia funcional.
- *Mantenibilidad:* modularidad, reusabilidad, analizabilidad y capacidad de ser modificado y de ser probado.
- *Fiabilidad:* madurez, disponibilidad, tolerancia a fallos y capacidad de recuperación.

La documentación acerca de cada una de las características quedará guardada en [la página correspondiente.](https://github.com/RedBed24/ISO2-2023-B05/wiki/Caracter%C3%ADsticas-de-calidad)

## 4. Primeros cambios inesperados en la planificación realizada
En la reunión posterior al laboratorio tuvimos claro que debíamos rehacer la planificación de nuevo. Ismael revisó los proyectos de los diferentes grupos de desarrollo y dio bastante pautas para que reflexionáramos sobre nuestro trabajo.

Las principales son:
- **Diferentes sistemas e identificación de componentes.** Debemos tener claro que **no estamos desarrollando un solo sistema, sino varios**. No anotar en las iteraciones qué casos de uso se desarrollan y de qué sistemas es un grave error porque no tenemos trazabilidad ni control sobre las versiones que generamos de cada uno de los componentes. De hecho, **identificar o proyectar qué componentes habrá** también es una labor importante para planificar.

- **Ramificación. No podemos hacer ramas de características por iteraciones. Lo ideal es hacer una rama por sistema a desarrollar y las ramas de características se abrirán a partir de estas** indicando qué casos de uso tratarán. Si tenemos una rama para la it1, no sabemos qué casos de uso de qué sistemas estaremos trabajando en ese periodo de tiempo, es decir, de nuevo no habrá trazabilidad.

- **Estimaciones optimistas.** En nuestra primera planificación, las iteraciones duraban alrededor de 4 días. Si fuera un proyecto real, es probable que esto fuera nuestro trabajo y nos resultaría más sencillo seguirlo. Sin embargo, **estamos haciendo una simulación y, como estudiantes que somos, no podemos permitirnos cumplir estrictamente una planificación con iteraciones tan rápidas.** De momento, hay dos soluciones: reducir el número de iteraciones o abarcar todas las iteraciones y cumplir con las que se puedan hasta la fecha de entrega. En ambas, las iteraciones durarán una semana.

- **Calendarios mejorables.** Obviamente, **el anterior punto afecta directamente a los calendarios.** Pero, además, **en nuestros calendarios solo indicábamos las iteraciones sin saber de forma visual qué casos de uso tratábamos.** Para ello, teníamos que ir a la wiki y mirar a qué casos de uso corresponden qué iteraciones. Podemos mejorar los calendarios para que de un vistazo se comprendan mejor y no surjan dudas.

- **Dudas sobre Visual Paradigm.** Surgieron problemas a la hora de subir al repositorio de GitHub los archivos .vpp correspondientes, se resolvieron cuestiones sobre los diagramas de casos de uso y se aprendieron otras funcionalidades de Visual Paradigm como generar documentación desde ahí.

## 5. Finalizar la reunión recopilando conclusiones constructivas
Honestamente, nos preocupamos bastante teniendo en cuenta que la entrega de gran parte de la planificación la debíamos "reciclar" para el Trabajo Teórico. Somos conscientes de que quizás no fuimos precavidos con la planificación realizada, pero desconocemos aún cómo hacerlo correctamente.

Por eso, intentaremos no agobiarnos y ser colaborativos aunque el tiempo ya nos esté pisando los talones.

---
# Reunión #6 (28/11/2023)
## Planificación de la reunión
1. Actualización de las ramas y de los archivos de la planificación
2. Versionado en los archivos .vpp
3. Trazabilidad
4. Comentarios acerca de la it1
5. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Actualización de las ramas y de los archivos de la planificación
Después de rehacer la [Planificación](https://github.com/RedBed24/ISO2-2023-B05/wiki/Iteraci%C3%B3n-%230), marcar las [Características de Calidad](https://github.com/RedBed24/ISO2-2023-B05/wiki/Caracter%C3%ADsticas-de-calidad) de nuestro sistema y tratar la [Gestión de Configuración](https://github.com/RedBed24/ISO2-2023-B05/wiki/Gesti%C3%B3n-de-Configuraci%C3%B3n), el primer punto a tratar es **la actualización de las ramas creadas y de los archivos de nuestra planificación**.

Al principio del proyecto, creamos las ramas según las tareas que debíamos realizar como, por ejemplo, *prev/6-análisis-de-requisitos-y-mappeo-de-casos-de-uso*. Con el tiempo nos dimos cuenta de que tampoco podíamos crear ramas por iteración. **Eso no era Gestión de Configuración, sino aspectos temporales.** 

En este punto, hablamos de **eliminar las ramas que sobran** ya que fueron creadas sin conocimiento alguno y no aportan nada, más allá de posibles confusiones.

Respecto a los archivos de la planificación, actualmente se encuentran en estado actualizado los archivos [**"Iteraciones_Lab"**](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/marcelo_chinarro_alu_uclm_es/Documents/Iteraciones_Lab.xlsx?d=w7ae50ef2bded411da53ed985e6989ee7&csf=1&web=1&e=zfmw2A) y [**"Planificación_Lab_Word"**](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/daniel_ayuso2_alu_uclm_es/Documents/Planificaci%C3%B3n_Lab_Word.docx?d=w92b19df77ae645d98a88dd8d02d989a8&csf=1&web=1&e=8xDh1j). Sin embargo, los dos calendarios quedarán obsoletos al haber actualizado la planificación mediante un calendario en Excel llamado [**"Planificación_Lab_Excel"**](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/samuel_espejo_alu_uclm_es/Documents/Planificacion_Lab_Excel.xlsx?d=w945ed3604da84831b0143068f9faf811&csf=1&web=1&e=OLsc4G).

## 2. Versionado en los archivos .vpp
En Gestión de Configuración, hablamos de crear una rama por tipo de cliente y una por servidor de manera que en el proyecto tratamos 5 sistemas (docentes, informativos, gestores, asistentes y servidor). 

Además del repositorio de GitHub, disponemos de un repositorio en Visual Paradigm Online.

El problema que pronto se comentará surgió a partir de las especificaciones de los diagramas VPP. En ellas, podemos indicar para cada diagrama la iteración, la fase, la prioridad... **Y la versión.**

Según nuestra Gestión de Configuración, los sistemas cambian de versión según se trabajan en las iteraciones correspondientes. He aquí el problema. **Si trabajamos con todos los diagramas en conjunto en el repositorio de VPP e indicamos las versiones de los distintos diagramas según son elaborados, no podemos saber a qué sistema corresponden. Solo tenemos una única rama.** ***Por tanto, no estábamos aplicando nuestra propia Gestión de Configuración en los archivos VPP.***

Ahora, se crearán 5 ramas en el repositorio de VPP: **una para cada sistema**. 

Así, por ejemplo, para la *it1* se subirá un archivo denominado ***"SR v.0.1.0.vpp"*** a la rama **server/main** y otro llamado ***"OD v.0.1.0.vpp"*** a la rama **od_asistencia/main**.

La nomenclatura de los archivos será: ***"Sigla que representa el sistema (SR, OD, OI, GE o AE) + Versión del diagrama para ese sistema (v.0.1.0, v.0.2.0, etc)"***

Todo esto estará documentado, además, en la página de [Gestión de Configuración](https://github.com/RedBed24/ISO2-2023-B05/wiki/Gesti%C3%B3n-de-Configuraci%C3%B3n) en el apartado de *Control de Versiones*.

## 3. Trazabilidad
El anterior punto de la reunión se resume en trazabilidad de nuestro proyecto. 

Empezaremos a escribir sobre la página [**Trazabilidad**](https://github.com/RedBed24/ISO2-2023-B05/wiki/Trazabilidad) para indicar en forma de tabla una **trazabilidad completa de cada uno de los sistemas en todas las iteraciones**. Y no solo eso. Esta página es esencial para conocer, además, las **versiones actuales de los archivos de nuestra planificación (Iteraciones, Calendario e It0)** y de los **releases**.

## 4. Comentarios acerca de la it1
Todo lo acontecido en la reunión surgió a partir del trabajo de los miembros que trataron las disciplinas de Requisitos y Análisis. Para el resto de la it1 será necesario tener Eclipse bien configurado junto a Maven y a JUnit. Si no, la implementación y el testing no llegarán a estar acabados en los periodos indicados en la planificación.

## 5. Finalizar la reunión recopilando conclusiones constructivas
**Al rehacer la planificación, olvidamos "cuidar" los repositorios de GitHub y de VPP y se encontraban en un estado desactualizado**. E incluso en el caso del repositorio de VPP, podríamos no habernos dado cuenta de que la Gestión de Configuración que hicimos no la estábamos aplicando, lo que acabaría ocasionando graves errores de trazabilidad en el proyecto en relación a las disciplinas de Requisitos y Análisis.

---
# Reunión #7 (05/12/2023)
## Planificación de la reunión
1. Reuniones más cortas
2. Fallos de implementación en testing
3. Gestión de componentes del sistema
4. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Reuniones más cortas
En primer lugar, discutimos si deberíamos tener reuniones más cortas ya que lo único que hablamos gira en torno al trabajo de cada iteración y, en la wiki, se documenta en la página correspondiente a la iteración.

Desde la primera reunión, llevábamos a cabo reuniones de aproximadamente 45 minutos más la reunión posterior a la sesión del laboratorio, que solían ser 15 minutos. Considerábamos que era lo que debíamos hacer para enterarnos de los objetivos del proyecto, de la gestión de configuración, de la gestión de las herramientas, del trabajo de cada uno, de la planificación... No sabíamos cómo abordar tanto sabiendo tan poco y esas reuniones tan largas creemos que han merecido la pena a la larga.

Por tanto, se llevarán a cabo **reuniones más cortas** a partir de ahora.

## 2. Fallos de implementación en testing
En la it1, hubo algún fallo de implementación que fue solventado en la etapa de testing.

**Nuestra duda es si deberían ser los de testing los que solucionen los fallos de los de implementación**. Pensamos que quizás se deberían comunicar los fallos a los de implementación y que sean ellos los que lo solucionen. Sin embargo, en el caso de que se localicen varios fallos de seguido la planificación se vería afectada y surgirían retrasos.

En esta ocasión, eran fallos minuciosos que no merecía la pena comunicar a los de implementación para que los solucionaran ya que eran fallos de algún símbolo intercambiado, la eliminación de comentarios que indicaban donde debíamos hacer el testing, etc.

No obstante, los de testing preguntaron a los de implementación para verificar si algunos aspectos eran fallos o no y se tomaron la libertad de cambiarlos por esta vez. 

## 3. Gestión de componentes del sistema

En la clase del laboratorio se realizaron algunas preguntas respecto a los diferentes diagramas y otros temas de diseño e implementación.
Nos dimos cuenta que cumplíamos con ciertos aspectos, como el tener los diferentes sistemas en diferentes diagramas, pero otros factores como la reutilización de clases, uso de interfaces y excepciones no lo llevábamos a cabo.
Por ello, se planteó reestructurar el repositorio del Visual Paradigm de tal forma que tuviésemos unas clases comunes, en concreto, los eventos.
Esto también se quería hacer en implementación, de tal forma que sólo tuviesemos un archivo de código fuente para cada clase.

En un principio, no sabíamos cómo llevar a cabo esto, y se planteó que lo mejor sería que el código estuviera en el servidor y luego los otros sistemas lo usasen.
Tampoco sabíamos cómo hacer esto, por lo que preguntamos a Ismael y nos dijo cómo hacerlo:

1. En el VP, tendríamos que juntar las ramas para que se tuviesen en común los elementos de los eventos.
2. Tendríamos que crear un nuevo proyecto maven para el código que quisiéramos reutilizar y añadirlo como dependencia en los proyectos que requieran de este.
3. No tenemos porqué solucionar lo que ya hemos hecho, podemos suponer y obviar estos cambios y seguir con el proyecto como si estuvieran hechos.

Con estas nociones, intentamos llevarlo a cabo:

En el repositorio del Visual Paradigm, en la rama del laboratorio, a partir de la cual salen el resto de ramas para cada sistema, se creó un nuevo diagrama de clases que contenía los diferentes eventos que en un principio se podrían considerar.
Además, había una serie de enums y excepciones.
Se intentó llevar estos cambios como prueba a la rama del servidor, pero ello nos obligó a hacer algún commit y merge que parecía que cambiaba otros aspectos de otros diagramas relacionados.
Se decidió no hacerlo en otras ramas por miedo a modificar demasiado, además de que actualmente no era necesario allí ya que esos sistemas no se habrían trabajado.

Una vez creado el diagrama de clases de eventos, se generó el código de este y se creó una [nueva rama](https://github.com/RedBed24/ISO2-2023-B05/tree/eventos/main) en el repositorio de GH para el desarrollo de estas.
Luego, se intentó añadir este proyecto como dependencia en el servidor para comprobar si lo que habíamos hecho era correcto.
No éramos capaces de resolver la dependencia puesto que no habíamos especificado un repositorio en el proyecto de los eventos.
Esto lo descubriríamos mas tarde, y para un futuro, decidimos copiar el .jar generado de los eventos y ponerlo en el classpath.

## 4. Finalizar la reunión recopilando conclusiones constructivas
La reunión no sirvió para abarcar tanto aspectos generales como el tema de la duración de las reuniones y otros más concretos como los fallos de implementación en testing.

Lo más importante fue lo hablado acerca de la gestión de los componentes de nuestro sistema.

---
# Reunión #8 (12/12/2023)
## Planificación de la reunión
1. Commits con versiones
2. Sobre Maven
3. Sobre releases
4. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Commits con versiones
En nuestras primeras iteraciones, los commits no tenían nombres que permitiesen identificar a qué versión del sistema pertenecen. Es decir, en los commits no había nombres representativos y, por tanto, no hay gestión de configuración en relación a los commits que se realizan.

Para solventar los errores arrastrados de los commits hechos, hemos decidido usar **tags** para indicar los puntos en los que termina el trabajo de un sistema durante una iteración. Estos puntos serán **cada uno de los commits que indican la realización de un merge con la rama main del sistema correspondiente** e indicarán la versión lograda del sistema.

Además, se documentará en [**Gestión de Configuración**](https://github.com/RedBed24/ISO2-2023-B05/wiki/Gesti%C3%B3n-de-Configuraci%C3%B3n), en el apartado de **Gestión de Cambios**, la ***nomenclatura de los commits*** a partir de ahora.

## 2. Sobre Maven
En primer lugar, nos dimos cuenta de un despiste: **no teníamos modelo de empaquetado en el pom (jar).**

Luego, observamos que, en la rama del servidor, teníamos un paquete para el código correspondiente a cada uno de los cuatro clientes. Planteamos hacer **un módulo Maven por cada uno de los clientes dentro de la misma rama**.

## 3. Sobre releases
No hay releases que involucren todos los sistemas juntos. 

Habrá releases alpha, beta y final **por cada uno de los sistemas**.

## 4. Finalizar la reunión recopilando conclusiones constructivas
Aunque parezca escasa la documentación de esta reunión, mediante la supervisión de nuestro trabajo pudimos entender que no vamos mal, sino que nos faltan cosas importantes. 

Se nos mencionó que, para entregar el proyecto, debíamos tener al menos 4 iteraciones hechas. Sí es cierto que sentimos algo de preocupación por entregar el proyecto, ya que justo el día de la entrega acabaríamos las pruebas de la it4 y tendríamos que hacer diversas tareas antes de entregarlo. En un principio, entendimos que el 29/12/2023 era la entrega. Sin embargo, nos vemos capaz de llegar al 22/12/2023.

---
# Reunión #9 (19/12/2023)
## Planificación de la reunión
1. Releases
2. Repositorios de Testing
3. Apartado de autoevaluación
4. Último punto sobre Gestión de Configuración
5. Finalizar la reunión recopilando conclusiones constructivas
  
## Asistencia
- Marcelo Chinarro Cabrero
- Daniel Ayuso Del Campo
- Samuel Espejo Gil
- Noelia Díaz-Alejo Alejo
- Antonio Campallo Gómez
- Francisco Javier Luna Ortiz

## 1. Releases
Nos dimos cuenta hablando en el laboratorio de que tenemos que hacer una release alpha, beta y final **por sistema**.

De hecho, apuntamos en un principio cuándo se harían las releases pero algunos sistemas ni siquiera estaban suficientemente desarrollados como para lanzarlas. Algunos estaban incluso sin nada porque no llegamos a las iteraciones a partir de las que se trabajaban.

## 2. Repositorios de Testing
Hablamos de la gestión de las **implementaciones** y las **pruebas** para los repositorios de Testing y la planificación hasta el día de la entrega.

## 3. Apartado de autoevaluación
Recopilamos ideas en conjunto para documentar la **opinión grupal** y esbozar algunas opiniones individuales sueltas. 

## 4. Último punto sobre Gestión de Configuración
Ver NOTA de [Gestión de Configuración](https://github.com/RedBed24/ISO2-2023-B05/wiki/Gesti%C3%B3n-de-Configuraci%C3%B3n) (Ramificación).

## 5. Finalizar la reunión recopilando conclusiones constructivas
Acabamos de concretar los puntos claves a tratar para llegar al día de la entrega. Sabemos que tendríamos que trabajar duro hasta el último día y concluimos con el apartado de autoevaluación exponiendo nuestras opiniones y experiencias.


