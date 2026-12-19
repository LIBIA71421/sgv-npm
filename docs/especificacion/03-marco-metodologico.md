# **MARCO METODOLÓGICO**

## ***Adaptación de la metodología XP al proyecto***

Con base en los conceptos de la sección 2.2, el desarrollo del sistema se organiza con la Programación Extrema (XP) \[66\], adaptada a un proyecto de grado realizado por una única desarrolladora. Se eligió XP por dos razones. Primero, los componentes del sistema dependen unos de otros en un orden definido: la priorización necesita el grafo que construye la CLI, el modelo de optimización necesita los hallazgos priorizados y la aplicación web presenta los resultados de todos ellos. Segundo, la correlación de versiones, la priorización y la optimización son funciones cuyo resultado correcto puede definirse de antemano con casos de prueba, lo que favorece la práctica de escribir las pruebas antes del código.

Se descartó Scrum (sección 2.2.1) porque sus responsabilidades y eventos están definidos para un equipo, normalmente de diez personas o menos, con un dueño de producto, un Scrum Master y desarrolladores \[67\]. XP, en cambio, se centra en prácticas técnicas que una sola desarrolladora puede aplicar. Las prácticas de XP que requieren un equipo, como la programación en parejas, no se aplican en el proyecto (Tabla 8).

**Roles adaptados**

XP distribuye las responsabilidades del proyecto entre los roles de cliente, programador, encargado de pruebas, encargado del seguimiento y entrenador \[66\]. En el proyecto se asignan de la siguiente manera:

- **Cliente:** lo asume el tutor del proyecto, que representa las necesidades de los desarrolladores de proyectos JavaScript y Node.js que utilizarían el sistema. Revisa las historias de usuario, valida los criterios de aceptación y aprueba el incremento al cierre de cada iteración.

- **Programadora y encargada de pruebas:** los asume la autora del proyecto, que diseña la arquitectura, programa la CLI, el servicio central y la aplicación web, y escribe y ejecuta las pruebas.

- **Seguimiento y entrenador:** el seguimiento se realiza con el tablero de tareas y con las revisiones de avance de la asignatura de Taller de Grado. La orientación metodológica la proporcionan el tutor y el docente de la asignatura.

**Herramientas de gestión y control**

- **Repositorio en GitHub:** contiene en un único repositorio la CLI, el servicio central, la aplicación web y el paquete de tipos compartidos. Cada confirmación de cambios (*commit*) indica el identificador de la historia de usuario en la que se trabajó.

- **Tablero en GitHub Projects:** organiza las historias de usuario y las tareas en cuatro columnas: Pendiente, En desarrollo, En pruebas y Terminado. Cada tarjeta corresponde a una historia o tarea, lleva la etiqueta del objetivo específico al que pertenece (OE1 a OE6) y está vinculada a los cambios del repositorio que la implementan \[82\].

- **GitHub Actions:** ejecuta automáticamente la compilación y las pruebas cada vez que se envían cambios al repositorio, lo que implementa la práctica de integración continua \[83\].

**Historias de usuario y definición de terminado**

Los requisitos se expresan como historias de usuario con la forma "Como (rol), quiero (funcionalidad) para (beneficio)" \[84\], y cada una tiene criterios de aceptación derivados de los alcances del proyecto. Los objetivos específicos 1 y 6 no se expresan como historias, sino como tareas de ingeniería, porque producen la arquitectura y la evaluación del sistema, que no son funcionalidades utilizadas directamente por el usuario. Una historia se considera terminada cuando cumple tres condiciones:

- Cumple sus criterios de aceptación.

- Sus pruebas se ejecutan sin errores en la integración continua.

- Fue revisada por el tutor al cierre de la iteración.

**Prácticas aplicadas**

Como el proyecto es desarrollado por una sola persona, no todas las prácticas de XP se aplican de forma literal. La Tabla 8 indica cuáles se aplican directamente, cuáles se adaptan y cuáles no aplican.

**Tabla 8:** Aplicación de las prácticas de XP en el proyecto

|  |  |  |
|:--:|:--:|:--:|
| **Práctica de XP** | **Estado** | **Aplicación en el proyecto** |
| Participación real del cliente | Adaptada | El tutor revisa y aprueba el incremento al cierre de cada iteración, en lugar de participar de forma diaria. |
| Historias de usuario | Aplicada | Los requisitos de los objetivos específicos 2 a 5 se registran como historias con criterios de aceptación en GitHub Projects. |
| Ciclo semanal | Aplicada | Cada semana se seleccionan las historias por trabajar y se revisa el avance de la semana anterior. |
| Ciclo trimestral | Adaptada | Se reemplaza por la planificación de iteraciones de la sección 3.2, alineada con los hitos de avance del proyecto de grado. |
| Holgura | Adaptada | Cada iteración reserva tiempo para atender las observaciones de las revisiones de avance. |
| Programación con pruebas primero | Aplicada | Las pruebas de la evaluación de rangos, la prioridad P(h) y las restricciones del modelo de optimización se escriben antes del código que las implementa. |
| Integración continua | Aplicada | GitHub Actions compila el código y ejecuta las pruebas con cada envío de cambios al repositorio. |
| Compilación en diez minutos | Aplicada | La compilación y las pruebas automáticas se mantienen dentro de diez minutos para obtener retroalimentación rápida. |
| Diseño incremental | Aplicada | La arquitectura se define en la iteración 1 y se refina en las siguientes; al cerrar cada iteración se refactoriza el código. |
| Base de código única | Aplicada | Los tres componentes y el paquete de tipos compartidos se mantienen en un solo repositorio. |
| Espacio de trabajo informativo | Adaptada | El tablero de GitHub Projects muestra el estado de cada historia y es accesible para el tutor. |
| Despliegue incremental | Adaptada | Cada incremento se despliega en el entorno definido con Docker Compose, no en un entorno de producción. |
| Programación en parejas | No aplica | El proyecto es desarrollado por una única persona. |
| Sentarse juntos y equipo completo | No aplica | No existe un equipo de desarrollo que comparta un espacio de trabajo. |
| Código compartido | No aplica | Existe una única responsable de todo el código fuente. |

Fuente: Elaboración propia en base a \[66\] 2026

## ***Planificación del desarrollo***

XP planifica el trabajo en entregas y, dentro de ellas, en ciclos cortos en los que se implementan las historias de mayor prioridad para el cliente \[66\]. En el proyecto, cada iteración corresponde a un objetivo específico y entrega un incremento verificable. El orden de las iteraciones sigue las dependencias entre componentes: la arquitectura se define antes de construir cualquier componente; el grafo de dependencias es necesario para la correlación y la priorización; los hallazgos priorizados son necesarios para el modelo de optimización; la aplicación web presenta los resultados de los componentes anteriores; y la evaluación requiere el sistema integrado.

A cada objetivo específico se le asignó un peso según su complejidad técnica:

**Tabla 9:** Peso según complejidad técnica

|                                           |          |
|:-----------------------------------------:|:--------:|
|          **Objetivo específico**          | **Peso** |
| Arquitectura del sistema integrado (OE1)  |   10 %   |
|   Identificación de dependencias (OE2)    |   15 %   |
| Detección y priorización contextual (OE3) |   25 %   |
|   Optimización de actualizaciones (OE4)   |   25 %   |
|    Seguimiento de la remediación (OE5)    |   15 %   |
|  Evaluación del sistema integrado (OE6)   |   10 %   |

Fuente: Elaboración propia 2026

Las tres primeras iteraciones duran una semana cada una, es decir, un ciclo semanal de XP. Se concentran en el periodo previo a los hitos de avance del 25 % y del 50 %.

En el hito del 25 %, fijado para el 4 de diciembre de 2026, se presentan los Capítulos 1, 2 y 3 y la iteración 1 concluida, con la arquitectura del sistema documentada en la sección 4.1. A esa fecha, la iteración 2 queda en ejecución.

En el hito del 50 %, fijado para el 17 de diciembre de 2026, se presentan concluidas las iteraciones 2 y 3. Con ellas, el sistema alcanza el 50 % del peso técnico, ya que comprende la arquitectura, la herramienta CLI con el grafo de dependencias y la priorización contextual.

La Tabla 10 presenta la planificación de las iteraciones.

**Tabla 10:** Planificación de iteraciones

|  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|
| **Iteración** | **Periodo** | **Objetivo específico** | **Peso** | **Entregable principal** |
| 1 | 30 nov. – 4 dic. 2026 | OE1. Diseñar la arquitectura del sistema integrado | 10 % | Arquitectura del sistema (sección 4.1): atributos de calidad, arquitectura de despliegue, estructura interna y comunicación, modelo de datos, diagramas C4 y repositorio inicial con integración continua |
| 2 | 5 dic. – 10 dic. 2026 | OE2. Desarrollar la identificación de dependencias directas y transitivas. | 15 % | CLI que lee package.json y package-lock.json, construye el grafo, calcula rutas y profundidad, genera advertencias sobre el *lockfile* y envía el análisis al servicio central |
| 3 | 11 dic. – 17 dic. 2026 | OE3. Desarrollar la detección y priorización contextual de vulnerabilidades. | 25 % | Adaptadores de GitHub Advisory Database, OSV, NVD, EPSS y KEV; correlación por alias y rangos; cálculo de la prioridad P(h); clasificación de resultados no concluyentes |
| 4 | 18 dic. 2026 – 10 ene. 2027 | OE4. Desarrollar la optimización de actualizaciones. | 25 % | Obtención de versiones candidatas del registro de npm, construcción del modelo de programación lineal entera, resolución con HiGHS y presentación del conjunto de actualizaciones seleccionado |
| 5 | 11 ene. – 24 ene. 2027 | OE5. Desarrollar el seguimiento de la remediación de vulnerabilidades. | 15 % | Gestión de proyectos, historial de análisis, visualización del grafo, estados de remediación, comparación entre análisis, plazos objetivo y reportes |
| 6 | 25 ene. – 7 feb. 2027 | OE6. Evaluar el sistema integrado | 10 % | Proyectos de prueba con listas de referencia, ejecución comparativa con npm audit y OWASP Dependency-Check, cálculo de precisión, exhaustividad y F1, y comparación con npm audit fix |

Fuente: Elaboración propia 2026

Las historias de usuario iniciales de las iteraciones 2 a 5 se presentan en la Tabla 11. Durante el desarrollo, el tutor puede agregar, dividir o cambiar la prioridad de las historias, y estos cambios se registran en el tablero.

**Tabla 11:** Historias de usuario iniciales

|  |  |  |
|:--:|:--:|:--:|
| **Código** | **Iteración** | **Historia de usuario** |
| HU-01 | 2 | Como desarrollador, quiero ejecutar un análisis desde el directorio de mi proyecto para obtener el inventario de dependencias directas y transitivas con sus versiones resueltas. |
| HU-02 | 2 | Como desarrollador, quiero ver las rutas por las que se incorpora cada paquete para saber qué dependencia directa debo actualizar. |
| HU-03 | 2 | Como desarrollador, quiero recibir una advertencia cuando package-lock.json falte, esté dañado o no corresponda a package.json para conocer las limitaciones del análisis. |
| HU-04 | 2 | Como desarrollador, quiero enviar los resultados del análisis al servicio central sin transmitir el código fuente para conservar el historial del proyecto. |
| HU-05 | 3 | Como desarrollador, quiero que cada hallazgo indique la fuente del aviso y si fue revisado para evaluar su confiabilidad. |
| HU-06 | 3 | Como desarrollador, quiero ver los hallazgos ordenados por una prioridad que considere CVSS, EPSS, KEV y la posición de la dependencia en el grafo para atender primero los de mayor riesgo. |
| HU-07 | 3 | Como desarrollador, quiero que los resultados sin correspondencia suficiente se marquen como no concluyentes para revisarlos manualmente en lugar de darlos por confirmados. |
| HU-08 | 4 | Como desarrollador, quiero obtener el conjunto de actualizaciones de menor costo entre las versiones candidatas de cada paquete para corregir las vulnerabilidades sin cambios innecesarios. |
| HU-09 | 4 | Como desarrollador, quiero ver cuántas vulnerabilidades corrige el conjunto seleccionado, cuántos cambios de versión mayor implica y cuántos paquetes modifica para decidir si lo aplico. |
| HU-10 | 5 | Como responsable de un proyecto, quiero registrar el estado de remediación de cada hallazgo para hacer seguimiento a su corrección. |
| HU-11 | 5 | Como responsable de un proyecto, quiero comparar un análisis con el anterior para identificar las vulnerabilidades corregidas, las que persisten y las nuevas. |
| HU-12 | 5 | Como responsable de un proyecto, quiero visualizar el grafo de dependencias con los paquetes vulnerables resaltados para entender cómo se incorporan. |
| HU-13 | 5 | Como responsable de un proyecto, quiero establecer plazos objetivo y generar reportes para dar seguimiento a los hallazgos pendientes. |

Fuente: Elaboración propia 2026

Al cierre de cada iteración, el incremento se revisa con el tutor, se registran sus observaciones como nuevas tareas en el tablero y se documenta la sección correspondiente del Capítulo 4.
