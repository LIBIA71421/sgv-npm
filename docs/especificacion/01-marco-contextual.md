# **MARCO CONTEXTUAL**

## **Antecedentes**

### ***Antecedentes organizacionales***

El desarrollo de *software* moderno depende ampliamente de bibliotecas y componentes de terceros que permiten incorporar funcionalidades sin tener que implementarlas desde cero. Sin embargo, esta dependencia también introduce riesgos relacionados con la seguridad, el mantenimiento y la integridad de los componentes incorporados. Una vulnerabilidad presente en una biblioteca externa puede afectar a los proyectos que la utilizan, incluso cuando el equipo de desarrollo no ha implementado directamente el código vulnerable \[1, 2\].

El *Secure Software Development Framework* (SSDF), publicado por el National Institute of Standards and Technology (NIST), establece prácticas para integrar la seguridad durante el ciclo de vida del desarrollo de *software*. Entre sus recomendaciones se encuentran proteger los componentes utilizados, gestionar los riesgos asociados al *software* de terceros y responder a las vulnerabilidades identificadas durante el mantenimiento de los productos \[1\].

De forma complementaria, el NIST publicó la guía Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations, que aborda los riesgos derivados de la falta de visibilidad sobre cómo se adquieren, integran y mantienen los componentes tecnológicos. Esta publicación destaca la importancia de identificar los componentes utilizados y evaluar los riesgos asociados a la cadena de suministro de *software* \[2\].

En este contexto, la *Software Bill of Materials* (SBOM) se ha consolidado como un mecanismo para representar el inventario de componentes que conforman un producto de *software*. La CISA, mediante sus elementos mínimos de SBOM publicados en 2026, establece información necesaria para identificar los componentes y sus relaciones. Asimismo, el estándar CycloneDX permite representar componentes y relaciones de dependencia mediante estructuras que contemplan tanto dependencias directas como transitivas \[3, 4\].

#### *Proceso de gestión de vulnerabilidades en dependencias npm* 

A partir de las prácticas del SSDF \[1\], la gestión de vulnerabilidades en las dependencias de un proyecto JavaScript o Node.js se desarrolla en seis etapas. La Figura 1 muestra la secuencia de estas etapas y las fuentes de información que intervienen en cada una.

**Figura 1:** Proceso de gestión de vulnerabilidades en dependencias npm

<img src="media/image9.png" style="width:5.69204in;height:7.0716in" />

Fuente: Elaboración propia en base a \[1\].

En la primera etapa se inventarían las dependencias a partir de package.json, que declara los paquetes directos, y package-lock.json, que registra las versiones resueltas y las dependencias transitivas \[5, 6\]. En la segunda se consultan los avisos de seguridad publicados en fuentes públicas. En la tercera se compara la versión instalada de cada paquete con el rango de versiones afectadas; cuando la versión no se encuentra en ese rango, el aviso no corresponde al proyecto. En la cuarta se evalúan y ordenan los hallazgos mediante CVSS, EPSS y el catálogo KEV. En la quinta se determina la versión a la que se actualizará el paquete. En la sexta se registra la acción realizada y se vuelve a analizar el proyecto; si el componente continúa afectado, se determina una nueva alternativa de actualización \[1\].

En la práctica, las etapas del proceso se realizan mediante herramientas que cubren cada una de forma distinta. La Tabla 1 resume cómo las realizan npm audit, incluido en el administrador de paquetes npm, y GitHub Dependabot, disponible en los repositorios alojados en GitHub \[29, 33\].

**Tabla 1:** Realización actual de las etapas del proceso con npm audit y GitHub Dependabot

|  |  |  |
|:--:|:--:|:--:|
| **Etapa** | **npm audit** | **GitHub Dependabot** |
| 1\. Inventario | Envía al registro el nombre y la versión de cada paquete del árbol registrado en package-lock.json. | Construye el grafo de dependencias a partir de los manifiestos y archivos de bloqueo del repositorio. |
| 2\. Consulta | Consulta los avisos del registro configurado. | Consulta los avisos revisados de GitHub Advisory Database. |
| 3\. Correlación | Compara cada versión con el rango de versiones vulnerables del aviso. | Compara cada versión con el aviso e indica la versión corregida cuando existe. |
| 4\. Priorización | Clasifica los hallazgos en los niveles info, low, moderate, high y critical. | Permite ordenar las alertas por severidad, EPSS, alcance y relación de la dependencia. |
| 5\. Remediación | npm audit fix aplica actualizaciones dentro de los rangos declarados; los cambios fuera de rango requieren --force. | Propone la versión mínima que corrige la vulnerabilidad. |
| 6\. Seguimiento | Genera un reporte por ejecución; la documentación no describe un registro del estado de remediación. | Registra el estado y la asignación de cada alerta dentro de GitHub. |

Fuente: Elaboración propia en base a \[29, 33\] 2026.

La identificación de una vulnerabilidad no depende exclusivamente del nombre del paquete. También requiere comprobar si la versión instalada se encuentra dentro del rango afectado. Esta condición es relevante porque una misma biblioteca puede tener versiones vulnerables y otras que ya incorporan las correcciones correspondientes \[12, 14- 17\].

#### *Gestión de dependencias en el ecosistema npm*

npm (Node Package Manager) es el administrador de paquetes utilizado en proyectos desarrollados con JavaScript y Node.js. Su funcionamiento permite declarar, instalar y actualizar bibliotecas que proporcionan funcionalidades reutilizables. Estas bibliotecas pueden requerir otros paquetes para funcionar, generando estructuras de dependencias que se extienden más allá de las incorporadas directamente por el desarrollador \[5 - 7\].

Dentro de estas estructuras, las dependencias directas corresponden a los paquetes declarados por el proyecto, mientras que las dependencias transitivas son incorporadas como consecuencia de los requerimientos de otros paquetes. Esta organización genera árboles de dependencias en los que un componente puede encontrarse relacionado con diferentes niveles de paquetes \[5, 6\]. El Anexo 1 muestra un caso concreto: en un proyecto de prueba, el paquete minimist no se declara de forma directa, pero se incorpora a través de mkdirp en una versión afectada por una vulnerabilidad crítica.

En cuanto a la proporción de dependencias directas, transitivas y vulnerables en proyectos reales, Zerouali, Mens, Decan y De Roover analizaron 13.930 proyectos de GitHub que utilizan paquetes npm. Estos proyectos sumaban 2.814.544 dependencias, de las cuales 147.622 (5,2 %) eran directas y 2.666.922 (94,8 %) transitivas. Del total, 99.031 dependencias eran vulnerables: 11.969 directas y 87.062 transitivas, por lo que el 87,9 % de las dependencias vulnerables se incorporaba de forma transitiva. Expresadas en una muestra de 1.000 dependencias, estas cifras equivalen a 52 dependencias directas y 948 transitivas; de las transitivas, 31 son vulnerables, frente a 4 dependencias directas vulnerables. El estudio también reportó que el 79 % de los proyectos (11.003 de 13.930) tenía al menos una dependencia vulnerable y que el 70,4 % estaba expuesto mediante dependencias indirectas \[11\].

#### *Vulnerabilidades conocidas y correspondencia con versiones afectadas* 

Las vulnerabilidades de *software* representan debilidades que pueden comprometer la confidencialidad, integridad o disponibilidad de un sistema. Para identificar y documentar estos problemas se utilizan registros como CVE (Common Vulnerabilities and Exposures) y avisos de seguridad publicados por diferentes organizaciones. Estos registros pueden contener información sobre el paquete afectado, la descripción de la vulnerabilidad, los rangos de versiones vulnerables y las versiones corregidas \[12, 13\].

Un ejemplo es el CVE-2021-44906, relacionado con una vulnerabilidad de contaminación de prototipos (Prototype Pollution)[^1] en el paquete minimist. La National Vulnerability Database (NVD) identifica como afectadas las versiones iguales o inferiores a 1.2.5 y registra una puntuación CVSS 3.1 de 9.8, clasificada como crítica. La versión corregida es la 1.2.6 \[14, 18, 19\].

Otro caso corresponde al CVE-2021-23337, asociado con una vulnerabilidad de inyección de comandos en la función template del paquete lodash. El aviso identifica como afectadas las versiones anteriores a 4.17.21, versión en la que se corrigió el problema. NVD registra una puntuación CVSS 3.1 de 7.2, clasificada como alta \[15, 18, 20\].

Asimismo, el CVE-2024-39338 corresponde a una vulnerabilidad de tipo Server-Side Request Forgery (SSRF) en el paquete axios. El aviso GHSA-8hc4-vh64-cxmj identifica como afectadas las versiones desde 1.3.2 hasta 1.7.3, mientras que la versión 1.7.4 contiene la corrección \[16, 21\].

**Tabla 2:** Vulnerabilidades de ejemplo y fuentes que las registran

|  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|
| **Paquete** | **Identificador** | **Versiones afectadas** | **Versiones corregidas** | **Registrada en** |
| minimist | CVE-2021-44906 / GHSA-xvch-5gv4-984h | NVD: iguales o inferiores a 1.2.5. GitHub Advisory Database: anteriores a 0.2.4 y desde 1.0.0 hasta 1.2.5 | 0.2.4 y 1.2.6 | NVD, OSV, GitHub Advisory Database |
| lodash | CVE-2021-23337 | Anteriores a 4.17.21 | 4.17.21 | NVD, OSV |
| axios | CVE-2024-39338 / GHSA-8hc4-vh64-cxmj | Desde 1.3.2 hasta 1.7.3 | 1.7.4 | NVD, GitHub Advisory Database |

Fuente: Elaboración propia en base a \[14 - 16, 19 - 21\] 2026.

Las fuentes no siempre describen el rango afectado de la misma forma. En el caso de minimist, NVD registra como afectadas las versiones iguales o inferiores a 1.2.5, rango que incluye la versión 0.2.4, mientras que el aviso de GitHub Advisory Database registra la 0.2.4 como versión corregida \[19, 36\].

La API de GitHub Advisory Database distingue tres tipos de avisos: revisados, no revisados y de malware. Por defecto, sus consultas devuelven únicamente los avisos revisados \[12\]. GitHub Dependabot genera alertas solo a partir de los avisos revisados \[33\], mientras que npm audit consulta los avisos del registro configurado para el proyecto \[29\]. La cantidad de avisos de cada tipo registrados para el ecosistema npm se presenta en el Anexo 2.

#### *Evaluación y priorización de vulnerabilidades* 

La evaluación de una vulnerabilidad puede realizarse con indicadores que representan aspectos distintos. La etapa 4 del proceso considera tres de ellos, cuyas características se resumen en la Tabla 3.

**Tabla 3:** Indicadores para la priorización de vulnerabilidades

|  |  |  |  |
|:--:|:--:|:--:|:--:|
| **Indicador** | **Responsable** | **Qué representa** | **Valor** |
| CVSS | FIRST | Características intrínsecas e impacto potencial de la vulnerabilidad, constantes en el tiempo y entre entornos | Puntuación de 0 a 10, con los niveles ninguna, baja, media, alta y crítica |
| EPSS | FIRST | Probabilidad de que una vulnerabilidad identificada con CVE sea explotada en los siguientes 30 días | Probabilidad entre 0 y 1 |
| KEV | CISA | Vulnerabilidades cuya explotación en entornos reales ha sido confirmada | Presencia o ausencia en el catálogo |

Fuente: Elaboración propia en base a \[18, 22 - 24\] 2026.

Según la escala de CVSS 3.1, la vulnerabilidad de minimist, con una puntuación de 9.8, se clasifica como crítica, y la de lodash, con 7.2, como alta \[18 - 20\]. La puntuación de CVSS no varía según la actividad de explotación observada. Por su parte, EPSS estima esa probabilidad a partir de información que se actualiza periódicamente, por lo que dos vulnerabilidades con el mismo nivel de severidad pueden presentar probabilidades de explotación diferentes \[22, 23\].

El catálogo KEV, mantenido por CISA, reúne las vulnerabilidades con explotación confirmada y constituye una referencia para identificar las que requieren atención prioritaria \[24\]. FIRST plantea utilizar EPSS junto con CVSS para decidir qué vulnerabilidades atender primero \[25\].

#### *Remediación de vulnerabilidades* 

La remediación de una vulnerabilidad en una dependencia consiste en actualizar el paquete afectado a una versión corregida. En npm, las dependencias se declaran en package.json mediante rangos de versión. Por ejemplo, el rango ^1.2.0 admite versiones posteriores que no cambian el número de versión mayor \[5\]. El versionado semántico distingue tres tipos de cambio: los de parche corrigen errores sin alterar la compatibilidad, los menores agregan funcionalidades compatibles y los mayores introducen cambios incompatibles \[34\].

El archivo package-lock.json fija la versión resuelta de cada dependencia, incluidas las transitivas, hasta que se regenera \[6\]. En el incidente de event-stream, la dependencia flatmap-stream se declaró con el rango ^0.1.0, lo que permitió que se instalara automáticamente la versión 0.1.1, que contenía el código malicioso \[8\].

La elección de la versión de actualización depende de las relaciones entre paquetes. Por ejemplo, si el paquete foo es vulnerable en el rango \>=1.0.2 \<2.0.0 y el paquete bar depende de foo@^1.1.0, esa versión de bar solo puede instalarse con una versión vulnerable de foo. Para corregir la vulnerabilidad es necesario actualizar también bar \[29\]. npm también permite imponer la versión de una dependencia transitiva mediante el campo overrides de package.json, sin cambiar el paquete que la incorpora \[5\].

Además, el tipo de cambio que exige la corrección varía. En el estudio de Zerouali, Mens, Decan y De Roover, el 65 % de las vulnerabilidades se corrigió en versiones de parche, el 22,2 % en versiones menores y el 12,8 % en versiones mayores. Alrededor de una de cada tres vulnerabilidades de dependencias a las que estaban expuestos los proyectos analizados podía evitarse mediante actualizaciones dentro del mismo rango de versión mayor \[11\].

#### *Trazabilidad y propagación de vulnerabilidades en dependencias* 

La trazabilidad de dependencias permite conocer las relaciones existentes entre los paquetes de un proyecto y reconstruir las rutas mediante las cuales se incorpora un componente. Esta información adquiere importancia cuando una vulnerabilidad se encuentra en un paquete transitivo, debido a que su presencia puede no resultar evidente al revisar únicamente las dependencias declaradas directamente \[9, 26, 27\].

El incidente de event-stream permite observar esta situación de manera concreta. La cadena de incorporación del componente comprometido involucró a Copay, que recibía event-stream dentro de su árbol de dependencias; este último incorporaba a flatmap-stream, donde se encontraba el código malicioso. En las versiones 5.0.2 a 5.1.0 de Copay[^2], el código verificaba el saldo de la cuenta y, cuando superaba 100 Bitcoin o 1000 Bitcoin Cash, obtenía los datos de la cuenta y las claves privadas de los usuarios y los enviaba a un servidor ubicado en Malasia. La versión maliciosa de flatmap-stream se publicó el 5 de octubre de 2018, el primer reporte de un comportamiento anómalo se registró el 29 de octubre y el paquete fue retirado de npm el 26 de noviembre de 2018 \[8\].

Un caso más reciente se divulgó en septiembre de 2025 con el incidente de cadena de suministro denominado Shai-Hulud. Según el CERT Coordination Center, al momento de publicar su nota VU#534320 se habían confirmado más de 500 paquetes npm publicados con código malicioso. La campaña involucró el robo de credenciales y la publicación automatizada de paquetes maliciosos, permitiendo que los entornos comprometidos se convirtieran en nuevos puntos de propagación. La CISA también emitió una alerta sobre el incidente y sus consecuencias para el ecosistema npm \[9, 10\].

La propagación a través de la red de dependencias también ha sido estudiada académicamente. Decan, Mens y Constantinou analizaron cerca de 400 reportes de seguridad durante un periodo de seis años, en una red de más de 610.000 paquetes JavaScript, y examinaron cómo las vulnerabilidades se propagan hacia paquetes dependientes y cómo las restricciones de versiones influyen en la exposición de los componentes \[26\]. Por su parte, Zimmermann, Staicu, Tenny y Pradel analizaron las relaciones entre paquetes, sus mantenedores y las vulnerabilidades publicadas, e identificaron que determinados paquetes pueden afectar a una parte considerable del ecosistema y que la falta de mantenimiento puede provocar que otros paquetes continúen dependiendo de componentes vulnerables incluso años después de que una vulnerabilidad haya sido divulgada \[27\].

#### *Seguimiento de la remediación* 

Además de identificar y priorizar vulnerabilidades, su gestión requiere registrar las acciones realizadas para atenderlas y comprobar posteriormente si fueron resueltas. El SSDF recomienda registrar cada vulnerabilidad mediante herramientas de seguimiento, analizar su riesgo para planificar las acciones correspondientes y mantener procesos que permitan atender los problemas identificados \[1\].

En este ámbito, OWASP Dependency-Track constituye un ejemplo de plataforma orientada al seguimiento de componentes de *software*. La herramienta mantiene inventarios de componentes asociados a diferentes proyectos y versiones, permite analizar vulnerabilidades de forma continua y supervisar los resultados dentro de un portafolio de proyectos \[28\].

### ***Antecedentes tecnológicos***

Existen herramientas que analizan las dependencias de proyectos npm y las relacionan con vulnerabilidades conocidas. Entre ellas se encuentran npm audit, OWASP Dependency-Check, GitHub Dependabot, Snyk Open Source y Socket \[12, 29-33\].

npm audit es un comando del administrador de paquetes npm que envía al registro configurado la descripción de las dependencias del proyecto y solicita un reporte de vulnerabilidades conocidas. Por defecto requiere el archivo package-lock.json y envía el nombre y la versión de cada paquete del árbol. A partir de los avisos recibidos calcula las metavulnerabilidades, que corresponden a paquetes vulnerables por depender de versiones vulnerables de otro paquete, y clasifica los hallazgos en los niveles info, low, moderate, high y critical. El reporte puede obtenerse en formato JSON \[29\]. El Anexo 3 muestra el reporte de npm audit sobre el proyecto de prueba descrito en el Anexo 1.

OWASP Dependency-Check es una herramienta de análisis de composición de *software* (SCA) que obtiene evidencias de los componentes de un proyecto, las relaciona con un identificador Common Platform Enumeration (CPE) y lista las entradas CVE asociadas. Utiliza los datos de la NVD y, para tecnologías específicas, la API de npm Audit, OSS Index y RetireJS. En proyectos Node.js analiza los archivos package-lock.json y npm-shrinkwrap.json. Genera reportes en formatos HTML, XML, CSV, JSON, JUnit y SARIF, y permite registrar archivos de supresión de falsos positivos \[30\].

GitHub Dependabot genera alertas a partir del grafo de dependencias de un repositorio alojado en GitHub y de la GitHub Advisory Database. Solo los avisos revisados por GitHub generan alertas, que incluyen dependencias transitivas cuando su versión puede determinarse a partir de un manifiesto o un archivo de bloqueo. Cada alerta muestra el archivo afectado, la severidad de la vulnerabilidad y la versión corregida cuando existe. En dependencias transitivas npm, la alerta muestra la ruta desde la dependencia directa. Las alertas pueden priorizarse con la severidad, el puntaje EPSS, el alcance y la relación de la dependencia, y pueden asignarse a responsables. Las actualizaciones de seguridad proponen la versión mínima que corrige la vulnerabilidad \[12, 33\].

Snyk Open Source construye el árbol de dependencias de un proyecto mediante su administrador de paquetes e indica la cantidad de dependencias directas y transitivas. Presenta los hallazgos ordenados por un puntaje de prioridad que considera, entre otros factores, la puntuación CVSS, la disponibilidad de exploits y el alcance de la vulnerabilidad. Para una dependencia transitiva indica la dependencia directa que la incorpora. Ofrece recomendaciones de corrección, solicitudes de cambio para actualizar paquetes y un historial de los escaneos de cada proyecto. Su uso requiere una cuenta en la plataforma Snyk \[31\].

Socket es una herramienta orientada a los riesgos de la cadena de suministro de *software*. Su interfaz de línea de comandos incorpora envoltorios para npm y npx que revisan los paquetes antes de su instalación, detecta paquetes maliciosos y posibles suplantaciones de nombre, y genera alertas de CVE clasificadas por severidad que indican si la dependencia es directa o transitiva. El comando socket fix aplica correcciones de CVE en las dependencias. Su API permite filtrar las alertas por EPSS, presencia en KEV, prioridad y alcance, y su panel conserva la lista de escaneos realizados. Las funciones que consultan el servicio de Socket requieren un token de API \[32\].

Para comparar estas herramientas se definieron siete requisitos derivados de las etapas del proceso descrito en la sección 1.1.1, que se presentan en la Tabla 4.

**Tabla 4:** Requisitos derivados del proceso de gestión de vulnerabilidades

|  |  |  |
|:--:|:--:|:--:|
| **Req.** | **Requisito** | **Etapa del proceso** |
| R1 | Identificar dependencias directas y transitivas | 1\. Inventario |
| R2 | Mostrar las rutas de incorporación de cada paquete | 1\. Inventario |
| R3 | Consultar varias fuentes públicas de avisos de seguridad | 2\. Consulta |
| R4 | Comparar la versión instalada con el rango afectado | 3\. Correlación |
| R5 | Priorizar con CVSS, EPSS, KEV y contexto de la dependencia | 4\. Priorización |
| R6 | Comparar alternativas de actualización antes de aplicarlas | 5\. Remediación |
| R7 | Conservar el historial y el estado de remediación | 6\. Seguimiento |

Fuente: Elaboración propia 2026

Cada herramienta se evaluó según su documentación oficial con cuatro valores: Cumple, Cumple parcialmente, No cumple y No documentado, este último cuando la documentación no describe la capacidad. La Tabla 5 presenta el resultado de la evaluación \[12, 29-33, 35\].

**Tabla 5:** Evaluación de herramientas existentes según los requisitos

| **Req.** | **npm audit** | **OWASP Dependency-Check** | **GitHub Dependabot** | **Snyk Open Source** | **Socket** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| R1 | Cumple: analiza el árbol registrado en package-lock.json. | Cumple: analiza package-lock.json y npm-shrinkwrap.json. | Cumple: el grafo incluye dependencias directas y transitivas. | Cumple: indica dependencias directas y transitivas. | Cumple: las alertas indican si la dependencia es directa o transitiva. |
| R2 | Cumple parcialmente: calcula las cadenas hasta el proyecto raíz solo para los paquetes vulnerables. | No documentado para proyectos npm. | Cumple: muestra la ruta desde la dependencia directa en alertas npm. | Cumple: indica la dependencia directa que incorpora la transitiva. | No documentado. |
| R3 | No cumple: consulta los avisos del registro configurado. | Cumple: NVD, npm Audit, OSS Index y RetireJS. | No cumple: solo avisos revisados de GitHub Advisory Database. | Cumple: base de datos propia que reúne avisos de diversas fuentes. | No documentado. |
| R4 | Cumple: compara con el rango de versiones vulnerables de cada aviso. | Cumple parcialmente: la identificación depende de relacionar el componente con un CPE. | Cumple: indica la versión corregida cuando existe. | Cumple: indica las versiones que corrigen la vulnerabilidad. | Cumple parcialmente: genera alertas de CVE por paquete; la documentación no describe la comparación con el rango afectado. |
| R5 | No cumple: informa niveles de severidad. | Cumple parcialmente: utiliza CVSS. | Cumple parcialmente: severidad, EPSS, alcance y relación de la dependencia; no documenta KEV. | Cumple parcialmente: puntaje de prioridad con CVSS, exploits y alcance; no documenta KEV. | Cumple: alertas filtrables por EPSS, KEV, prioridad y alcance; requiere token de API. |
| R6 | Cumple parcialmente: distingue las correcciones dentro de los rangos declarados de las que requieren --force; presenta una sola opción por paquete. | No documentado. | Cumple parcialmente: propone la versión mínima corregida y muestra un puntaje de compatibilidad; no presenta alternativas para comparar. | Cumple parcialmente: ofrece recomendaciones de corrección y solicitudes de cambio; no documenta la comparación de alternativas. | Cumple parcialmente: socket fix aplica correcciones de CVE; no documenta la comparación de alternativas. |
| R7 | No cumple: no documenta historial ni estado de remediación. | No documentado: genera un reporte por ejecución. | Cumple parcialmente: estados y asignaciones de alertas dentro de GitHub. | Cumple parcialmente: historial de escaneos dentro de su plataforma. | Cumple parcialmente: lista de escaneos y alertas históricas dentro de su plataforma. |

Fuente: Elaboración propia en base a \[12, 29 - 33, 35\] 2026

Las herramientas evaluadas presentan sus hallazgos mediante mecanismos distintos. npm audit genera un reporte en la terminal o en formato JSON \[29\]. OWASP Dependency-Check genera reportes en formatos HTML, XML, CSV, JSON, JUnit y SARIF \[30\]. GitHub Dependabot muestra alertas en la sección de seguridad del repositorio \[33\]. Snyk Open Source presenta los hallazgos en su plataforma web \[31\], y Socket genera alertas en su panel y en su interfaz de línea de comandos \[32\].

En cuanto a la remediación, en npm la actualización de una dependencia transitiva puede requerir la modificación del paquete directo que la incorpora \[33\]. El comando npm audit fix actualiza los paquetes vulnerables a una versión sin avisos cuando la corrección no exige cambiar los rangos declarados en package.json. Cuando la exige, requiere la opción --force, que puede instalar cambios de versión mayor, y algunas vulnerabilidades requieren intervención manual \[29\]. GitHub Dependabot propone actualizar cada dependencia a la versión mínima que incluye la corrección. Puede agrupar las actualizaciones de seguridad de un mismo ecosistema en una sola solicitud y muestra un puntaje de compatibilidad calculado a partir de pruebas de integración continua en otros repositorios públicos \[35\].

Según la Tabla 5, ninguna de las herramientas evaluadas cumple los siete requisitos. En R6, ninguna documenta la comparación de alternativas de actualización antes de aplicarlas: npm audit presenta una sola opción por paquete y GitHub Dependabot propone la versión mínima corregida. En R7, GitHub Dependabot, Snyk Open Source y Socket conservan el historial dentro de su propia plataforma, mientras que npm audit y OWASP Dependency-Check no documentan este registro. Las herramientas que consultan varias fuentes (R3) no documentan el uso de KEV en su priorización, y la única que lo documenta (R5) requiere un token de API de un servicio externo.

## **Problema**

### ***Situación problemática*** 

- La generación de alertas a partir de una única base de avisos provoca que vulnerabilidades publicadas en otras fuentes permanezcan sin detectar en el proyecto.

- La clasificación de hallazgos únicamente por severidad técnica provoca que las vulnerabilidades con explotación confirmada no se atiendan antes que otras de igual severidad.

- La selección de actualizaciones con un criterio fijo provoca que vulnerabilidades transitivas queden sin corregir o que se apliquen cambios incompatibles de versión mayor sin evaluar su costo.

- La entrega de los hallazgos de cada análisis en un reporte independiente provoca que las vulnerabilidades solo puedan distinguirse comparando manualmente los reportes de ejecuciones sucesivas.

### ***Formulación del problema***

Las limitaciones técnicas de las herramientas disponibles, basadas en criterios fijos y determinísticos, aplicadas en el proceso de gestión de vulnerabilidades npm en proyectos JavaScript y Node.js comprometen la confidencialidad, integridad y disponibilidad de la información.

## **Objetivos**

### ***Objetivo general***

Desarrollar un sistema integrado [^3]con priorización contextual y optimización de actualizaciones en el proceso de gestión de vulnerabilidades npm en proyectos JavaScript y Node.js.

### ***Objetivos específicos***

- Diseñar la arquitectura del sistema integrado.

- Desarrollar la identificación de dependencias directas y transitivas.

- Desarrollar la detección y priorización contextual de vulnerabilidades.

- Desarrollar la optimización de actualizaciones.

- Desarrollar el seguimiento de la remediación de vulnerabilidades.

- Evaluar el sistema integrado.

## **Alcances**

- Se establecerá la arquitectura del sistema integrado a partir de los requerimientos funcionales y no funcionales. La arquitectura articulará tres componentes: una herramienta de línea de comandos (CLI), que se ejecuta en el equipo del desarrollador; un servicio central, que procesa y almacena los análisis; y una aplicación web, desde la que se consultan los resultados y se registra la remediación. Se definirán las funciones de análisis local, comunicación con el servicio central, procesamiento de información, optimización, almacenamiento y presentación, así como la forma en que intercambian información. También se establecerán las tecnologías, interfaces de comunicación y estructura de datos. El diseño se documentará con diagramas arquitectónicos, de componentes y de despliegue.

- La identificación de dependencias se realizará con una herramienta CLI que permita ejecutar el análisis desde el directorio de un proyecto JavaScript o Node.js. Se procesarán los archivos package.json y package-lock.json para identificar dependencias directas y transitivas, versiones resueltas y relaciones de incorporación. Cuando el archivo de bloqueo esté ausente, dañado o no corresponda al manifiesto del proyecto, se generarán advertencias y se indicarán las limitaciones del análisis.

- Se representarán los paquetes como nodos y sus relaciones de dependencia como aristas dirigidas. Se identificarán las rutas de incorporación, los niveles de profundidad y las relaciones entre dependencias directas y transitivas, para determinar cómo se incorporan los componentes vulnerables y qué paquete directo debe actualizarse para corregirlos.

- La CLI presentará en la terminal un resumen de los resultados con la cantidad de dependencias identificadas, las vulnerabilidades detectadas, sus niveles de prioridad y el conjunto de actualizaciones seleccionado. También permitirá transmitir los resultados al servicio central para su almacenamiento y seguimiento, sin requerir la carga del código fuente del proyecto.

- Para la detección de vulnerabilidades se consultarán GitHub Advisory Database, incluidos sus avisos revisados y no revisados, y OSV como fuentes principales de avisos de seguridad, y NVD como fuente complementaria cuando exista información verificable. Se correlacionarán el ecosistema, el identificador del paquete y la versión instalada con los rangos afectados y las versiones corregidas. Cada hallazgo indicará la fuente de la que proviene y si el aviso fue revisado. Los resultados sin correspondencia suficiente se clasificarán como no concluyentes o que requieren revisión manual, para evitar confirmar vulnerabilidades mediante asociaciones ambiguas.

- Para la priorización contextual se establecerá un mecanismo que considere la severidad técnica mediante CVSS, la probabilidad estimada de explotación proporcionada por EPSS, la presencia de la vulnerabilidad en el catálogo CISA KEV y características del proyecto, como el tipo de dependencia y su profundidad dentro del grafo. Se documentarán los criterios y las ponderaciones utilizados para determinar la prioridad de cada hallazgo.

- El valor de EPSS se obtendrá consultando la API pública de FIRST por identificador CVE y se utilizará como una estimación de la probabilidad de explotación durante los siguientes 30 días, no como una puntuación integral de riesgo. La presencia en CISA KEV se verificará contra el catálogo publicado por CISA y se considerará evidencia de explotación conocida. Las vulnerabilidades sin identificador CVE no contarán con valor EPSS ni con verificación en KEV, y se marcarán como sin dato. Ambos indicadores se interpretarán junto con la severidad y el contexto de la dependencia, sin asumir que representan por sí solos el riesgo particular del proyecto. La priorización resultante será un criterio propio del sistema y no se presentará como una puntuación oficial de CVSS.

- Se obtendrán del registro público de npm las versiones publicadas de cada paquete afectado y de los paquetes directos que lo incorporan, junto con los rangos de dependencias que declara cada versión. Con esta información se construirá un conjunto acotado de versiones candidatas por paquete, sobre el cual un modelo de programación lineal entera[^4] determinará el conjunto de actualizaciones de menor costo según el riesgo residual[^5], los cambios de versión mayor y la cantidad de paquetes modificados.

- El seguimiento de la remediación se realizará desde la aplicación web del sistema, que obtiene del servicio central los análisis enviados desde la CLI. La aplicación web permitirá registrar y administrar proyectos, consultar los resultados de los análisis recibidos, visualizar el grafo de dependencias y acceder al historial de ejecuciones. Se registrará el estado de remediación de cada hallazgo como pendiente, en atención, corregido o riesgo aceptado. Al recibir un nuevo análisis de un mismo proyecto, se comparará con el anterior para identificar las vulnerabilidades corregidas, las que persisten y las nuevas.

- Se generarán reportes técnicos y resumidos en español que incluyan información de dependencias, vulnerabilidades, prioridades, rutas de incorporación, versiones afectadas y actualizaciones seleccionadas, junto con las fuentes consultadas. También se permitirá establecer plazos objetivo para atender los hallazgos, registrar sus estados de cumplimiento y consultar el historial de las acciones de remediación. Para la validación del prototipo se establecerán inicialmente los siguientes plazos de referencia, configurables según la política de gestión adoptada:

**Tabla 6:** Plazos objetivo de remediación por prioridad

|  |  |
|:--:|:--:|
| **Prioridad** | **Plazo objetivo** |
| Crítica | Mitigación inicial en 24 horas y plan de corrección en 72 horas |
| Alta | 7 días |
| Media | 30 días |
| Baja | 90 días |

> Fuente: Elaboración propia 2026
>
> Estos tiempos constituyen criterios de gestión definidos para el proyecto y no se presentan como plazos universales establecidos por NIST, FIRST o CISA.

- La evaluación del sistema integrado se realizará en un entorno controlado. En este proyecto, un entorno controlado es un conjunto de proyectos npm de prueba preparados específicamente para la evaluación, cuyas dependencias directas y transitivas, versiones resueltas y vulnerabilidades se conocen antes de ejecutar cualquier herramienta. Los archivos package.json y package-lock.json de cada proyecto no se modificarán durante las pruebas. Todas las herramientas se ejecutarán en el mismo equipo, con la misma versión de Node.js y npm, y con los avisos de las fuentes consultados en la misma fecha, de modo que las diferencias en los resultados se deban a las herramientas y no a cambios en los proyectos o en las fuentes.

- Para cada proyecto de prueba se elaborará una lista de referencia con las vulnerabilidades que lo afectan. Cada aviso y su rango de versiones afectadas se verificarán manualmente antes de ejecutar las herramientas.

- Se evaluará la identificación de paquetes, la construcción del grafo, la correlación de versiones, la priorización contextual, la selección de actualizaciones, el funcionamiento de la CLI, la comunicación con el servicio central y el funcionamiento de la aplicación web.

- Los resultados de identificación del sistema, de npm audit y de OWASP Dependency-Check se evaluarán frente a la lista de referencia de cada proyecto con precisión, exhaustividad y F1[^6]. Se eligen estas dos herramientas porque se ejecutan de forma local, sin requerir una cuenta ni un token de API, y sin que el repositorio esté alojado en GitHub. Las actualizaciones seleccionadas por el modelo se compararán con las propuestas por npm audit fix según la cantidad de vulnerabilidades corregidas, los cambios de versión mayor y los paquetes modificados.

## **Límites** 

- El análisis se limitará a proyectos desarrollados con JavaScript y Node.js que utilicen el administrador de paquetes npm. No se contemplará el procesamiento de proyectos pertenecientes a otros ecosistemas o administradores de paquetes, como Python, Maven, Yarn, pnpm o Bun.

- Se procesarán archivos package-lock.json con *lockfileVersion*[^7] 2 y 3, generados por npm 7 o versiones posteriores. No se contemplará *lockfileVersion* 1 ni archivos de bloqueo de otros administradores de paquetes.

- La identificación completa del árbol de dependencias dependerá de la disponibilidad y consistencia del archivo package-lock.json. Cuando este archivo esté ausente, dañado o no corresponda al manifiesto del proyecto, se notificará la limitación y no se garantizará un inventario completo de dependencias transitivas.

- La identificación de vulnerabilidades se limitará a la información publicada en GitHub Advisory Database, OSV y NVD. Los avisos no revisados de GitHub Advisory Database que no tengan asignados el ecosistema npm y el paquete afectado no se correlacionarán de forma automática. No se identificarán vulnerabilidades de día cero[^8] ni fallos que todavía no hayan sido divulgados o incorporados en las fuentes consultadas.

- El sistema no detectará paquetes maliciosos ni consultará los avisos de tipo malware de GitHub Advisory Database u OSV. Los incidentes de este tipo descritos en los antecedentes se utilizan para ilustrar la propagación a través de dependencias transitivas.

- La evaluación de prioridad utilizará los datos publicados por las fuentes seleccionadas y los criterios contextuales definidos para el sistema. No representará una medición completa del riesgo organizacional ni garantizará la explotabilidad de una vulnerabilidad en la aplicación analizada.

- El modelo de optimización evaluará un conjunto acotado de versiones candidatas por paquete. La solución obtenida será la de menor costo dentro de ese conjunto y no considerará versiones fuera de él. Los pesos de los criterios se definirán para las pruebas y no se calibrarán con datos de proyectos en producción.

- El modelo seleccionará versiones de actualización de los paquetes; no propondrá el uso del campo overrides de package.json para forzar versiones de dependencias transitivas.

- El sistema no realizará inspección del código fuente, análisis estático de código, análisis dinámico, pruebas de penetración ni explotación de vulnerabilidades para comprobar su aprovechamiento en un entorno real.

- Las actualizaciones se seleccionarán a partir de la información de versiones afectadas, versiones corregidas y relaciones entre dependencias. No se garantizará que las actualizaciones seleccionadas sean completamente compatibles con el código fuente y el funcionamiento de cada proyecto.

- El sistema no modificará automáticamente los archivos package.json ni package-lock.json, ni instalará, actualizará o eliminará paquetes. La ejecución de las actualizaciones y la comprobación de compatibilidad serán responsabilidad del desarrollador.

- La evaluación de las actualizaciones no incluirá la ejecución automática de las pruebas funcionales propias de cada proyecto ni garantizará que las versiones seleccionadas mantengan su comportamiento original.

- La comunicación con el servicio central se limitará al envío de metadatos y resultados necesarios para el almacenamiento y seguimiento de los análisis. No se contempla la transmisión del código fuente completo de los proyectos.

- Los plazos objetivo de remediación serán configurables dentro de las políticas contempladas en el sistema. No constituirán certificaciones de cumplimiento normativo ni compromisos institucionales.

- La validación se limitará a un conjunto definido de proyectos npm de prueba, preparados con dependencias directas y transitivas vulnerables conocidas. Los resultados de precisión, exhaustividad y F1 serán válidos para ese conjunto y no se extrapolarán a otros proyectos, versiones de paquetes o vulnerabilidades del ecosistema npm.

## **Justificación** 

- La arquitectura integrada permitirá ejecutar el análisis en el equipo del desarrollador y centralizar los resultados en un servicio propio. El código fuente del proyecto no se transmitirá, y el historial de hallazgos no dependerá de la plataforma de un proveedor externo.

- La identificación de dependencias directas y transitivas permitirá conocer las rutas de incorporación de cada paquete y reconocer qué dependencia directa debe actualizarse para corregir una dependencia transitiva vulnerable.

- La detección de vulnerabilidades con los avisos de GitHub Advisory Database, OSV y NVD permitirá encontrar vulnerabilidades que no figuran en una única base de avisos, contrastar los rangos publicados por cada fuente y no considerar afectados los componentes cuyas versiones están fuera de los rangos vulnerables. La priorización contextual, al combinar esos avisos con CVSS, EPSS, CISA KEV y la posición de la dependencia en el grafo, permitirá atender las vulnerabilidades con explotación confirmada o con mayor probabilidad estimada de explotación antes que otras de igual severidad.

- La optimización de actualizaciones permitirá comparar alternativas antes de aplicarlas y elegir el conjunto de menor costo según el riesgo residual, los cambios de versión mayor y la cantidad de paquetes modificados. Así no será necesario aplicar la versión mínima corregida de cada paquete ni forzar cambios fuera de los rangos declarados.

- El seguimiento de la remediación, mediante el registro del estado de cada hallazgo y la comparación automática entre análisis, permitirá conocer qué vulnerabilidades fueron corregidas, cuáles persisten y cuáles son nuevas, sin comparar manualmente los reportes de cada ejecución. Los plazos objetivo y los reportes facilitarán el seguimiento de los hallazgos pendientes.

- La evaluación frente a npm audit y OWASP Dependency-Check, con listas de referencia verificadas manualmente, permitirá medir con precisión, exhaustividad y F1 la detección del sistema. También permitirá contrastar las actualizaciones seleccionadas por el modelo con las de npm audit fix según las vulnerabilidades corregidas, los cambios de versión mayor y los paquetes modificados.

[^1]: Debilidad propia de JavaScript en la que un atacante agrega o modifica propiedades del prototipo de un objeto. Todos los objetos que derivan de él heredan esas propiedades, por lo que el cambio alcanza partes de la aplicación a las que el atacante no tiene acceso directo. MITRE la cataloga como CWE-1321 \[96, 97\].

[^2]: Billetera de criptomonedas cuyo árbol de dependencias incorporaba event-stream \[8\].

[^3]: Un sistema es una combinación de elementos que interactúan, organizados para lograr uno o más propósitos declarados \[94\]. Un sistema integrado es aquel cuyos elementos, desarrollados por separado, se combinan y verifican para que funcionen correctamente como un todo \[95\]. En este proyecto, esos elementos son la herramienta de línea de comandos, el servicio central y la aplicación web, que comparten un mismo modelo de datos.

[^4]: Modelo matemático que minimiza o maximiza una función lineal con variables que solo toman valores enteros; véase la sección 2.8.1 \[76\].

[^5]: Porción del riesgo que permanece después de aplicar los controles o contramedidas \[2\].

[^6]: Métricas que comparan los resultados de un sistema con una lista de referencia; véase la sección 2.9.4 \[81\].

[^7]: Campo de package-lock.json que indica la versión de su formato; véase la sección 2.6.2 \[6\].

[^8]: Vulnerabilidad que no es conocida previamente. Un ataque de día cero es el que la aprovecha \[98\].
