## **Desarrollo de la detección y priorización contextual de vulnerabilidades** 

En esta sección se documenta la iteración 3, que corresponde al objetivo específico 3. Se presentan las historias de usuario y los casos de uso (4.3.1), la estructura lógica de los módulos que intervienen (4.3.2), la integración de las fuentes de avisos e indicadores (4.3.3), la correlación de alias y rangos de versiones (4.3.4), el cálculo de la prioridad contextual (4.3.5), el diseño incremental de la base de datos (4.3.6) y las pruebas de la iteración (4.3.7).

### ***Historias de usuario y casos de uso***

La iteración 3 implementa las historias HU-05 a HU-07 de la Tabla 11. La Tabla 20 presenta sus criterios de aceptación.

**Tabla 20:** Criterios de aceptación de las historias de la iteración 3

|  |  |  |
|:--:|:--:|:--:|
| **Código** | **Historia** | **Criterios de aceptación** |
| HU-05 | Conocer la fuente de cada hallazgo y si el aviso fue revisado | Cada hallazgo indica las fuentes que lo reportan, el identificador del aviso en cada una y si el aviso de GitHub Advisory Database es revisado o no revisado. No se consultan avisos de malware. |
| HU-06 | Ver los hallazgos ordenados por prioridad | Los hallazgos se ordenan por P(h) y muestran CVSS con su versión y fuente, EPSS con su fecha, la presencia en KEV y el factor de contexto. Una vulnerabilidad incluida en KEV queda por encima de otra no incluida con igual CVSS. Los indicadores sin dato se señalan como tales. |
| HU-07 | Revisar aparte los resultados sin correspondencia suficiente | Los hallazgos con rangos discrepantes o no interpretables se presentan separados de los confirmados, con el motivo de su clasificación. La versión 0.2.4 de minimist se clasifica como no concluyente. |

Fuente: Elaboración propia

La Tabla 21 resume los casos de uso. Las consultas a las fuentes externas no tienen rutas públicas: las ejecuta el servicio central durante el procesamiento de cada análisis.

**Tabla 21:** Casos de uso de la priorización contextual

|  |  |  |
|:--:|:--:|:--:|
| **Actor** | **Caso de uso** | **Comando o ruta** |
| Servicio central | Consultar los avisos de GitHub Advisory Database, OSV y NVD | Procesamiento del análisis |
| Servicio central | Obtener la probabilidad EPSS y la presencia en KEV | Procesamiento del análisis |
| Servicio central | Correlacionar los avisos y calcular la prioridad | Procesamiento del análisis |
| Temporizador | Actualizar la copia local del catálogo KEV | Tarea diaria del servicio central |
| Desarrollador | Consultar los hallazgos priorizados de un análisis | sgv analizar y sgv resultado \<identificador\>; GET /api/v1/analisis/{id}/hallazgos |
| Desarrollador | Consultar los hallazgos no concluyentes | sgv resultado \<identificador\> --no-concluyentes; GET /api/v1/analisis/{id}/hallazgos?clasificacion=no_concluyente |
| Desarrollador | Consultar el detalle de un hallazgo | sgv resultado \<identificador\> --hallazgo \<vulnerabilidad\>; GET /api/v1/analisis/{id}/hallazgos/{hallazgoId} |

Fuente: Elaboración propia

La Figura 12 representa los casos de uso de la Tabla 21. Las fuentes externas aparecen como actores secundarios de los casos de uso del servicio central.

**Figura 12:** Diagrama de casos de uso de la priorización contextual

Fuente: Elaboración propia

### ***Estructura lógica de los módulos*** 

La priorización se implementa en cuatro de los módulos del servicio central definidos en la sección 4.1.3, coordinados por el procesamiento del módulo de recepción de análisis. La Figura 13 muestra sus componentes y dependencias.

- **Avisos:** define una interfaz común para las fuentes de avisos, con un adaptador para GitHub Advisory Database, otro para OSV y otro para NVD. Cada adaptador transforma el formato de su fuente en un aviso normalizado, cuyo tipo se define en el paquete compartido: fuente, identificador en la fuente, alias, si fue revisado, rangos afectados por paquete, versiones corregidas, puntuación CVSS con su versión, nivel de severidad, fechas y registro original. El módulo incluye la caché de consultas descrita en la sección 4.3.3.

- **Indicadores:** contiene el adaptador de la API de EPSS y el del catálogo KEV, con la tarea diaria que actualiza la copia local del catálogo.

- **Correlación:** unifica los avisos que describen una misma vulnerabilidad, evalúa los rangos de cada fuente frente a la versión instalada y clasifica el resultado (sección 4.3.4).

- **Priorización:** calcula el factor de contexto, la prioridad P(h) y el nivel de cada hallazgo con la configuración vigente (sección 4.3.5).

Los adaptadores se registran mediante la inyección de dependencias de NestJS asociados a la interfaz común \[42\]. Los módulos de correlación y priorización dependen de esa interfaz y no de una fuente concreta, y durante las pruebas los adaptadores se sustituyen por otros que devuelven respuestas registradas previamente (sección 2.9.2).

**Figura 13:** Diagrama C4 de nivel 3 (componentes de avisos, indicadores, correlación y priorización)

Fuente: Elaboración propia

El procesamiento de un análisis sigue la secuencia de la Figura 14:

- Seleccionar los paquetes consultables: los de origen registro público con una versión válida según semver (Tabla 17).

- Consultar GitHub Advisory Database y OSV por los nombres de esos paquetes.

- Normalizar los avisos y unificarlos por sus alias.

- Consultar NVD para los CVE de las vulnerabilidades unificadas, EPSS para esos mismos CVE y la copia local de KEV.

- Evaluar los rangos de cada fuente frente a la versión instalada de cada paquete y clasificar el resultado.

- Calcular el factor de contexto, la prioridad y el nivel de cada hallazgo.

- Registrar los hallazgos y el nuevo estado del análisis dentro de una sola transacción.

**Figura 14:** Diagrama de actividades del procesamiento de un análisis

Fuente: Elaboración propia

### ***Integración de las fuentes de avisos e indicadores***

La Tabla 22 resume cómo se consulta cada fuente.

**Tabla 22:** Consultas a las fuentes de avisos e indicadores

|  |  |  |  |
|:--:|:--:|:--:|:--:|
| **Fuente** | **Consulta** | **Agrupación y límites** | **Datos que se extraen** |
| GitHub Advisory Database | GET /advisories con ecosystem=npm, el parámetro affects con los nombres de los paquetes y type=reviewed o type=unreviewed | Hasta 1.000 paquetes por consulta y 100 avisos por página \[12\] | ghsa_id, cve_id, identifiers, vulnerable_version_range, first_patched_version, cvss_severities y severity |
| OSV | POST /v1/querybatch con el ecosistema npm y el nombre de cada paquete; luego GET /v1/vulns/{id} para cada aviso | La consulta por lotes devuelve solo el identificador y la fecha de modificación de cada aviso \[17\] | Identificador, alias, rangos como eventos introduced, fixed y last_affected, y severidad \[71\] |
| NVD | GET /rest/json/cves/2.0 con el parámetro cveId | Una solicitud por CVE; 5 solicitudes cada 30 segundos sin clave de API y 50 con clave \[89\] | Métricas CVSS v3.1 y configuraciones CPE con sus límites de versión \[13\] |
| EPSS | GET /data/v1/epss con el parámetro cve y la lista de CVE separada por comas | Grupos de 100 CVE; el parámetro date permite consultar una fecha anterior \[87\] | Probabilidad de explotación y fecha de la puntuación |
| KEV | Descarga del catálogo en formato JSON | Una descarga diaria del catálogo completo \[90\] | cveID y dateAdded |

Fuente: Elaboración propia en base a \[12, 13, 17, 71, 87, 89, 90\]

**Consulta por nombre de paquete.** GitHub Advisory Database y OSV se consultan por el nombre del paquete, sin su versión, de modo que devuelven todos los avisos del paquete, y la comparación con la versión instalada se realiza en el servicio central con la misma biblioteca semver que utiliza npm \[51\]. Esta decisión tiene dos efectos. Primero, los rangos de todas las fuentes se evalúan con un mismo criterio. Segundo, permite detectar discrepancias como la de minimist 0.2.4 (Tabla 2): si cada fuente devolviera solo los avisos que afectan a la versión instalada, GitHub Advisory Database y OSV no devolverían el aviso para esa versión y la diferencia con NVD no podría observarse. Además, la respuesta de un paquete puede reutilizarse para cualquier versión y proyecto.

**Avisos excluidos.** No se solicitan los avisos de tipo malware de GitHub Advisory Database, y se descartan los registros de OSV con prefijo MAL-, que corresponden a paquetes maliciosos, conforme a los límites del proyecto (sección 1.5). Los avisos no revisados de GitHub Advisory Database que no asignan el ecosistema npm y el paquete afectado no aparecen en las consultas por paquete y, por tanto, no se correlacionan.

**Fuentes principales y fuente complementaria.** GitHub Advisory Database y OSV son las fuentes principales, porque sus avisos identifican de forma directa el paquete npm y sus rangos afectados (sección 2.7.1). La NVD identifica productos mediante CPE y, desde abril de 2026, ya no enriquece de forma rutinaria una parte de los CVE \[70\]. Por ello se utiliza como fuente complementaria: no sirve para descubrir vulnerabilidades, sino para complementar las que ya identificaron GitHub Advisory Database u OSV, y se consulta por los CVE que figuran en sus alias. Su configuración CPE se compara con el paquete npm cuando el producto coincide con el nombre del paquete, sin el ámbito en los paquetes con prefijo @, y el *software* de destino es node.js o no está especificado. Los límites versionStartIncluding, versionStartExcluding, versionEndIncluding y versionEndExcluding se convierten en los operadores \>=, \>, \<= y \<. Si ninguna configuración corresponde al paquete, la NVD no se evalúa para ese hallazgo. De sus métricas se toma la puntuación CVSS v3.1 del NIST cuando existe y, en su defecto, la que aporta la CNA \[70\].

**Límites de solicitudes y credenciales.** Las claves de API de GitHub y de la NVD se configuran como variables de entorno del servicio central y no se almacenan en la base de datos. GitHub aplica a las solicitudes sin autenticación un límite menor que a las autenticadas \[91\]. Para la NVD, el adaptador espacia las solicitudes de modo que no supere el límite de la Tabla 22. Ante un error de red, una respuesta 429 o 5xx, o una respuesta 403 de la NVD por exceso de solicitudes, cada adaptador repite la consulta hasta tres veces con esperas crecientes.

**Fuente no disponible.** Si una fuente sigue sin responder, el análisis continúa con las demás, termina en estado completado parcial y registra la advertencia ADV-08, que identifica la fuente. Si no responden ni GitHub Advisory Database ni OSV, el análisis termina con error, porque no queda ninguna fuente del ecosistema npm. Si no responde la API de EPSS, la probabilidad se marca como sin dato. Si la descarga del catálogo KEV falla, se utiliza la última copia disponible y se informa su fecha; cuando esa copia tiene más de 72 horas, se registra la advertencia ADV-09.

**Caché y fecha de corte.** Cada respuesta de una fuente se almacena con su fecha de consulta y se reutiliza durante 24 horas, plazo coherente con el recálculo diario de las puntuaciones de EPSS \[23\] y con la descarga diaria del catálogo KEV. Cada análisis registra su fecha de corte, que es el momento en que se realizaron sus consultas. Para la evaluación del objetivo específico 6, el procesamiento puede ejecutarse con una fecha de corte determinada: en ese modo utiliza solo las respuestas almacenadas hasta esa fecha y consulta EPSS con el parámetro date \[87\]. Así, varias herramientas pueden compararse con los avisos de un mismo día, como exigen los alcances (sección 1.4).

### ***Correlación de alias y rangos de versiones***

La correlación se realiza en dos pasos: primero se unifican los avisos que describen una misma vulnerabilidad y después se evalúan sus rangos frente a la versión instalada.

**Unificación de alias.** Cada aviso normalizado aporta el conjunto formado por su identificador y sus alias. Los conjuntos que comparten al menos un identificador se combinan mediante una estructura de conjuntos disjuntos \[68\], y cada grupo resultante representa una vulnerabilidad. Su identificador unificado es el CVE del grupo, cuando existe; en otro caso, el GHSA. Por ejemplo, el aviso GHSA-xvch-5gv4-984h de GitHub Advisory Database, el registro de OSV con el mismo identificador y alias CVE-2021-44906, y el registro de NVD de CVE-2021-44906 forman una sola vulnerabilidad, identificada como CVE-2021-44906 y reportada por tres fuentes. Esta unificación define también la unidad de conteo de la evaluación (sección 2.9.4), formada por un paquete en una versión y una vulnerabilidad, y evita contar una misma vulnerabilidad dos veces.

**Conversión de rangos.** Los rangos de cada fuente se convierten a la sintaxis de rangos de semver \[51\]:

- **GitHub Advisory Database:** vulnerable_version_range separa sus condiciones con comas, como en \>= 1.0.0, \< 1.2.6. Las comas se reemplazan por espacios, que semver interpreta como conjunción, y las entradas de un mismo paquete se unen con el operador \|\|. Así, los dos rangos de minimist forman la expresión \<0.2.4 \|\| \>=1.0.0 \<1.2.6.

- **OSV:** cada par de eventos introduced y fixed se convierte en un intervalo \>=introducida \<corregida, y cada par introduced y last_affected, en \>=introducida \<=última afectada. El valor 0 en introduced representa la primera versión del paquete \[71\].

- **NVD:** los límites de la configuración CPE se convierten en comparadores, como se describió en la sección 4.3.3.

La versión instalada se compara con cada rango mediante semver con la opción includePrerelease. Sin ella, semver excluye las versiones preliminares de los rangos que no las mencionan, de modo que una versión 1.2.5-rc.1 no se consideraría dentro del rango \<1.2.6 y la vulnerabilidad pasaría inadvertida \[51\]. Un rango que no puede interpretarse se registra como no evaluable.

**Clasificación.** Cada fuente produce, para cada paquete y vulnerabilidad, uno de tres estados: afectada, no afectada o no evaluable. GitHub Advisory Database y OSV se consideran fuentes del ecosistema, porque sus avisos identifican directamente el paquete npm afectado (sección 2.7.1); la NVD identifica productos mediante CPE. Por ello, las fuentes del ecosistema deciden la confirmación de un hallazgo, mientras que la NVD solo puede dar lugar a una revisión manual. La Tabla 23 presenta las reglas de clasificación.

**Tabla 23:** Reglas de clasificación de la correlación

|  |  |  |
|:--:|:--:|:--:|
| **Situación** | **Clasificación** | **Ejemplo de la Tabla 2** |
| Las fuentes del ecosistema que pueden evaluarse indican afectada, sin importar el estado de la NVD | Confirmada; si la NVD discrepa, se registra la discrepancia | minimist 1.2.5, lodash 4.17.20, axios 1.3.2 y 1.7.3 |
| Las fuentes del ecosistema discrepan entre sí | No concluyente, por discrepancia entre fuentes del ecosistema | — |
| Las fuentes del ecosistema indican no afectada y la NVD indica afectada | No concluyente, por discrepancia con la NVD | minimist 0.2.4 |
| Ninguna fuente del ecosistema puede evaluarse | No concluyente, por rango no interpretable | — |
| Todas las fuentes que pueden evaluarse indican no afectada | Descartada; no se registra un hallazgo | minimist 1.2.6, lodash 4.17.21, axios 1.3.1 y 1.7.4 |

Fuente: Elaboración propia en base a \[12, 17, 19, 36\]

Un aviso no revisado de GitHub Advisory Database que sí asigna el paquete y el rango participa en la clasificación como fuente del ecosistema, y el hallazgo indica que el aviso no fue revisado (HU-05). Para cada hallazgo se registran además las versiones corregidas que informan las fuentes, a partir de first_patched_version y de los eventos fixed, que el modelo de optimización utilizará en la iteración 4.

### ***Cálculo de la prioridad contextual***

La prioridad de cada hallazgo h se calcula con la expresión:

$`P(h)\  = \ w₁\  \cdot \ CVSS(h)/10\  + \ w₂\  \cdot \ EPSS(h)\  + \ w₃\  \cdot \ KEV(h)\  + \ w₄\  \cdot \ D(h)`$

**Severidad CVSS(h).** Como las fuentes pueden informar puntuaciones distintas para una misma vulnerabilidad, la puntuación se elige según el orden de la Tabla 24 y se registra junto con su versión y su fuente.

**Tabla 24:** Orden de selección de la puntuación CVSS

|  |  |  |
|:--:|:--:|:--:|
| **Orden** | **Puntuación** | **Razón** |
| 1 | CVSS v3.x de GitHub Advisory Database | Aviso asociado al paquete npm; la NVD redujo su enriquecimiento desde abril de 2026 \[70\] |
| 2 | CVSS v3.1 de la NVD | Puntuación del NIST o, en su defecto, de la CNA \[70\] |
| 3 | CVSS v4.0 de GitHub Advisory Database | Misma escala de 0 a 10 \[72\]; se ubica después de v3.x para comparar hallazgos con la misma versión de CVSS en la mayoría de los casos |
| 4 | Nivel de severidad del aviso convertido al punto medio de su intervalo: baja 2,0, media 5,5, alta 8,0 y crítica 9,5 | Evita que un aviso sin puntuación numérica quede con severidad cero; se marca como CVSS estimado \[18\] |
| 5 | Sin dato | Toma el valor 0 y se marca como sin dato |

Fuente: Elaboración propia en base a \[12, 13, 18, 70, 72\]

**Probabilidad EPSS(h) y explotación KEV(h).** EPSS(h) es la probabilidad del CVE de la vulnerabilidad, con la fecha de su puntuación. KEV(h) vale 1 si el CVE figura en la copia local del catálogo y 0 si no figura. Una vulnerabilidad sin CVE no tiene valor EPSS ni puede verificarse en KEV: ambos factores toman el valor 0 y se marcan como sin dato, de modo que el desarrollador distingue un valor bajo de un dato inexistente.

**Factor de contexto D(h).** El factor combina el tipo de la dependencia y su profundidad:

$`D(h)\  = \ t(p)\  \cdot \ f(d),\ con\ f(d)\  = \ 1\ /\ (1\  + \ 0,25\  \cdot \ (d\  - \ 1))`$

donde t(p) es el valor del tipo del paquete y d su profundidad, calculada como se indicó en la sección 4.2.4. La Tabla 25 presenta los valores.

**Tabla 25:** Valores del factor de contexto D(h)

|  |  |  |
|:--:|:--:|:--:|
| **Componente** | **Valor** | **Criterio** |
| t(p), producción | 1,0 | El paquete forma parte de la aplicación en ejecución |
| t(p), opcional | 0,8 | npm continúa la instalación si la dependencia no puede instalarse \[5\], por lo que puede faltar en algunos entornos; cuando se instala, se ejecuta como una dependencia de producción |
| t(p), desarrollo | 0,5 | No forma parte de la aplicación en producción \[5\], pero se ejecuta en los equipos de desarrollo y en la integración continua, que también forman parte de la cadena de suministro \[1, 2\] |
| f(d), profundidades 1 a 6 | 1,00; 0,80; 0,67; 0,57; 0,50; 0,44 | El valor disminuye con la profundidad, pero conserva la mitad a profundidad 5 |

Fuente: Elaboración propia en base a \[1, 2, 5, 11\]

La profundidad reduce el factor de forma moderada por dos razones. El 87,9 % de las dependencias vulnerables se incorpora de forma transitiva \[11\], por lo que una reducción fuerte relegaría a la mayoría de los hallazgos. Además, el sistema no analiza el código fuente (sección 1.5) y, por tanto, no cuenta con evidencia de que una dependencia profunda no se utilice.

**Pesos y umbrales.** La Tabla 26 presenta los pesos y los umbrales de nivel. Los pesos se fijaron a partir de cuatro criterios verificables:

- **Precedencia de la explotación confirmada.** Como w₃ es mayor que w₂ + w₄, una vulnerabilidad incluida en KEV queda siempre por encima de otra con igual CVSS que no lo está, cualesquiera sean sus valores de EPSS y de contexto: la diferencia mínima entre ambas es 0,40 − 0,15 − 0,15 = 0,10. Esta propiedad cumple lo establecido en la sección 2.7.4.

- **Severidad como base cuando no hay evidencia de explotación.** Para una dependencia directa de producción sin presencia en KEV y con EPSS cercano a 0, la prioridad es P = 0,03 · CVSS + 0,15. Con los umbrales de la Tabla 26, el nivel resultante coincide con la escala de CVSS \[18\]: hasta 3,9 corresponde a Baja, de 4,0 a 6,9 a Media y desde 7,0 a Alta. El nivel crítico de CVSS se presenta como Alta, porque el nivel Crítica del sistema se reserva para la explotación confirmada o muy probable.

- **Aporte acotado de EPSS.** EPSS aporta hasta 0,15, el equivalente a cinco puntos de CVSS, lo que permite subir de nivel una vulnerabilidad con alta probabilidad de explotación sin igualar la evidencia confirmada de KEV, en línea con la recomendación de FIRST de combinar EPSS y CVSS \[25\].

- **Contexto como ajuste dentro de un nivel.** El paso de una dependencia directa a una transitiva de profundidad 2 reduce la prioridad en 0,03, el equivalente a un punto de CVSS.

**Tabla 26:** Pesos y umbrales de la priorización

|               |                     |
|:-------------:|:-------------------:|
| **Parámetro** |      **Valor**      |
|   w₁ (CVSS)   |        0,30         |
|   w₂ (EPSS)   |        0,15         |
|   w₃ (KEV)    |        0,40         |
| w₄ (contexto) |        0,15         |
|    Crítica    |     P(h) ≥ 0,55     |
|     Alta      | 0,36 ≤ P(h) \< 0,55 |
|     Media     | 0,27 ≤ P(h) \< 0,36 |
|     Baja      |    P(h) \< 0,27     |

Fuente: Elaboración propia

Con estos valores, una vulnerabilidad incluida en KEV alcanza el nivel Crítica siempre que su CVSS sea al menos 5,0 o que se encuentre en una dependencia directa de producción. Sin presencia en KEV, el valor máximo posible es 0,60, por lo que el nivel Crítica exige a la vez CVSS crítico, EPSS alto y una dependencia de producción cercana a la raíz; por ejemplo, con CVSS 9,8 en una dependencia directa de producción se necesita un EPSS de al menos 0,71. Cada nivel se asocia con el plazo objetivo de la Tabla 6. Antes de compararla con los umbrales, P(h) se redondea a cuatro decimales, la misma precisión con la que se almacena.

La Tabla 27 presenta seis casos ilustrativos, con valores definidos para explicar el cálculo y no tomados de avisos reales.

**Tabla 27:** Casos ilustrativos del cálculo de P(h)

|  |  |  |  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Caso** | **CVSS** | **EPSS** | **KEV** | **Tipo y profundidad** | **D(h)** | **P(h)** | **Nivel** |
| A | 9,8 | 0,02 | 0 | Producción, 2 | 0,80 | 0,4170 | Alta |
| B | 7,5 | 0,40 | 1 | Producción, 1 | 1,00 | 0,8350 | Crítica |
| C | 9,8 | 0,02 | 0 | Desarrollo, 3 | 0,33 | 0,3470 | Media |
| D | 5,3 | 0,01 | 1 | Desarrollo, 4 | 0,29 | 0,6034 | Crítica |
| E | 8,0 (estimado, nivel alto) | Sin dato | Sin dato | Producción, 1 | 1,00 | 0,3900 | Alta |
| F | 4,3 | 0,001 | 0 | Producción, 5 | 0,50 | 0,2042 | Baja |

Fuente: Elaboración propia

El orden resultante es B, D, A, E, C y F. El caso D, con CVSS 5,3 e incluido en KEV, queda por encima de A, con CVSS 9,8 sin explotación conocida, que es el comportamiento que la priorización contextual busca frente a la clasificación por severidad (sección 1.2.1). Los casos A y C muestran el efecto del contexto: la misma vulnerabilidad baja de Alta a Media cuando se encuentra en una dependencia de desarrollo más profunda.

**Orden y presentación.** Los hallazgos se ordenan por P(h) de mayor a menor. Ante un empate, se ordenan por presencia en KEV, CVSS y EPSS de mayor a menor, luego por profundidad de menor a mayor y, por último, por identificador, de modo que el resultado es el mismo en ejecuciones repetidas. Los hallazgos no concluyentes también reciben una prioridad, pero se presentan en una lista separada y no se consideran confirmados. La Figura 15 muestra los hallazgos priorizados de un análisis en la terminal, con su nivel, sus factores, sus fuentes y la dependencia directa que los incorpora.

**Figura 15:** Hallazgos priorizados de un análisis en la terminal

Fuente: Elaboración propia

**Configuración versionada.** Los pesos y umbrales se almacenan como una configuración con número de versión; la de la Tabla 26 es la versión 1. Cada hallazgo registra la versión con la que se calculó y el valor de cada factor, de modo que su prioridad puede explicarse y reproducirse. Un cambio de pesos crea una nueva versión sin alterar los hallazgos anteriores. Conforme a los límites (sección 1.5), estos valores se definen para las pruebas y no se calibran con datos de proyectos en producción.

### ***Diseño incremental de la base de datos***

Siguiendo el diseño incremental de XP (Tabla 8), el modelo de datos de la sección 4.1.5 se implementa por partes, en una migración versionada de Prisma por iteración. La Tabla 28 resume las migraciones de las iteraciones 2 y 3.

**Tabla 28:** Tablas incorporadas en las migraciones de las iteraciones 2 y 3

|  |  |  |  |
|:--:|:--:|:--:|:--:|
| **Migración** | **Iteración** | **Tablas** | **Restricciones e índices principales** |
| 0001_proyectos_analisis_grafo | 2 | proyectos, credenciales_cli, analisis, paquetes, aristas | Resumen de credencial único; par proyecto e identificador de ejecución único en analisis; nombre y versión únicos por análisis en paquetes; llaves foráneas de aristas hacia paquetes del mismo análisis |
| 0002_avisos_indicadores_hallazgos | 3 | avisos, aliases, rangos_aviso, indicadores_cve, consultas_fuente, configuracion_priorizacion, hallazgos_proyecto, detecciones | Fuente e identificador únicos en avisos; índice por identificador en aliases; índice por ecosistema y paquete en rangos_aviso; proyecto, paquete e identificador unificado únicos en hallazgos_proyecto; análisis, hallazgo y versión únicos en detecciones; índice GIN sobre el registro original en avisos |

Fuente: Elaboración propia

Respecto al modelo de la sección 4.1.5, la iteración 3 incorpora tres tablas:

- **rangos_aviso:** guarda, por cada aviso y paquete, el rango original, la expresión convertida a semver y las versiones corregidas. Así, la correlación no necesita volver a interpretar el registro original en cada análisis.

- **consultas_fuente:** guarda cada respuesta de una fuente con su clave de consulta y su fecha. Sirve como caché y permite procesar un análisis con una fecha de corte (sección 4.3.3).

- **configuracion_priorizacion:** guarda las versiones de pesos y umbrales (sección 4.3.5).

En detecciones, la prioridad se almacena como número decimal con cuatro decimales; el nivel y la clasificación, como valores enumerados; y los factores, la versión de la configuración, las fuentes y los motivos de una clasificación no concluyente, en una columna jsonb. Las tablas de avisos, alias, rangos e indicadores se comparten entre proyectos, mientras que hallazgos_proyecto y detecciones pertenecen a cada proyecto. Cada nuevo análisis actualiza la fecha de última detección del hallazgo, lo que permitirá a la iteración 5 comparar análisis sucesivos.

Las tablas usuarios, estados_hallazgo y plazos_objetivo se incorporan en la iteración 5, y propuestas_actualizacion y detalle_propuesta, en la iteración 4. La Figura 16 presenta el diagrama entidad-relación de las tablas incorporadas en las iteraciones 2 y 3.

**Figura 16:** Diagrama entidad-relación de las tablas de las iteraciones 2 y 3

Fuente: Elaboración propia

### ***Pruebas***

Las pruebas de los adaptadores utilizan respuestas registradas de cada fuente, almacenadas en el repositorio junto con su fecha de obtención. De esta forma, las pruebas no dependen de la disponibilidad de las fuentes y su resultado no cambia cuando se publican nuevos avisos (sección 2.9.2). Para detectar cambios en el formato de las fuentes, una prueba de contrato consulta las API reales y compara la estructura de sus respuestas con la de las registradas; esta prueba se ejecuta de forma manual antes de registrar nuevas respuestas. La Tabla 29 presenta los casos de prueba de la iteración.

**Tabla 29:** Casos de prueba de la iteración 3

|  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|
| **Código** | **Nivel** | **Caso** | **Resultado esperado** | **Resultado** |
| P3-01 | Unitaria | Conversión del rango de GitHub Advisory Database de minimist | Expresión \<0.2.4 \|\| \>=1.0.0 \<1.2.6; 1.2.5 afectada y 1.2.6 no afectada |  |
| P3-02 | Unitaria | Conversión de los eventos de OSV de minimist | 0.0.8 afectada y 0.2.4 no afectada |  |
| P3-03 | Unitaria | Discrepancia entre NVD y las fuentes del ecosistema | minimist 0.2.4 clasificada como no concluyente por discrepancia con la NVD |  |
| P3-04 | Unitaria | Límites del rango de axios | 1.3.1 descartada, 1.3.2 y 1.7.3 confirmadas, 1.7.4 descartada |  |
| P3-05 | Unitaria | Versión corregida de lodash | 4.17.20 confirmada y 4.17.21 descartada |  |
| P3-06 | Unitaria | Versión preliminar dentro del rango | 1.2.5-rc.1 afectada por \<1.2.6 |  |
| P3-07 | Unitaria | Rango no interpretable en la única fuente del ecosistema | Hallazgo no concluyente por rango no interpretable |  |
| P3-08 | Unitaria | Unificación de alias de minimist | Un solo hallazgo, identificado como CVE-2021-44906 y reportado por tres fuentes |  |
| P3-09 | Unitaria | Aviso sin CVE | Identificador unificado GHSA; EPSS y KEV marcados como sin dato |  |
| P3-10 | Unitaria | Aviso no revisado con paquete y rango | Hallazgo confirmado que indica que el aviso no fue revisado |  |
| P3-11 | Unitaria | Registro de OSV con prefijo MAL- | El registro se descarta |  |
| P3-12 | Unitaria | Selección de CVSS | Se aplica el orden de la Tabla 24; sin puntuación numérica se usa el punto medio del nivel y se marca como estimado |  |
| P3-13 | Unitaria | Cálculo de los casos de la Tabla 27 | P(h) y nivel coinciden con la tabla, con una diferencia máxima de 0,0001 |  |
| P3-14 | Unitaria | Precedencia de KEV en 1.000 pares generados al azar con igual CVSS | En todos los pares, la vulnerabilidad incluida en KEV obtiene mayor P(h) |  |
| P3-15 | Unitaria | Empates de prioridad | El orden se repite en ejecuciones sucesivas |  |
| P3-16 | Integración | Paquetes de otro registro, git y locales | Ningún adaptador recibe esos paquetes |  |
| P3-17 | Integración | OSV responde con error 503 tres veces | Análisis completado parcial con ADV-08 y hallazgos de GitHub Advisory Database |  |
| P3-18 | Integración | Espaciado de solicitudes a la NVD sin clave | No se superan 5 solicitudes en ninguna ventana de 30 segundos |  |
| P3-19 | Integración | Reprocesamiento con la misma fecha de corte | Los hallazgos y sus prioridades son idénticos |  |
| P3-20 | Integración | Segundo análisis del mismo proyecto | Se reutiliza el hallazgo del proyecto, se actualiza su fecha de última detección y se agrega una nueva detección |  |

Fuente: Elaboración propia

Las pruebas unitarias y de integración se ejecutan en GitHub Actions con cada envío de cambios, con PostgreSQL 18 como contenedor de servicio para las de integración \[83\]. La prueba P3-18 utiliza un reloj simulado para no esperar los intervalos reales. Las historias de la iteración se consideran terminadas con el mismo criterio de la sección 4.2.7.
