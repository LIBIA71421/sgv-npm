## **Desarrollo de la optimización de actualizaciones** 

En esta sección se documenta la iteración 4, que corresponde al objetivo específico 4. Se presentan las historias de usuario y los casos de uso (4.4.1), la construcción de las versiones candidatas y de las restricciones de compatibilidad (4.4.2), la formulación del modelo y su implementación (4.4.3), la comparación con un criterio fijo (4.4.4) y las pruebas de la iteración (4.4.5).

### ***Historias de usuario y casos de uso***

La iteración 4 implementa las historias HU-08 y HU-09 de la Tabla 11. La Tabla 30 presenta sus criterios de aceptación.

**Tabla 30:** Criterios de aceptación de las historias de la iteración 4

|  |  |  |
|:--:|:--:|:--:|
| **Código** | **Historia** | **Criterios de aceptación** |
| HU-08 | Obtener el conjunto de actualizaciones de menor costo entre las versiones candidatas | La propuesta considera los hallazgos confirmados del análisis y los paquetes que los incorporan. Cada versión seleccionada satisface los rangos que declaran las versiones seleccionadas de los paquetes que dependen de ella. Si ninguna actualización reduce el costo, la propuesta conserva las versiones actuales. El resultado indica si el resolvedor demostró que la solución es óptima dentro de las versiones candidatas. |
| HU-09 | Conocer el efecto del conjunto seleccionado antes de aplicarlo | Por cada paquete modificado se muestran la versión actual, la seleccionada, el tipo de cambio y la acción que debe realizar el desarrollador. Se informan los hallazgos corregidos y los restantes, los cambios incompatibles en dependencias directas, los paquetes modificados y el riesgo residual antes y después. El sistema no modifica package.json ni package-lock.json. |

Fuente: Elaboración propia

La Tabla 31 resume los casos de uso de la iteración. La propuesta se calcula durante el procesamiento de cada análisis (sección 4.2.5), después de la priorización.

**Tabla 31:** Casos de uso del modelo de optimización

|  |  |  |
|:--:|:--:|:--:|
| **Actor** | **Caso de uso** | **Comando o ruta** |
| Servicio central | Obtener las versiones publicadas de los paquetes y sus dependencias declaradas | Procesamiento del análisis |
| Servicio central | Construir y resolver el modelo de optimización | Procesamiento del análisis |
| Desarrollador | Consultar la propuesta de actualización de un análisis | sgv analizar y sgv resultado \<identificador\> --propuesta; GET /api/v1/analisis/{id}/propuesta |
| Desarrollador | Recalcular la propuesta con otros pesos | sgv resultado \<identificador\> --propuesta --pesos \<α,β,γ\>; POST /api/v1/analisis/{id}/propuestas |

Fuente: Elaboración propia

La Figura 17 representa los casos de uso de la Tabla 31. El cálculo de la propuesta, que se inicia cuando la herramienta CLI envía un análisis, se descompone en los casos que incluye, y el registro público de npm aparece como actor secundario.

**Figura 17:** Diagrama de casos de uso del modelo de optimización

Fuente: Elaboración propia

### ***Versiones candidatas y restricciones de compatibilidad***

**Paquetes considerados.** El conjunto P está formado por los vértices del grafo (sección 4.2.4) que tienen al menos un hallazgo confirmado y por los que se encuentran en alguna ruta entre una dependencia directa y uno de esos vértices, es decir, los paquetes que los incorporan. Se obtiene con el mismo recorrido inverso que identifica las dependencias directas responsables. Cada elemento de P es un paquete en su versión instalada; si un paquete está instalado en dos versiones, cada una es un elemento distinto, porque npm puede mantener ambas en el árbol. Los hallazgos no concluyentes no forman parte del modelo.

**Versiones publicadas.** Para cada paquete de P se consulta el registro público de npm, que devuelve en un solo documento las versiones publicadas con sus dependencias declaradas y la indicación de las versiones obsoletas \[85\]. La consulta solicita el formato abreviado del documento, que contiene solo la información necesaria para instalar. Las respuestas se almacenan en la caché de consultas con su fecha, igual que las de las fuentes de avisos (sección 4.3.3), de modo que un análisis puede reprocesarse con la misma fecha de corte.

**Clases de compatibilidad.** Una versión pertenece a la clase de compatibilidad de otra cuando satisface el rango con acento circunflejo de esa versión, es decir, ^1.2.0 para la versión 1.2.0 \[51\]. Para las versiones 1.0.0 y posteriores, la clase reúne las versiones con el mismo número mayor; para las versiones 0.x, reúne las que tienen el mismo número menor, porque el versionado semántico no garantiza compatibilidad antes de la versión 1.0.0 \[34\].

**Versiones candidatas.** El conjunto V(p) de cada paquete se construye con las reglas de la Tabla 32. Las reglas distinguen las dependencias directas, cuya versión decide el desarrollador en package.json, de las transitivas, cuya versión depende del rango que declara el paquete que las incorpora. Para una dependencia transitiva, npm conserva la versión instalada mientras satisface el rango declarado por su paquete padre, y el comando npm update la lleva a la versión más alta publicada que satisface ese rango \[93\].

**Tabla 32:** Reglas para construir las versiones candidatas

|  |  |  |
|:--:|:--:|:--:|
| **Tipo de paquete** | **Versiones candidatas** | **Exclusiones** |
| Dependencia directa | La versión actual; y, en la clase de compatibilidad actual y en las dos clases siguientes, la versión más baja que reduce el riesgo del paquete o de los que incorpora, y la versión más alta de la clase | Versiones anteriores a la actual, preliminares y obsoletas; máximo siete candidatas |
| Dependencia transitiva | La versión actual y, por cada versión candidata de cada paquete padre, la versión más alta que satisface el rango que esa versión declara | Versiones preliminares y obsoletas |
| Opción de eliminación | Se agrega a una dependencia transitiva cuando alguna versión candidata de un paquete padre ya no la declara | No se agrega a las dependencias directas |

Fuente: Elaboración propia en base a \[34, 51, 85, 93\]

En las dependencias circulares, las candidatas se generan siguiendo el orden del recorrido en anchura desde la raíz, y las restricciones de compatibilidad se aplican a todas las aristas.

**Riesgo de cada candidata.** Como los avisos se consultaron por nombre de paquete (sección 4.3.3), se dispone de todos los avisos que afectan a cualquier versión del paquete. Cada versión candidata se evalúa con la correlación de la sección 4.3.4, y su riesgo es la suma de las prioridades P(h) de los hallazgos confirmados que la afectan, calculadas con los mismos factores de la sección 4.3.5. Así, el modelo también detecta las candidatas que introducen una vulnerabilidad que la versión actual no tiene.

**Restricciones de compatibilidad.** Para cada arista del grafo entre dos paquetes de P, cada versión candidata u del paquete padre q que declara al paquete p con un rango r es incompatible con toda versión v de p que no satisface r, incluida la opción de eliminación. Cada pareja incompatible se evalúa con semver, con la misma opción includePrerelease de la correlación (sección 4.3.4). Si una arista del *lockfile* actual ya es inválida (ADV-04 o ADV-06), su restricción se omite y se informa, para que la combinación actual de versiones siga siendo una solución posible.

El modelo no evalúa las dependencias que una versión candidata agrega fuera del conjunto P. Esas dependencias se analizan cuando el desarrollador aplica la propuesta y ejecuta un nuevo análisis.

### ***Formulación e implementación del modelo***

**Formulación.** El modelo es un problema de programación lineal entera binaria (sección 2.8.1) que combina tres criterios mediante una suma ponderada (sección 2.8.2). Sus elementos son los siguientes:

- **P:** conjunto de paquetes considerados (sección 4.4.2).

- **V(p):** conjunto de versiones candidatas del paquete p, que incluye la versión actual y, cuando corresponde, la opción de eliminación, representada como ⊥.

- **x(p,v):** variable binaria que vale 1 si se selecciona la versión v del paquete p.

El modelo se formula así:

$`Minimizar\ Z\  = \ \Sigma ₚ\ \Sigma ᵥ\ (\ \alpha\  \cdot \ R(p,v)\  + \ \beta\  \cdot \ M(p,v)\  + \ \gamma\  \cdot \ C(p,v)\ )\  \cdot \ x(p,v)`$

sujeto a:

- Σᵥ x(p,v) = 1, para cada paquete p de P.

- x(q,u) + x(p,v) ≤ 1, para cada arista de q a p y cada par en que la versión u de q declara a p con un rango que no admite la versión v, incluida v = ⊥.

- Σ x(q,u) + x(p,⊥) ≥ 1, para cada paquete p que no es dependencia directa, donde la suma recorre las versiones u de los paquetes padre de p que declaran a p. Si V(p) no incluye ⊥, el término x(p,⊥) se omite.

- x(p,v) ∈ {0, 1}.

La restricción 1 exige que se seleccione exactamente una opción por paquete. La restricción 2 impide seleccionar a la vez dos versiones incompatibles según los rangos declarados. La restricción 3 relaciona la presencia de un paquete transitivo con sus padres: si ninguna versión seleccionada de sus padres lo declara, el paquete debe eliminarse, y si alguna lo declara, no puede eliminarse. La Tabla 33 define los criterios de la función objetivo.

**Tabla 33:** Criterios de costo del modelo de optimización

|  |  |  |
|:--:|:--:|:--:|
| **Criterio** | **Símbolo** | **Definición** |
| Riesgo residual | R(p,v) | Suma de las prioridades P(h) de los hallazgos confirmados que afectan a la versión v del paquete p; vale 0 para la opción de eliminación |
| Cambio incompatible | M(p,v) | 1 si p es dependencia directa y v no pertenece a la clase de compatibilidad de la versión actual; 0 en otro caso |
| Paquete modificado | C(p,v) | 1 si v es distinta de la versión actual, incluida la eliminación; 0 si se conserva la versión actual |

Fuente: Elaboración propia en base a \[34, 51, 79\]

El criterio M(p,v) se aplica solo a las dependencias directas, porque son las que el código del proyecto utiliza directamente y en las que un cambio de versión mayor puede introducir incompatibilidades \[34\]. El cambio de versión de una dependencia transitiva lo exige el rango que declara la versión seleccionada de su paquete padre, que es compatible con ella por construcción. El criterio responde a que una parte de las vulnerabilidades puede corregirse sin salir de la versión mayor declarada \[11\].

**Pesos.** La Tabla 34 presenta los pesos utilizados. Como R(p,v) se expresa en la misma escala que las prioridades P(h), los pesos se interpretan en relación con los niveles de la Tabla 26:

- Con α = 1, el riesgo residual se mide directamente como suma de prioridades.

- Con γ = 0,05, modificar un paquete se justifica cuando elimina hallazgos cuya prioridad suma más de 0,05, lo que ocurre con prácticamente cualquier hallazgo. Entre dos opciones con el mismo riesgo residual, se prefiere la que modifica menos paquetes.

- Con β = 0,30, un cambio incompatible en una dependencia directa cuesta 0,35 junto con su modificación. Se justifica cuando elimina hallazgos cuya prioridad suma más de 0,35, como cualquier hallazgo de nivel Alta (desde 0,36) o Crítica; no se justifica para un solo hallazgo de nivel Baja (menos de 0,27).

Para que la solución no dependa del orden en que el resolvedor explora las alternativas, las candidatas distintas de la versión actual que no son la versión más alta de su clase reciben un costo adicional ε de 0,001, menor que cualquier otro término. Así, entre dos candidatas de una misma clase con el mismo riesgo residual, se selecciona la más alta. Conforme a los límites (sección 1.5), estos valores se definen para las pruebas y no se calibran con datos de proyectos en producción.

**Tabla 34:** Pesos del modelo de optimización

|          |                                              |           |
|:--------:|:--------------------------------------------:|:---------:|
| **Peso** |                 **Criterio**                 | **Valor** |
|    α     |               Riesgo residual                |   1,00    |
|    β     |             Cambio incompatible              |   0,30    |
|    γ     |              Paquete modificado              |   0,05    |
|    ε     | Desempate entre versiones de una misma clase |   0,001   |

Fuente: Elaboración propia

**Ejemplo ilustrativo.** Sea una dependencia directa a, instalada en la versión 1.2.0, que incorpora a v en la versión 2.1.0. La versión 2.1.0 de v está afectada por dos vulnerabilidades: H1, corregida en 2.1.5, y H2, corregida en 3.0.0. Las versiones candidatas de a son 1.2.0, que declara v ^2.1.0; 1.4.0, la más alta de la clase 1.x, que declara v ^2.1.5; y 2.0.0, que declara v ^3.0.0. Las de v son 2.1.0, 2.1.5 y 3.0.0. Todas las candidatas distintas de la versión actual son las más altas de su clase, por lo que ninguna recibe el costo ε. El modelo tiene seis variables y ocho restricciones. La Tabla 35 presenta el costo de cada combinación posible en dos escenarios: en el primero, H1 tiene prioridad 0,42 y H2, 0,30; en el segundo, H2 tiene prioridad 0,45. Los valores se definieron para explicar el cálculo y no se tomaron de avisos reales.

**Tabla 35:** Costo de las combinaciones del ejemplo ilustrativo

|  |  |  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Opción** | **Versión de a** | **Versión de v** | **Cambio incompatible** | **Paquetes modificados** | **Z, escenario 1** | **Z, escenario 2** |
| O0 | 1.2.0 | 2.1.0 | No | 0 | 0,72 | 0,87 |
| O1 | 1.2.0 | 2.1.5 | No | 1 | **0,35** | 0,50 |
| O2 | 1.4.0 | 2.1.5 | No | 2 | 0,40 | 0,55 |
| O3 | 2.0.0 | 3.0.0 | Sí | 2 | 0,40 | **0,40** |

Fuente: Elaboración propia

En el escenario 1, el modelo selecciona O1: actualizar v dentro del rango que ya declara a, sin cambios incompatibles, aunque H2 permanezca. En el escenario 2, la prioridad de H2 supera el costo de un cambio incompatible y el modelo selecciona O3. Si la versión 2.0.0 de a no declarara a v, la opción de eliminación de v reemplazaría a 3.0.0 con el mismo costo, y el modelo indicaría que v deja de formar parte del árbol.

**Implementación.** El modelo se implementa en el módulo de optimización del servicio central (sección 4.1.3) y sigue la secuencia de la Figura 18:

- Obtener el conjunto P a partir del grafo y de los hallazgos confirmados del análisis.

- Consultar el registro de npm y construir las versiones candidatas (Tabla 32).

- Calcular R, M y C para cada candidata, y las parejas incompatibles.

- Escribir el modelo en el formato LP de CPLEX, en el que las variables x(p,v) se declaran como binarias, y resolverlo con highs-js \[49\].

- Verificar la solución de forma independiente, comprobando con semver cada arista y la regla de presencia. Si alguna no se cumple, la propuesta se registra con estado de error de verificación y sin acciones sugeridas.

- Traducir la solución en acciones y registrar la propuesta.

**Figura 18:** Diagrama de actividades de la construcción y resolución del modelo

Fuente: Elaboración propia

El resolvedor se ejecuta en un hilo de trabajo de Node.js, separado del proceso que atiende las solicitudes. Así, la resolución, que ocupa el procesador de forma continua, no bloquea la atención de otras solicitudes (sección 2.3.1). La resolución tiene un límite de tiempo configurable, de 30 segundos por omisión. Si el resolvedor no demuestra la optimalidad dentro de ese límite, la propuesta se registra con la mejor solución encontrada y se marca como factible no óptima. Conservar todas las versiones actuales siempre es una solución posible, por lo que el modelo siempre tiene solución.

**Acciones sugeridas.** Cada paquete modificado se traduce en una acción para el desarrollador:

- **Dependencia directa:** instalar la versión seleccionada con npm install, lo que actualiza su rango en package.json.

- **Dependencia transitiva cuyo padre no cambia:** ejecutar npm update con el nombre del paquete, que la lleva a la versión más alta dentro del rango declarado \[93\].

- **Dependencia transitiva cuyo padre cambia o paquete eliminado:** no requiere una acción propia, porque resulta de actualizar el paquete padre.

**Registro de la propuesta.** La migración 0003_propuestas incorpora dos tablas del modelo de la sección 4.1.5:

- **propuestas_actualizacion:** por cada propuesta, el análisis, los pesos utilizados, el estado del resolvedor (óptima, factible no óptima o error de verificación), el valor de Z, el riesgo residual antes y después, los totales que exige la HU-09 (Tabla 30), el tiempo de resolución, la cantidad de variables y restricciones y el texto del modelo en formato LP, que permite reproducir la resolución.

- **detalle_propuesta:** por cada paquete de P, la versión actual, la seleccionada o su eliminación, el tipo de cambio, la dependencia directa responsable, la acción sugerida y los hallazgos que corrige.

Recalcular la propuesta con otros pesos crea una nueva propuesta para el mismo análisis, sin modificar las anteriores. La Figura 19 presenta el diagrama entidad-relación de estas tablas.

**Figura 19:** Diagrama entidad-relación de las tablas de la iteración 4

Fuente: Elaboración propia

### ***Comparación con un criterio fijo***

Las herramientas evaluadas en la sección 1.1.2 seleccionan las actualizaciones con criterios fijos, que deciden paquete por paquete sin comparar la prioridad de las vulnerabilidades con el costo del cambio:

- **Actualizar dentro de los rangos declarados:** npm audit fix aplica solo los cambios que admiten los rangos de package.json; los demás requieren la opción --force, que puede instalar cambios de versión mayor \[29\].

- **Aplicar la versión mínima corregida:** GitHub Dependabot propone actualizar cada dependencia a la versión mínima que corrige la vulnerabilidad \[35\].

La Tabla 36 compara estos criterios con el modelo en el ejemplo de la Tabla 35. Para el segundo criterio se toma la versión mínima de v que corrige todas sus vulnerabilidades.

**Tabla 36:** Comparación con criterios fijos en el ejemplo ilustrativo

|  |  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **Criterio** | **Selección** | **Riesgo residual, escenario 1** | **Riesgo residual, escenario 2** | **Cambios incompatibles** | **Paquetes modificados** |
| Dentro de los rangos | v 2.1.5 en ambos escenarios | 0,30 | 0,45 | 0 | 1 |
| Versión mínima corregida | a 2.0.0 y v 3.0.0 en ambos escenarios | 0 | 0 | 1 | 2 |
| Modelo de optimización | O1 en el escenario 1 y O3 en el escenario 2 | 0,30 | 0 | 0 y 1 | 1 y 2 |

Fuente: Elaboración propia

Cada criterio fijo coincide con el modelo en uno de los escenarios. El modelo cambia su decisión cuando cambia la prioridad de la vulnerabilidad que permanece: acepta un cambio incompatible solo cuando la prioridad eliminada lo justifica.

**Procedimiento de comparación en proyectos de prueba.** En la evaluación del objetivo específico 6 (sección 4.6), la comparación se realiza con los proyectos de prueba y en la misma fecha de corte:

- Sobre una copia de cada proyecto se aplica cada criterio solo en el *lockfile*: npm audit fix con la opción --package-lock-only, la misma orden con --force y las acciones de la propuesta del modelo \[29\].

- Cada *lockfile* resultante se analiza de nuevo con el sistema.

- Se comparan los hallazgos corregidos, el riesgo residual, los cambios incompatibles en dependencias directas y los paquetes modificados, obtenidos de la diferencia entre el *lockfile* original y el resultante.

El segundo paso permite además comprobar que npm instala las versiones que el modelo predijo para las dependencias transitivas.

### ***Pruebas***

Las pruebas del adaptador del registro utilizan respuestas registradas, como las de la sección 4.3.7. Para verificar que la formulación obtiene el óptimo, se compara la solución del resolvedor con la de una enumeración exhaustiva de todas las combinaciones posibles en instancias pequeñas generadas al azar. La Tabla 37 presenta los casos de prueba de la iteración.

**Tabla 37:** Casos de prueba de la iteración 4

|  |  |  |  |
|:--:|:--:|:--:|:--:|
| **Código** | **Nivel** | **Caso** | **Resultado esperado** |
| P4-01 | Unitaria | Clases de compatibilidad | 0.5.6 pertenece a la clase de 0.5.1 y 0.6.0 no; 1.9.0 pertenece a la clase de 1.2.0 y 2.0.0 no |
| P4-02 | Unitaria | Candidatas de una dependencia directa | No se incluyen versiones anteriores a la actual, preliminares ni obsoletas, y hay como máximo siete |
| P4-03 | Unitaria | Candidatas de una dependencia transitiva | Se incluyen la versión actual y la más alta que satisface el rango de cada candidata del padre |
| P4-04 | Unitaria | Opción de eliminación | Se agrega cuando una candidata del padre no declara el paquete |
| P4-05 | Unitaria | Candidata con una vulnerabilidad que la versión actual no tiene | Su riesgo residual es mayor que cero |
| P4-06 | Unitaria | Construcción del modelo del ejemplo | Seis variables y ocho restricciones |
| P4-07 | Unitaria | Escenario 1 del ejemplo | Selecciona O1, con Z = 0,35 |
| P4-08 | Unitaria | Escenario 2 del ejemplo | Selecciona O3, con Z = 0,40 |
| P4-09 | Unitaria | Variante en que a 2.0.0 no declara v | Selecciona a 2.0.0 y la eliminación de v, con Z = 0,40 |
| P4-10 | Unitaria | 300 instancias generadas al azar, con hasta cinco paquetes y cuatro opciones por paquete | El valor óptimo coincide con el de la enumeración exhaustiva en todas |
| P4-11 | Unitaria | Análisis sin hallazgos confirmados | Propuesta sin cambios, con Z = 0 |
| P4-12 | Unitaria | Verificación independiente de la solución | En la solución del resolvedor se cumplen todas las aristas y la regla de presencia; una solución alterada a mano se registra como error de verificación |
| P4-13 | Unitaria | Límite de tiempo alcanzado | La propuesta se registra como factible no óptima |
| P4-14 | Integración | Adaptador del registro con respuestas registradas | La versión 0.5.6 de mkdirp declara minimist ^1.2.6 y la versión 1.0.4 no declara dependencias |
| P4-15 | Integración | Propuesta para PP-01 con respuestas registradas | Corrige las vulnerabilidades de minimist con una versión de mkdirp de la clase 0.5.x, sin cambios incompatibles |
| P4-16 | Integración | Recalcular con otros pesos | Se crea una nueva propuesta y la anterior se conserva |
| P4-17 | Integración | Consulta durante una resolución | Una solicitud GET se atiende mientras el resolvedor trabaja |
| P4-18 | Unitaria | Criterios fijos en el ejemplo | Los valores coinciden con la Tabla 36 |

Fuente: Elaboración propia

Las pruebas unitarias y de integración se ejecutan en GitHub Actions con cada envío de cambios, con PostgreSQL 18 como contenedor de servicio para las de integración \[83\]. Las historias de la iteración se consideran terminadas con el mismo criterio de la sección 4.2.7.
