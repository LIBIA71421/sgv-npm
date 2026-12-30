<img src="media/image1.png" style="width:5.64583in;height:2.13542in" alt="colores-horizontal-NAC-1024x768" />

**Departamento de Ingeniería y Ciencias Exactas**

**Carrera de Ingeniería de Sistemas**

**Sistema integrado con priorización contextual y optimización de actualizaciones en el proceso de gestión de vulnerabilidades npm en proyectos JavaScript y Node.js**

*Proyecto de Grado de Licenciatura en Ingeniería de Sistemas*

**Libia Nataly Roman Arevalo**

\
Cochabamba - Bolivia\
Diciembre de 2026

**ÍNDICE GENERAL**

[**INTRODUCCIÓN 5**](#introducción)

[**1. MARCO CONTEXTUAL 6**](#marco-contextual)

> [**1.1. Antecedentes 6**](#antecedentes)
>
> [***1.1.1. Antecedentes organizacionales 6***](#antecedentes-organizacionales)
>
> [***1.1.2. Antecedentes tecnológicos 14***](#antecedentes-tecnológicos)
>
> [**1.2. Problema 18**](#problema)
>
> [***1.2.1. Situación problemática 18***](#situación-problemática)
>
> [***1.2.2. Formulación del problema 18***](#formulación-del-problema)
>
> [**1.3. Objetivos 19**](#objetivos)
>
> [***1.3.1. Objetivo general 19***](#objetivo-general)
>
> [***1.3.2. Objetivos específicos 19***](#objetivos-específicos)
>
> [**1.4. Alcances 19**](#alcances)
>
> [**1.5. Límites** ***23***](#límites)
>
> [**1.6. Justificación 24**](#justificación)

[**2. MARCO TEÓRICO 26**](#marco-teórico)

> [**2.1. Arquitectura de** ***software*** **26**](#conclusiones-y-recomendaciones)
>
> [***2.1.1. Arquitectura cliente-servidor 26***](#conclusiones-y-recomendaciones)
>
> [***2.1.2. Arquitectura en capas y partición por dominio 28***](#conclusiones-y-recomendaciones)
>
> [***2.1.3. Modelo C4 29***](#conclusiones-y-recomendaciones)
>
> [***2.1.4. Comunicación REST*** **29**](#conclusiones-y-recomendaciones)
>
> [**2.2. Metodología de desarrollo 31**](#conclusiones-y-recomendaciones)
>
> [***2.2.1. Metodologías ágiles 31***](#metodologías-ágiles)
>
> [***2.2.2. Programación Extrema XP 32***](#programación-extrema-xp)
>
> [**2.3. Tecnologías de** ***backend*** **34**](#conclusiones-y-recomendaciones)
>
> [***2.3.1. Node.js 26 LTS 34***](#node.js-26-lts)
>
> [***2.3.2. TypeScript 6 34***](#typescript-6)
>
> [***2.3.3. NestJS 12 35***](#nestjs-12)
>
> [***2.3.4. Prisma ORM 7 35***](#prisma-orm-7)
>
> [***2.3.5. HiGHS y highs-js 36***](#highs-y-highs-js)
>
> [***2.3.6. @npmcli/arborist y semver 36***](#npmcliarborist-y-semver)
>
> [***2.3.7. Commander.js 37***](#commander.js)
>
> [**2.4. Tecnologías de** ***frontend*** **37**](#conclusiones-y-recomendaciones)
>
> [***2.4.1. React 19.3 37***](#react-19.3)
>
> [***2.4.2. Vite 8 37***](#vite-8)
>
> [***2.4.3. Cytoscape.js 38***](#cytoscape.js)
>
> [**2.5. Tecnología de base de datos 38**](#conclusiones-y-recomendaciones)
>
> [***2.5.1. PostgreSQL 18 38***](#postgresql-18)
>
> [***2.5.2. Docker y Docker Compose 39***](#docker-y-docker-compose)
>
> [**2.6. Gestión de vulnerabilidades en dependencias npm 39**](#conclusiones-y-recomendaciones)
>
> [***2.6.1. Cadena de suministro de software y SSDF 39***](#conclusiones-y-recomendaciones)
>
> [***2.6.2. Ecosistema npm (package.json, package-lock, versionado semántico, dependencias transitivas) 40***](#conclusiones-y-recomendaciones)
>
> [***2.6.3. Grafo de dependencias y SBOM (CycloneDX)*** **41**](#conclusiones-y-recomendaciones)
>
> [**2.7. Fuentes de avisos y priorización 42**](#conclusiones-y-recomendaciones)
>
> [***2.7.1. CVE, NVD, OSV y GitHub Advisory 42***](#conclusiones-y-recomendaciones)
>
> [***2.7.2. CVSS 42***](#conclusiones-y-recomendaciones)
>
> [***2.7.3. EPSS 43***](#conclusiones-y-recomendaciones)
>
> [***2.7.4. Catálogo KEV 44***](#conclusiones-y-recomendaciones)
>
> [***2.7.5. Priorización contextual*** **44**](#conclusiones-y-recomendaciones)
>
> [**2.8. Optimización para la selección de actualizaciones 45**](#conclusiones-y-recomendaciones)
>
> [***2.8.1. Optimización combinatoria y programación lineal entera 45***](#conclusiones-y-recomendaciones)
>
> [***2.8.2. Optimización multicriterio y método de la suma ponderada 45***](#conclusiones-y-recomendaciones)
>
> [***2.8.3. Método de resolución*** **46**](#conclusiones-y-recomendaciones)
>
> [**2.9. Pruebas de** ***software*** **46**](#conclusiones-y-recomendaciones)
>
> [***2.9.1. Pruebas unitarias 47***](#conclusiones-y-recomendaciones)
>
> [***2.9.2. Pruebas de integración 47***](#conclusiones-y-recomendaciones)
>
> [***2.9.3. Pruebas funcionales 47***](#conclusiones-y-recomendaciones)
>
> [***2.9.4. Pruebas controladas y métricas de evaluación 47***](#pruebas-controladas-y-métricas-de-evaluación)

[**3. MARCO METODOLÓGICO 49**](#conclusiones-y-recomendaciones)

> [**3.1. Adaptación de la metodología XP al proyecto 49**](#conclusiones-y-recomendaciones)
>
> [**3.2. Planificación del desarrollo 51**](#planificación-del-desarrollo)

[**4. INGENIERÍA DEL PROYECTO 55**](#conclusiones-y-recomendaciones)

> [**4.1. Arquitectura del sistema 55**](#arquitectura-del-sistema)
>
> [***4.1.1. Atributos de calidad priorizados 55***](#atributos-de-calidad-priorizados)
>
> [***4.1.2. Arquitectura de despliegue 57***](#conclusiones-y-recomendaciones)
>
> [***4.1.3. Arquitectura de estructura interna 60***](#conclusiones-y-recomendaciones)
>
> [***4.1.4. Arquitectura de comunicación 65***](#conclusiones-y-recomendaciones)
>
> [***4.1.5. Modelo de datos 68***](#conclusiones-y-recomendaciones)
>
> [***4.1.6. Diagramas C4 (niveles 1, 2 y 3)*** **71**](#conclusiones-y-recomendaciones)
>
> [**4.2. Desarrollo de la identificación de dependencias directas y transitivas 75**](#conclusiones-y-recomendaciones)
>
> [***4.2.1. Historias de usuario y casos de uso 75***](#historias-de-usuario-y-casos-de-uso)
>
> [***4.2.2. Estructura lógica de la herramienta CLI 76***](#estructura-lógica-de-la-herramienta-cli)
>
> [***4.2.3. Lectura del manifiesto y del lockfile 77***](#lectura-del-manifiesto-y-del-lockfile)
>
> [***4.2.4. Construcción del grafo, rutas y profundidad 80***](#construcción-del-grafo-rutas-y-profundidad)
>
> [***4.2.5. Envío del análisis al servicio central 81***](#envío-del-análisis-al-servicio-central)
>
> [***4.2.6. Presentación del resumen en la terminal 83***](#presentación-del-resumen-en-la-terminal)
>
> [***4.2.7. Pruebas 84***](#pruebas)
>
> [**4.3. Desarrollo de la detección y priorización contextual de vulnerabilidades 87**](#conclusiones-y-recomendaciones)
>
> [***4.3.1. Historias de usuario y casos de uso 87***](#historias-de-usuario-y-casos-de-uso-1)
>
> [***4.3.2. Estructura lógica de los módulos 88***](#estructura-lógica-de-los-módulos)
>
> [***4.3.3. Integración de las fuentes de avisos e indicadores 90***](#integración-de-las-fuentes-de-avisos-e-indicadores)
>
> [***4.3.4. Correlación de alias y rangos de versiones 92***](#correlación-de-alias-y-rangos-de-versiones)
>
> [***4.3.5. Cálculo de la prioridad contextual 94***](#cálculo-de-la-prioridad-contextual)
>
> [***4.3.6. Diseño incremental de la base de datos 98***](#diseño-incremental-de-la-base-de-datos)
>
> [***4.3.7. Pruebas 100***](#pruebas-1)
>
> [**4.4. Desarrollo de la optimización de actualizaciones 102**](#conclusiones-y-recomendaciones)
>
> [***4.4.1. Historias de usuario y casos de uso 102***](#historias-de-usuario-y-casos-de-uso-2)
>
> [***4.4.2. Versiones candidatas y restricciones de compatibilidad 103***](#versiones-candidatas-y-restricciones-de-compatibilidad)
>
> [***4.4.3. Formulación e implementación del modelo 105***](#formulación-e-implementación-del-modelo)
>
> [***4.4.4. Comparación con un criterio fijo 110***](#comparación-con-un-criterio-fijo)
>
> [***4.4.5. Pruebas 111***](#pruebas-2)
>
> [**4.5. Desarrollo del seguimiento de la remediación de vulnerabilidades 113**](#conclusiones-y-recomendaciones)
>
> [***4.5.1. Historias de usuario y casos de uso 113***](#historias-de-usuario-y-casos-de-uso-3)
>
> [***4.5.2. Gestión de usuarios y proyectos 113***](#gestión-de-usuarios-y-proyectos)
>
> [***4.5.3. Estados de remediación y comparación de análisis 113***](#estados-de-remediación-y-comparación-de-análisis)
>
> [***4.5.4. Plazos objetivo y reportes 113***](#plazos-objetivo-y-reportes)
>
> [***4.5.5. Pruebas 113***](#pruebas-3)
>
> [**4.6. Evaluación del sistema integrado 113**](#conclusiones-y-recomendaciones)
>
> [***4.6.1. Entorno y proyectos de prueba 113***](#entorno-y-proyectos-de-prueba)
>
> [***4.6.2. Métricas de evaluación 113***](#métricas-de-evaluación)
>
> [***4.6.3. Comparación con npm audit y OWASP Dependency-Check 113***](#comparación-con-npm-audit-y-owasp-dependency-check)
>
> [***4.6.4. Resultados y discusión 113***](#resultados-y-discusión)

[**5. CONCLUSIONES Y RECOMENDACIONES 114**](#conclusiones-y-recomendaciones)

> [**5.1. Conclusiones 114**](#conclusiones)
>
> [**5.2. Recomendaciones 114**](#recomendaciones)

[**BIBLIOGRAFÍA 115**](#bibliografía)

[**ANEXOS 123**](#anexos)

> [**Anexo 1. Ruta de incorporación de una dependencia transitiva vulnerable 123**](#anexo-1.-ruta-de-incorporación-de-una-dependencia-transitiva-vulnerable)
>
> [**Anexo 2. Avisos del ecosistema npm en GitHub Advisory Database según su tipo 124**](#anexo-2.-avisos-del-ecosistema-npm-en-github-advisory-database-según-su-tipo)
>
> [**Anexo 3. Reporte de npm audit sobre el proyecto de prueba 126**](#anexo-3.-reporte-de-npm-audit-sobre-el-proyecto-de-prueba)

\
=

**INTRODUCCIÓN**\
=================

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

# **MARCO TEÓRICO**

## **Arquitectura de *software***

Sommerville define el diseño arquitectónico como la actividad que establece cómo debe organizarse un sistema de *software* y cuál es su estructura general, es decir, sus componentes principales y las relaciones entre ellos \[65\]. Richards y Ford precisan que la arquitectura de un sistema reúne cuatro elementos: la estructura, que corresponde al estilo arquitectónico; las características de arquitectura, que son los atributos de calidad que el sistema debe cumplir, como la escalabilidad, la confiabilidad o la facilidad de prueba; las decisiones de arquitectura, que fijan las reglas con que se construye; y los principios de diseño, que orientan esas decisiones sin imponerlas \[60\].

Los mismos autores clasifican los estilos arquitectónicos según su forma de despliegue \[60\]:

- **Monolíticos:** todo el código se despliega como una sola unidad.

- **Distribuidos:** el sistema se compone de varias unidades de despliegue que se comunican mediante protocolos de acceso remoto.

Los estilos distribuidos favorecen la escalabilidad y la disponibilidad, pero agregan los problemas de la comunicación por red. Richards y Ford los resumen en las falacias de la computación distribuida, supuestos falsos que suelen hacerse al diseñar estos sistemas: que la red es confiable, que la latencia es cero, que el ancho de banda es infinito, que la red es segura, que la topología no cambia, que existe un solo administrador, que el transporte no tiene costo y que la red es homogénea \[60\]. Un ejemplo de estilo distribuido es la arquitectura de microservicios, en la que cada servicio corresponde a un área funcional delimitada, se despliega por separado y gestiona sus propios datos. Este aislamiento facilita desplegar y escalar cada servicio, a cambio de una mayor complejidad y un mayor costo de operación \[60\]. Por ello, los autores recomiendan elegir el estilo según las características que el sistema debe priorizar, ya que cada estilo favorece unas a costa de otras \[60\].

### ***Arquitectura cliente-servidor***

La arquitectura cliente-servidor organiza un sistema como un conjunto de servicios: cada servicio lo proporciona un servidor, y los clientes son los programas que utilizan esos servicios y acceden a los servidores para obtenerlos \[65\]. La especificación de HTTP define ambos papeles a partir de la conexión: un cliente es un programa que establece una conexión para enviar solicitudes, y un servidor es un programa que acepta conexiones para atender esas solicitudes con respuestas \[63\]. Los términos se refieren al papel que cumple un programa en una conexión determinada, de modo que un mismo programa puede actuar como cliente en una comunicación y como servidor en otra \[63\].

Según Sommerville, el modelo tiene tres componentes principales \[65\]:

- **Servidores:** ofrecen servicios a otros componentes; por ejemplo, un servidor de archivos, de impresión o de base de datos.

- **Clientes:** solicitan los servicios que ofrecen los servidores. Pueden ejecutarse varias instancias de un mismo programa cliente al mismo tiempo, en distintos equipos.

- **Red:** permite que los clientes accedan a los servicios.

La relación entre clientes y servidores es asimétrica. Los clientes deben conocer los servidores disponibles y los servicios que ofrecen, mientras que los servidores no necesitan conocer la identidad de los clientes ni cuántos acceden a sus servicios \[65\]. La comunicación sigue un esquema de solicitud y respuesta, en el que el cliente inicia cada intercambio y el servidor responde \[63\].

Fielding identifica la separación de responsabilidades como el principio de esta arquitectura. Al separar la interfaz de usuario del almacenamiento de los datos, la interfaz puede llevarse a distintas plataformas y los servidores se simplifican, lo que mejora la escalabilidad; además, clientes y servidores pueden evolucionar de forma independiente \[61\]. Sommerville agrega otros beneficios \[65\]:

- Los servidores pueden distribuirse en la red y replicarse cuando la carga del sistema varía.

- Una funcionalidad general queda disponible para todos los clientes, sin que cada uno deba implementarla.

- Los datos de una base compartida pueden consultarse desde distintas ubicaciones.

El mismo autor señala tres limitaciones \[65\]: cada servicio es un punto único de falla, expuesto a ataques de denegación de servicio o a fallos del servidor; el rendimiento puede ser impredecible, porque depende de la red además del sistema; y pueden surgir problemas de administración cuando los servidores pertenecen a organizaciones distintas.

### ***Arquitectura en capas y partición por dominio***

La arquitectura en capas organiza los componentes de una aplicación en niveles horizontales, cada uno con una responsabilidad definida. Richards y Ford describen cuatro capas habituales \[60\]:

- **Presentación:** gestiona la interfaz y la interacción con el usuario.

- **Negocio:** aplica las reglas del dominio.

- **Persistencia:** accede a los datos.

- **Base de datos:** almacena la información.

Cuando las capas son cerradas, una solicitud debe atravesarlas en orden, sin saltarse ninguna. Esta restricción produce lo que los autores llaman capas de aislamiento: un cambio en una capa no afecta a las demás mientras se conserve la forma en que se comunican \[60\]. Entre los beneficios del estilo se encuentran su simplicidad y su bajo costo. Entre sus limitaciones, que cualquier cambio exige volver a desplegar toda la aplicación y el antipatrón de sumidero, en el que las solicitudes atraviesan capas que no realizan ningún procesamiento \[60\].

Richards y Ford distinguen además dos formas de agrupar los componentes de un sistema \[60\]:

- **Partición técnica:** agrupa los componentes por su función técnica, como en las capas de presentación, negocio y persistencia. Un cambio en un área del negocio suele recorrer todas las capas.

- **Partición por dominio:** agrupa los componentes por área funcional o flujo de trabajo, con un enfoque inspirado en el diseño guiado por el dominio. La estructura del código se asemeja a la del negocio y facilita una eventual migración a una arquitectura distribuida.

Ambas formas pueden combinarse: una aplicación puede dividirse primero en módulos por dominio y organizar después cada módulo en capas.

### ***Modelo C4***

El modelo C4, propuesto por Simon Brown, es un enfoque para representar la arquitectura de *software* mediante diagramas. No define una arquitectura, sino una forma de describirla con un conjunto de abstracciones jerárquicas, y es independiente de la notación y de las herramientas que se utilicen \[62\]. Sus abstracciones son las siguientes \[62\]:

- **Persona:** usuario del sistema.

- **Sistema de *software*:** el nivel más alto de abstracción; entrega valor a sus usuarios.

- **Contenedor:** aplicación o almacén de datos que debe estar en ejecución para que el sistema funcione, como una aplicación web, una aplicación de línea de comandos o una base de datos. El término no equivale a un contenedor de Docker.

- **Componente:** agrupación de funcionalidades dentro de un contenedor, con una interfaz definida.

- **Código:** clases, funciones o tablas que implementan un componente.

A cada abstracción corresponde un nivel de diagrama: contexto del sistema, contenedores, componentes y código. El nivel de código es opcional y suele generarse con herramientas. Estos diagramas se complementan con otros de apoyo: el panorama de sistemas, los diagramas dinámicos y los de despliegue \[62\]. Su autor compara los niveles con acercar o alejar un mapa: el diagrama de contexto muestra cómo encaja el sistema en su entorno, el de contenedores muestra sus aplicaciones y almacenes de datos, y el de componentes detalla el interior de un contenedor. De este modo, cada audiencia puede consultar la arquitectura con el nivel de detalle que necesita \[62\].

### ***Comunicación REST***

REST (Representational State Transfer) es el estilo arquitectónico que Fielding definió para los sistemas hipermedia distribuidos a partir de un conjunto de restricciones \[61\]:

- **Cliente-servidor:** separa las responsabilidades de la interfaz y del almacenamiento de datos.

- **Sin estado:** cada solicitud contiene toda la información necesaria para comprenderla, sin depender de un contexto almacenado en el servidor.

- **Caché:** las respuestas indican si pueden reutilizarse en solicitudes posteriores.

- **Interfaz uniforme:** se compone de la identificación de recursos, la manipulación de recursos mediante representaciones, los mensajes autodescriptivos y la hipermedia como motor del estado de la aplicación.

- **Sistema en capas:** cada componente solo ve la capa con la que interactúa directamente.

- **Código bajo demanda:** restricción opcional que permite al servidor extender la funcionalidad del cliente enviándole código ejecutable.

En REST, un recurso es cualquier información que puede nombrarse, como un documento o una colección de datos, y se identifica mediante un URI. Los componentes no intercambian el recurso, sino representaciones de su estado \[61\].

Fielding explica los beneficios de estas restricciones. La comunicación sin estado mejora la visibilidad, porque basta una solicitud para entender su propósito; la confiabilidad, porque facilita recuperarse de fallos parciales; y la escalabilidad, porque el servidor no conserva estado entre solicitudes y libera sus recursos con rapidez. Su costo es un posible menor rendimiento de la red, porque cada solicitud repite información. La interfaz uniforme simplifica la arquitectura y hace visibles las interacciones, a cambio de transferir la información en una forma estandarizada y no en la más eficiente para cada aplicación \[61\].

Sobre HTTP, la RFC 9110 define la semántica de los métodos de solicitud y distingue dos propiedades. Un método es seguro cuando su semántica es de solo lectura, es decir, el cliente no solicita ningún cambio de estado en el servidor. Un método es idempotente cuando el efecto previsto de varias solicitudes idénticas es el mismo que el de una sola \[63\]. Los métodos más utilizados son los siguientes \[63\]:

- **GET:** obtiene una representación actual del recurso. Es seguro e idempotente.

- **POST:** pide al servidor que procese la representación enviada según la semántica propia del recurso, por ejemplo, para registrar un elemento nuevo. No es seguro ni idempotente.

- **PUT:** crea o reemplaza el estado del recurso con la representación enviada. No es seguro, pero sí idempotente.

- **DELETE:** elimina la asociación entre el recurso y su funcionalidad actual. No es seguro, pero sí idempotente.

La misma especificación agrupa los códigos de estado de las respuestas en cinco clases: informativas (1xx), de éxito (2xx), de redirección (3xx), de error del cliente (4xx) y de error del servidor (5xx) \[63\]. Entre ellos, el código 202 indica que la solicitud fue aceptada para su procesamiento, pero que este todavía no ha terminado; el 401, que la solicitud carece de credenciales de autenticación válidas; el 409, que la solicitud entra en conflicto con el estado actual del recurso; el 413, que el contenido supera el tamaño que el servidor está dispuesto a procesar; y el 422, que el servidor comprende el tipo y la sintaxis del contenido, pero no puede procesar las instrucciones que contiene \[63\].

## **Metodología de desarrollo** 

Sommerville define un proceso de *software* como un conjunto de actividades relacionadas que conducen a la producción de un sistema de *software*, y señala cuatro actividades fundamentales: especificación, diseño e implementación, validación y evolución \[65\]. Los procesos se diferencian por la forma de organizar esas actividades. En los procesos dirigidos por un plan, todas las actividades se planifican de antemano y el avance se mide contra ese plan; en los procesos ágiles, la planificación es incremental y resulta más sencillo ajustar el proceso a los cambios en los requisitos \[65\].

### ***Metodologías ágiles***

El Manifiesto Ágil, publicado en 2001 por diecisiete desarrolladores, establece cuatro valores: los individuos y sus interacciones sobre los procesos y las herramientas, el *software* funcionando sobre la documentación extensiva, la colaboración con el cliente sobre la negociación contractual y la respuesta ante el cambio sobre el seguimiento de un plan \[64\]. Los acompañan doce principios, entre ellos satisfacer al cliente mediante la entrega temprana y continua de *software* valioso, aceptar cambios en los requisitos incluso en etapas avanzadas, entregar *software* funcionando con frecuencia, en plazos de semanas a meses, y considerar el *software* funcionando como la principal medida de avance \[64\].

Según Sommerville, los métodos ágiles son métodos de desarrollo incremental que buscan entregar *software* con rapidez: los incrementos son pequeños, se publican versiones nuevas con frecuencia y el cliente participa en el proceso para dar retroalimentación sobre los requisitos \[65\].

Scrum es uno de los marcos ágiles más difundidos. Su guía define un equipo formado por un dueño de producto, un Scrum Master y los desarrolladores, normalmente de diez personas o menos. El trabajo se organiza en sprints de duración fija, de un mes o menos, que contienen los demás eventos: la planificación del sprint, la reunión diaria de quince minutos, la revisión del sprint y la retrospectiva. Sus artefactos son la lista del producto, la lista del sprint y el incremento \[67\].

### ***Programación Extrema (XP)***

La Programación Extrema (XP, Extreme Programming) es una metodología ágil propuesta por Kent Beck que se centra en las prácticas de ingeniería con que se desarrolla el *software*. En la segunda edición de su obra, Beck y Andres la organizan en tres niveles: valores, principios y prácticas \[66\].

- **Valores:** comunicación, simplicidad, retroalimentación, coraje y respeto. Orientan las decisiones del equipo.

- **Principios:** catorce criterios que relacionan los valores con las prácticas, entre ellos la mejora continua, la reflexión, el flujo, la calidad, los pasos pequeños y la responsabilidad aceptada.

- **Prácticas:** acciones concretas que el equipo realiza en su trabajo diario.

Las prácticas se dividen en primarias, que pueden aplicarse de forma independiente y producen una mejora inmediata, y corolarias, que resultan difíciles de aplicar sin haber adoptado antes las primarias \[66\]. La Tabla 7 describe las prácticas primarias.

**Tabla 7:** Prácticas primarias de XP

|  |  |
|:--:|:--:|
| **Práctica** | **Descripción** |
| Sentarse juntos | Desarrollar en un espacio común que facilite la comunicación |
| Equipo completo | Incluir en el equipo a personas con todas las habilidades necesarias |
| Espacio de trabajo informativo | Mostrar en el lugar de trabajo el estado del proyecto, por ejemplo, con las historias en un tablero |
| Trabajo con energía | Trabajar solo las horas en que se puede ser productivo |
| Programación en parejas | Escribir el código de producción entre dos personas en un mismo equipo |
| Historias | Planificar mediante unidades de funcionalidad visibles para el cliente |
| Ciclo semanal | Planificar el trabajo de cada semana, eligiendo las historias y escribiendo primero sus pruebas automáticas |
| Ciclo trimestral | Planificar cada trimestre los temas y las historias que se abordarán |
| Holgura | Incluir tareas de menor prioridad que pueden descartarse si surgen retrasos |
| Compilación en diez minutos | Construir el sistema y ejecutar todas las pruebas en no más de diez minutos |
| Integración continua | Integrar y probar los cambios después de no más de un par de horas de trabajo |
| Programación con pruebas primero | Escribir una prueba automatizada que falle antes de modificar el código |
| Diseño incremental | Invertir cada día en el diseño, ajustándolo a las necesidades del momento |

Fuente: Elaboración propia en base a \[66\] 2026

Las prácticas corolarias son la participación real del cliente, el despliegue incremental, la continuidad del equipo, la reducción de equipos, el análisis de causa raíz, el código compartido, el código y las pruebas como únicos artefactos permanentes, la base de código única, el despliegue diario, el contrato de alcance negociado y el pago por uso \[66\].

Las historias de usuario son el medio con que XP expresa los requisitos. Cohn las describe en tres partes: una descripción escrita, que sirve para planificar y como recordatorio; las conversaciones sobre la historia, que precisan sus detalles; y las pruebas, que documentan esos detalles y permiten saber cuándo la historia está terminada \[84\]. El mismo autor recoge los criterios INVEST para evaluar una buena historia: independiente, negociable, valiosa para el usuario, estimable, pequeña y comprobable mediante pruebas \[84\].

## **Tecnologías de *backend***

Esta sección describe las tecnologías del lado del servidor y de la línea de comandos: el entorno de ejecución, el lenguaje, el *framework* de servidor, el acceso a datos, el resolvedor de optimización y las bibliotecas para analizar dependencias y construir interfaces de línea de comandos.

### ***Node.js 26 LTS***

Node.js es un entorno de ejecución de JavaScript de código abierto y multiplataforma que ejecuta el motor V8 fuera del navegador \[7\]. Una aplicación de Node.js se ejecuta en un solo proceso, sin crear un hilo nuevo por cada solicitud. Sus operaciones de entrada y salida son asíncronas: cuando una tarea debe esperar, por ejemplo, la lectura de un archivo o la respuesta de un servicio de red, el proceso no se bloquea, sino que atiende otras tareas y retoma la primera cuando la respuesta está disponible. Esto permite atender miles de conexiones simultáneas con un solo servidor \[7\]. Node.js incluye npm como administrador de paquetes \[7\].

Cada versión mayor de Node.js pasa primero por una fase denominada Current. Las versiones pares pasan después a una fase de soporte a largo plazo (LTS), que es la recomendada para aplicaciones en producción \[39\]. Node.js 26 apareció en mayo de 2026 y, desde octubre de ese año, la tabla oficial de versiones lo muestra con estado LTS \[39\].

### ***TypeScript 6***

TypeScript es un lenguaje que extiende JavaScript con anotaciones de tipos estáticos. Su compilador verifica que cada valor corresponda al tipo declarado y genera código JavaScript que puede ejecutarse en Node.js o en el navegador. Los tipos se eliminan al compilar, por lo que no afectan la ejecución, y los errores de tipo se detectan antes de ejecutar el programa \[40\]. Los tipos también permiten que los editores ofrezcan autocompletado y señalen errores mientras se escribe el código \[40\].

Microsoft publicó TypeScript 6.0 en marzo de 2026 como la última versión basada en el compilador escrito en JavaScript, concebida como transición hacia la versión 7.0, cuyo compilador fue reescrito en Go \[41\].

### ***NestJS 12*** 

NestJS es un *framework* para construir aplicaciones del lado del servidor con Node.js, desarrollado con TypeScript. Por defecto se apoya en Express como plataforma HTTP y también admite Fastify \[42\]. Organiza una aplicación con los siguientes elementos \[42\]:

- **Módulos:** agrupan los componentes de una misma funcionalidad.

- **Controladores:** reciben las solicitudes HTTP y devuelven las respuestas.

- **Proveedores:** contienen la lógica de negocio, como los servicios y los repositorios.

- **Guardias, tubos e interceptores:** deciden si una solicitud puede atenderse, validan y transforman los datos de entrada, y agregan lógica antes o después de cada solicitud.

Las dependencias entre componentes se resuelven por inyección de dependencias: cada clase declara los servicios que necesita y el *framework* se los proporciona al crearla \[42\]. Así, un componente puede sustituirse por otro con la misma interfaz, por ejemplo, durante las pruebas. Con la versión 12, los paquetes principales del *framework* se distribuyen como módulos ECMAScript, se incorpora la validación mediante esquemas compatibles con Standard Schema y el entorno mínimo pasa a ser Node.js 20.19 o 22.12 \[43\].

### ***Prisma ORM 7*** 

Prisma es un mapeador objeto-relacional (ORM) para Node.js y TypeScript \[44\]. Se compone de tres elementos:

- **Esquema:** archivo en el que se declaran la conexión a la base de datos y los modelos de datos.

- **Prisma Client:** cliente generado a partir del esquema, con tipos que corresponden a las tablas de la base de datos.

- **Prisma Migrate:** herramienta que genera y aplica migraciones SQL versionadas a partir de los cambios del esquema.

Como el cliente se genera a partir del esquema, los tipos del código y la estructura de la base de datos se mantienen sincronizados. Para las consultas que el cliente no expresa, Prisma permite enviar sentencias SQL directas \[44\]. En la versión 7, el cliente prescinde del motor escrito en Rust, y la conexión con PostgreSQL se realiza mediante un adaptador del controlador de la base de datos, como @prisma/adapter-pg \[44\].

### ***HiGHS y highs-js*** 

HiGHS es un *software* de código abierto para optimización lineal que resuelve modelos de programación lineal (LP), de programación entera mixta (MIP) y de programación cuadrática (QP). Se distribuye bajo licencia MIT \[46\] y fue desarrollado en el grupo de Optimización e Investigación Operativa de la Universidad de Edimburgo \[48\]. Entre sus resolvedores de programación lineal se encuentra una versión paralela del método símplex dual revisado \[47\]. MATLAB y SciPy lo incorporan como resolvedor predeterminado de problemas LP y MIP \[48\].

El paquete highs-js compila HiGHS a WebAssembly y lo expone como una biblioteca de JavaScript para programación lineal entera mixta, por lo que puede ejecutarse dentro de Node.js o del navegador sin instalar programas adicionales \[49\].

### ***@npmcli/arborist y semver*** 

Arborist es la biblioteca que utiliza npm para inspeccionar y administrar árboles de dependencias; su código se mantiene dentro del repositorio del npm CLI \[50\]. Representa un proyecto como un grafo lógico de dependencias superpuesto a la estructura de carpetas \[50\]:

- **Nodos:** cada nodo es un paquete en una ubicación, con su nombre, su versión y marcas que indican si es de desarrollo, opcional o extraño.

- **Aristas:** cada arista va del paquete que declara una dependencia al que la satisface, e indica el rango solicitado y el tipo de dependencia: prod, dev, optional, peer, peerOptional o workspace. Una arista se marca como faltante (MISSING) cuando no existe un paquete que la satisfaga, y como inválida (INVALID) cuando el paquete existente no cumple el rango.

Arborist ofrece cuatro operaciones principales: loadActual, que lee el árbol instalado en node_modules; loadVirtual, que lo construye a partir del archivo de bloqueo, sin necesidad de node_modules; buildIdealTree, que calcula el árbol que debería instalarse; y reify, que modifica el disco para que coincida con ese árbol \[50\].

Por su parte, node-semver es la implementación del versionado semántico que utiliza npm \[51\]. Compara versiones y determina si una versión satisface un rango, conforme a la especificación de versionado semántico \[34\]. Sus rangos combinan comparadores como \<, \<=, \> y \>=: los comparadores separados por espacios deben cumplirse todos, y los conjuntos separados por \|\| son alternativas. También admite abreviaturas: \~1.2.3 equivale a \>=1.2.3 \<1.3.0, y ^1.2.3 a \>=1.2.3 \<2.0.0 \[51\]. Por defecto, una versión preliminar, como 1.2.5-rc.1, solo satisface un rango que mencione una versión preliminar con los mismos números; la opción includePrerelease elimina esa restricción \[51\].

### ***Commander.js***

Commander.js es una biblioteca para construir interfaces de línea de comandos en Node.js. Permite declarar comandos, subcomandos, opciones y argumentos; interpreta los argumentos con que se invoca el programa; valida los valores recibidos; y genera automáticamente los mensajes de ayuda y de error \[52\].

## **Tecnologías de *frontend***

### ***React 19.3***

React es una biblioteca de JavaScript para construir interfaces de usuario a partir de componentes: funciones que reciben datos y describen la parte de la interfaz que les corresponde. Los componentes se combinan para formar pantallas completas y pueden reutilizarse. Cada componente puede tener un estado propio, y cuando ese estado o los datos que recibe cambian, React actualiza solo los elementos afectados de la pantalla \[53\].

### ***Vite 8*** 

Vite es una herramienta de construcción para aplicaciones web con dos partes: un servidor de desarrollo, que entrega el código fuente como módulos de JavaScript a medida que el navegador los solicita y aplica los cambios sin recargar la página, y un proceso de compilación, que genera archivos estáticos optimizados para producción \[54\]. La versión 8 se estabilizó en marzo de 2026; desde ella, Rolldown, un empaquetador escrito en Rust, reemplaza a la combinación de esbuild y Rollup que la herramienta utilizaba antes \[54\].

Los archivos estáticos que genera Vite pueden publicarse con cualquier servidor web. Nginx es un servidor HTTP que también puede actuar como proxy inverso, es decir, recibir las solicitudes de los clientes y reenviarlas a otros servidores \[86\].

### ***Cytoscape.js*** 

Cytoscape.js es una biblioteca de teoría de grafos de código abierto escrita en JavaScript, desarrollada en la Universidad de Toronto \[55\]. Reúne dos funciones: la visualización interactiva de grafos en el navegador, con distintas disposiciones de nodos y respuesta a las acciones del usuario; y el análisis de grafos, con algoritmos como la búsqueda en anchura y en profundidad o el cálculo de caminos más cortos. También puede utilizarse sin interfaz gráfica en Node.js \[55\].

## **Tecnología de base de datos**

### ***PostgreSQL 18***

PostgreSQL es un sistema gestor de bases de datos relacional de código abierto \[56\]. Entre sus capacidades se encuentran las siguientes:

- **Transacciones:** agrupan varias operaciones en una unidad que se aplica por completo o no se aplica \[56\].

- **Restricciones de integridad:** llaves primarias, llaves foráneas, restricciones de unicidad y de verificación \[56\].

- **Tipo jsonb:** almacena documentos JSON en un formato binario que admite índices GIN para consultar su contenido \[56\].

- **Consultas recursivas:** la cláusula WITH RECURSIVE permite recorrer estructuras jerárquicas y de grafo \[56\].

- **Bloqueo de filas:** la cláusula FOR UPDATE bloquea las filas seleccionadas, y la opción SKIP LOCKED omite las que otra transacción ya bloqueó, lo que permite que varios procesos tomen tareas de una misma tabla sin repetirlas \[56\].

La versión 18 se lanzó el 25 de septiembre de 2025. Entre sus novedades se encuentran un subsistema de entrada y salida asíncrona, que emite varias solicitudes de lectura de forma simultánea, y la función uuidv7(), que genera identificadores únicos ordenados según su fecha de creación \[57\].

### ***Docker y Docker Compose***

Docker permite ejecutar una aplicación y sus dependencias dentro de contenedores: procesos aislados del sistema operativo anfitrión que se crean a partir de una imagen, la cual contiene todo lo necesario para ejecutar la aplicación. Docker Compose define en un archivo YAML los servicios que conforman una aplicación de varios contenedores, junto con sus redes y volúmenes, y los inicia o detiene en conjunto con un solo comando \[59\]. Como la definición queda en un archivo, el mismo entorno puede reconstruirse en distintos equipos.

## **Gestión de vulnerabilidades en dependencias npm**

### ***Cadena de suministro de software y SSDF***

La cadena de suministro de *software* comprende los componentes, procesos y proveedores que intervienen en la construcción de un producto de *software*, incluidas las bibliotecas de terceros que incorpora y los mecanismos con que se obtienen y actualizan. El NIST considera que la falta de visibilidad sobre estos componentes constituye un riesgo, porque una debilidad introducida por un proveedor se transmite a los productos que lo utilizan \[2\].

El *Secure Software Development Framework* (SSDF) es un conjunto de prácticas de desarrollo seguro que ofrece un vocabulario común a quienes producen y adquieren *software* \[1\]. Las organiza en cuatro grupos \[1\]:

- **Preparar la organización (PO):** personas, procesos y tecnología para el desarrollo seguro.

- **Proteger el *software* (PS):** protección de los componentes del *software* frente a accesos y modificaciones no autorizados.

- **Producir *software* bien asegurado (PW):** prácticas de diseño, codificación y verificación; incluye reutilizar componentes existentes y bien asegurados en lugar de duplicar su funcionalidad.

- **Responder a las vulnerabilidades (RV):** identificar y confirmar vulnerabilidades de forma continua (RV.1), evaluarlas, priorizarlas y remediarlas (RV.2), y analizarlas para identificar sus causas (RV.3).

### ***Ecosistema npm (package.json, package-lock, versionado semántico, dependencias transitivas)***

npm es el administrador de paquetes de Node.js. Cada proyecto declara en el archivo package.json sus dependencias, clasificadas en cuatro tipos \[5\]:

- **dependencies:** paquetes que el proyecto necesita para funcionar.

- **devDependencies:** paquetes que solo se necesitan para desarrollar o probar, como los marcos de pruebas. npm los instala en el paquete raíz, pero no cuando ese paquete se instala como dependencia de otro.

- **optionalDependencies:** paquetes cuya instalación puede fallar sin que npm detenga el proceso.

- **peerDependencies:** paquetes con los que el proyecto declara ser compatible, generalmente porque funciona como complemento de ellos.

Las dependencias se declaran mediante rangos de versión. Al instalar, npm resuelve esos rangos, incorpora también las dependencias de cada paquete y registra en package-lock.json la versión exacta de cada paquete del árbol, de modo que las instalaciones posteriores produzcan el mismo árbol \[6\]. El formato de este archivo se identifica con el campo *lockfileVersion*: la versión 1 corresponde a npm 5 y 6; la 2, a npm 7 y 8; y la 3, a npm 9 y posteriores. Si junto a package.json existe además el archivo npm-shrinkwrap.json, npm le da precedencia sobre package-lock.json \[6\]. El campo overrides de package.json permite imponer la versión de una dependencia transitiva sin modificar el paquete que la incorpora \[5\].

Los rangos se interpretan según el versionado semántico, que identifica cada versión con tres números, mayor, menor y parche, e indica el tipo de cambio: los cambios de versión mayor introducen incompatibilidades, los de versión menor agregan funcionalidades compatibles y los de parche corrigen errores \[34\]. Por ejemplo, el rango ^1.2.0 admite cualquier versión desde 1.2.0 hasta antes de 2.0.0 \[5, 51\].

Este mecanismo tiene dos efectos sobre la gestión de vulnerabilidades. Primero, la mayor parte de las dependencias de un proyecto son transitivas y no aparecen en package.json, por lo que una vulnerabilidad puede incorporarse sin que el desarrollador haya declarado el paquete afectado \[11, 26\]. Segundo, la versión corregida de un paquete transitivo solo puede instalarse si los paquetes que dependen de él declaran un rango que la admita; en caso contrario, es necesario actualizar también esos paquetes \[29\].

### ***Grafo de dependencias y SBOM (CycloneDX)***

Un grafo dirigido G = (V, E) está formado por un conjunto de vértices V y un conjunto de aristas E, donde cada arista es un par ordenado de vértices \[68\]. Una ruta es una secuencia de vértices unidos por aristas, y la distancia entre dos vértices es la longitud de la ruta más corta que los une. Un ciclo es una ruta que comienza y termina en el mismo vértice \[68\]. La búsqueda en anchura (BFS) recorre el grafo desde un vértice de origen, visita primero los vértices más cercanos y obtiene la distancia desde el origen hasta cada vértice alcanzable. Como registra los vértices visitados, termina aunque el grafo contenga ciclos, y su costo crece de forma lineal con el número de vértices y aristas \[68\].

Las dependencias de un proyecto pueden representarse con un grafo dirigido: cada vértice es un paquete en una versión, cada arista va del paquete que declara una dependencia al paquete que la satisface, y el proyecto es el vértice raíz. En esta representación, las dependencias directas son los vértices a distancia 1 de la raíz, las transitivas son los que se encuentran a mayor distancia, y las rutas desde la raíz muestran cómo se incorpora cada paquete.

La *Software Bill of Materials* (SBOM) es el inventario de los componentes que conforman un producto de *software* y de sus relaciones; la CISA establece los elementos mínimos que debe contener \[3\]. El estándar CycloneDX representa ese inventario mediante una lista de componentes y una sección de dependencias que vincula cada componente con los que requiere, lo que equivale a un grafo de dependencias \[4\].

## **Fuentes de avisos y priorización**

### ***CVE, NVD, OSV y GitHub Advisory***

El programa CVE (Common Vulnerabilities and Exposures) asigna un identificador único a cada vulnerabilidad divulgada públicamente, con el formato CVE-año-número. Los identificadores los asignan las autoridades de numeración (CNA), organizaciones autorizadas por el programa para registrar las vulnerabilidades de su ámbito \[69\].

La National Vulnerability Database (NVD), mantenida por el NIST, agrega a cada registro CVE información de análisis, como la puntuación CVSS y los productos afectados, en un proceso denominado enriquecimiento \[13\]. Los productos se identifican mediante nombres CPE (Common Platform Enumeration), con límites de versión para los rangos afectados \[13\]. Desde abril de 2026, el NIST enriquece de forma prioritaria solo los CVE de mayor riesgo, ya no analiza de forma rutinaria los publicados antes del 1 de marzo de 2026 y adopta la puntuación de severidad que aporta la CNA en lugar de calcular una propia \[70\].

GitHub Advisory Database publica avisos identificados con el formato GHSA. Los avisos revisados tienen asignados el ecosistema, el paquete afectado y los rangos de versiones vulnerables; los no revisados se importan automáticamente desde la NVD sin esa verificación \[12, 37\]. OSV (Open Source Vulnerabilities) reúne avisos de varias bases en un formato común, el esquema OSV. En este esquema, cada registro indica el ecosistema y el nombre del paquete afectado, los rangos de versiones expresados como eventos de introducción y de corrección, y un campo de alias con los identificadores que el mismo aviso tiene en otras bases, como su CVE o su GHSA \[17, 71\]. Los alias permiten reconocer que dos avisos de fuentes distintas describen la misma vulnerabilidad.

### ***CVSS***

El Common Vulnerability Scoring System (CVSS), mantenido por FIRST, mide la severidad de una vulnerabilidad a partir de sus características. En la versión 3.1, las métricas se organizan en tres grupos: base, temporal y de entorno \[18\]. Las métricas base describen las características intrínsecas de la vulnerabilidad, que no cambian con el tiempo ni entre entornos:

- **Explotabilidad:** vector de ataque, complejidad del ataque, privilegios requeridos e interacción del usuario.

- **Alcance:** si el impacto se extiende fuera del componente vulnerable.

- **Impacto:** efecto sobre la confidencialidad, la integridad y la disponibilidad.

Con ellas se obtiene una puntuación de 0 a 10, que se clasifica según una escala cualitativa \[18\]:

- **Ninguna:** 0,0.

- **Baja:** de 0,1 a 3,9.

- **Media:** de 4,0 a 6,9.

- **Alta:** de 7,0 a 8,9.

- **Crítica:** de 9,0 a 10,0.

La especificación aclara que CVSS mide la severidad y no el riesgo, por lo que no debe utilizarse como único criterio para evaluarlo \[18\]. La versión 4.0, publicada en 2023, reorganiza las métricas en los grupos base, de amenaza, de entorno y suplementario, y conserva la escala de 0 a 10 \[72\].

### ***EPSS***

El Exploit Prediction Scoring System (EPSS) es un modelo que estima la probabilidad de que una vulnerabilidad identificada con CVE sea explotada durante los siguientes 30 días \[22\]. El modelo se entrena con datos de actividad de explotación observada y con características de cada vulnerabilidad, y sus puntuaciones se recalculan diariamente. Para cada CVE publica dos valores: la probabilidad, entre 0 y 1, y el percentil, que indica la proporción de vulnerabilidades con una probabilidad igual o menor \[23\]. La primera versión del modelo se presentó en 2021 \[73\], y la cuarta se publicó el 17 de marzo de 2025 \[92\].

A diferencia de CVSS, que describe la severidad potencial y no cambia con la actividad de los atacantes, EPSS describe la probabilidad de explotación y varía en el tiempo \[22, 25\].

### ***Catálogo KEV***

El catálogo Known Exploited Vulnerabilities (KEV), mantenido por la CISA, reúne las vulnerabilidades cuya explotación en entornos reales ha sido confirmada \[24\]. Para incorporar una vulnerabilidad al catálogo se exige que tenga un identificador CVE, que exista evidencia de su explotación activa y que cuente con una guía clara de mitigación \[24\]. El 10 de junio de 2026, la CISA emitió la directiva BOD 26-04, que unifica las directivas BOD 19-02 y BOD 22-01 y obliga a las agencias federales a corregir con rapidez las vulnerabilidades de alto riesgo, en particular las incluidas en el catálogo KEV \[74\]. Aunque la directiva solo obliga a las agencias civiles del poder ejecutivo federal, la CISA recomienda a todas las organizaciones priorizar las vulnerabilidades del catálogo \[24, 74\].

### ***Priorización contextual***

La priorización contextual ordena las vulnerabilidades combinando indicadores generales de cada vulnerabilidad con información sobre el entorno en que se encuentra. Se basa en que ningún indicador responde por sí solo a todas las preguntas de la priorización: FIRST recomienda utilizar EPSS junto con CVSS, porque el primero estima la probabilidad de explotación y el segundo el impacto potencial \[25\]. La propia especificación de CVSS prevé un grupo de métricas de entorno para ajustar la puntuación a las características de cada organización \[18\].

El modelo SSVC (Stakeholder-Specific Vulnerability Categorization), del *Software Engineering Institute,* decide la respuesta a una vulnerabilidad mediante un árbol de decisión. Para quien administra el *software* afectado, considera el estado de explotación, la exposición del sistema, la utilidad de la vulnerabilidad para un atacante y el impacto sobre las personas, y propone cuatro respuestas: diferir, programar, atender fuera del ciclo habitual o atender de inmediato \[75\]. Con ello, una misma vulnerabilidad puede recibir prioridades distintas según su contexto.

En las dependencias de *software*, el contexto incluye la forma en que se incorpora el componente afectado: si es una dependencia directa o transitiva, a qué distancia del proyecto se encuentra y si forma parte del producto en ejecución o solo de su desarrollo \[5, 11\].

## **Optimización para la selección de actualizaciones**

### ***Optimización combinatoria y programación lineal entera*** 

La optimización combinatoria busca la mejor solución dentro de un conjunto finito de soluciones posibles, formadas por combinaciones de elementos discretos. Un problema de programación lineal entera (PLE) consiste en minimizar o maximizar una función lineal de variables sujetas a restricciones lineales, cuando las variables deben tomar valores enteros \[76\]. Cuando las variables solo pueden valer 0 o 1, el problema se denomina programación lineal entera binaria y permite representar decisiones de tipo sí o no. Con variables binarias pueden expresarse, además, condiciones lógicas: que la suma de un grupo de variables sea igual a 1 obliga a elegir exactamente una opción, y que la suma de dos variables sea como máximo 1 impide elegir ambas a la vez \[76\].

La selección de versiones de paquetes es un problema combinatorio de este tipo. Mancinelli et al. demostraron, en el contexto de las distribuciones de *software* libre, que decidir si un paquete puede instalarse a partir de un repositorio es un problema NP-completo, mediante reducciones en ambos sentidos entre ese problema y el problema de satisfacibilidad booleana (SAT) \[77\]. Tucker, Shuffelton, Jhala y Lerner desarrollaron OPIUM, un administrador de paquetes que resuelve la instalación con resolvedores SAT, pseudobooleanos y de programación lineal entera. OPIUM garantiza encontrar una solución cuando existe y, entre las soluciones posibles, elige la que mejor satisface una función objetivo definida por el usuario \[78\].

### ***Optimización multicriterio y método de la suma ponderada*** 

Un problema de optimización multicriterio busca optimizar varios objetivos a la vez. En general, no existe una solución que sea la mejor para todos los objetivos, por lo que se utiliza el concepto de optimalidad de Pareto: una solución es óptima en el sentido de Pareto cuando no existe otra que mejore un objetivo sin empeorar al menos otro \[79\].

El método de la suma ponderada combina los objetivos en una sola función, multiplicando cada uno por un peso que expresa su importancia relativa. Para que los pesos sean comparables, los objetivos deben normalizarse a una misma escala. Con pesos positivos, la solución que minimiza la suma ponderada es óptima en el sentido de Pareto \[79\]. Marler y Arora señalan dos limitaciones del método: no puede obtener las soluciones que se encuentran en regiones no convexas del conjunto de óptimos de Pareto, y una distribución uniforme de los pesos no produce necesariamente una distribución uniforme de las soluciones \[79\].

### ***Método de resolución***

Los problemas de programación lineal entera se resuelven habitualmente mediante el método de ramificación y acotamiento (*branch and bound*), propuesto por Land y Doig \[80\]:

- Se resuelve la relajación lineal del problema, que es el mismo problema permitiendo valores no enteros en las variables. Su solución es una cota del valor óptimo.

- Si la solución tiene variables fraccionarias, el problema se divide en subproblemas que fijan esas variables, y se descartan los subproblemas cuya cota no puede mejorar la mejor solución entera encontrada.

El método de ramificación y corte agrega a este esquema desigualdades adicionales, llamadas planos de corte, que reducen el espacio de búsqueda \[76\]. Las relajaciones lineales se resuelven, por lo general, con el método símplex \[76\].

Estos métodos evitan la enumeración exhaustiva, cuyo costo crece de forma exponencial: si cada una de n decisiones admite k opciones, existen kⁿ combinaciones posibles.

## **Pruebas de *software***

Las pruebas de *software* tienen dos propósitos: demostrar que el sistema cumple sus requisitos y descubrir defectos antes de su uso \[65\]. Sommerville las organiza en tres etapas: las pruebas de desarrollo, que se realizan mientras se construye el sistema y comprenden las pruebas de unidades, de componentes y del sistema; las pruebas de versión, que verifican una versión antes de entregarla; y las pruebas de usuario, entre ellas las de aceptación, en las que el cliente decide si el sistema está listo para utilizarse \[65\].

### ***Pruebas unitarias***

Las pruebas unitarias verifican de forma aislada las funciones o clases individuales de un programa, comparando su resultado con el esperado para distintos datos de entrada \[65\]. Sommerville recomienda elegir los casos de prueba a partir de particiones de equivalencia, que agrupan las entradas que el programa debería tratar de la misma forma, e incluir los valores en los límites de cada partición, donde suelen concentrarse los errores \[65\]. Cuando la unidad depende de componentes externos, como una base de datos o un servicio de red, estos pueden reemplazarse por objetos simulados que tienen la misma interfaz y devuelven respuestas controladas \[65\].

En la programación con pruebas primero, propia de XP, la prueba automatizada se escribe antes del código que debe satisfacerla \[66\].

### ***Pruebas de integración***

Las pruebas de integración verifican que los componentes funcionen correctamente al comunicarse entre sí, comprobando las interfaces por las que intercambian datos \[65\]. Sommerville distingue tres tipos de errores de interfaz: el uso incorrecto de la interfaz, como enviar parámetros en un orden o un tipo equivocado; la interpretación errónea de su comportamiento; y los errores de sincronización, cuando los componentes operan a velocidades distintas o acceden a información desactualizada \[65\].

### ***Pruebas funcionales***

Las pruebas funcionales evalúan el sistema desde la perspectiva del usuario y verifican que cada función cumpla los requisitos especificados sin considerar su implementación interna \[65\]. En las pruebas del sistema se comprueba que los componentes sean compatibles, interactúen correctamente y transfieran los datos adecuados en el momento adecuado. En las pruebas de aceptación, el cliente verifica el sistema con sus propios datos para decidir si puede ponerse en uso \[65\].

### ***Pruebas controladas y métricas de evaluación*** 

Una prueba controlada se ejecuta en un entorno cuyas condiciones se fijan de antemano, de modo que las diferencias en los resultados puedan atribuirse a lo que se evalúa. Manning, Raghavan y Schütze describen la evaluación de un sistema de recuperación de información con una colección de prueba, formada por los documentos, las consultas y los juicios de relevancia que indican de antemano qué resultados son correctos \[81\]. Al comparar el resultado del sistema con esa referencia se cuentan \[81\]:

- **Verdaderos positivos (VP):** resultados reportados que son correctos.

- **Falsos positivos (FP):** resultados reportados que no figuran en la referencia.

- **Falsos negativos (FN):** elementos de la referencia que no fueron reportados.

A partir de estos conteos se calculan tres métricas \[81\]:

- **Precisión:** proporción de resultados reportados que son correctos.

- **Exhaustividad:** proporción de elementos de la referencia que el sistema detecta.

- **F1:** media armónica de la precisión y la exhaustividad, que solo es alta cuando ambas lo son.

Precisión = VP / (VP + FP)

Exhaustividad = VP / (VP + FN)

F1 = 2 · Precisión · Exhaustividad / (Precisión + Exhaustividad)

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

# **INGENIERÍA DEL PROYECTO**

## **Arquitectura del sistema**

En esta sección se documentan las decisiones arquitectónicas del sistema integrado, que corresponden al objetivo específico 1 y a la iteración 1. Primero se definen los atributos de calidad que el sistema debe cumplir y se comparan alternativas de arquitectura frente a ellos. Después se describe la arquitectura seleccionada en tres dimensiones: el despliegue, que determina dónde se ejecuta cada componente; la estructura interna, que organiza el código de cada componente; y la comunicación entre componentes y con los servicios externos. Por último, se presentan el modelo de datos y los diagramas C4.

### ***Atributos de calidad priorizados***

Siguiendo a Richards y Ford, la arquitectura se seleccionó a partir de las características de calidad que el sistema debe cumplir, no por preferencia tecnológica \[60\]. A partir de los requisitos de la Tabla 4, los alcances y los límites del proyecto, se priorizaron seis atributos:

- **Fidelidad del análisis respecto a npm:** el grafo de dependencias y la evaluación de rangos de versiones deben coincidir con lo que npm instala en el proyecto analizado. Sin esta condición, la correlación y la selección de actualizaciones partirían de un inventario incorrecto.

- **Confidencialidad del código fuente:** el código del proyecto analizado no debe salir del equipo del desarrollador. Solo se transmiten los metadatos necesarios para el análisis y el seguimiento.

- **Trazabilidad del historial:** cada hallazgo debe quedar vinculado con el análisis que lo detectó, la fuente del aviso y la secuencia de estados de remediación, para comparar análisis sucesivos de un mismo proyecto.

- **Modificabilidad de las fuentes:** debe ser posible agregar o sustituir una fuente de avisos o de indicadores sin modificar la lógica de correlación, priorización y optimización.

- **Facilidad de prueba:** la correlación, la priorización y el modelo de optimización deben poder probarse con datos controlados y de forma repetible. Esta condición es indispensable para la evaluación del objetivo específico 6.

- **Simplicidad operativa:** el sistema debe poder desarrollarse, desplegarse y mantenerse por una sola persona, sin la carga de administrar múltiples servicios independientes.

Para seleccionar la arquitectura se compararon cuatro alternativas con una escala de 1 a 5, donde 1 representa bajo cumplimiento y 5 alto cumplimiento. Cada atributo recibió un peso de 1 a 5 según su importancia para el proyecto. Las alternativas son:

- **A. Herramienta local monolítica:** todo el análisis y el almacenamiento ocurren en el equipo del desarrollador, de forma similar a npm audit.

- **B. Aplicación web con análisis en el servidor:** el servidor accede al repositorio del proyecto y realiza el análisis.

- **C. Microservicios:** cada responsabilidad se despliega como un servicio independiente con su propia base de datos.

- **D. Cliente-servidor con servicio central monolítico modular:** la CLI analiza las dependencias en el equipo del desarrollador y un único servicio central, organizado en módulos y capas, procesa y almacena los resultados.

**Tabla 12:** Análisis comparativo de alternativas de arquitectura

|  |  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **Atributo de calidad** | **Peso** | **A. Local monolítica** | **B. Web con análisis en servidor** | **C. Microservicios** | **D. Cliente-servidor modular** |
| Fidelidad del análisis respecto a npm | 5 | 5 | 3 | 5 | 5 |
| Confidencialidad del código fuente | 5 | 5 | 1 | 5 | 5 |
| Trazabilidad del historial | 5 | 1 | 5 | 3 | 5 |
| Modificabilidad de las fuentes | 4 | 3 | 3 | 5 | 4 |
| Facilidad de prueba | 4 | 4 | 3 | 2 | 4 |
| Simplicidad operativa | 4 | 5 | 4 | 1 | 4 |
| **Puntaje ponderado total** |  | **103** | **85** | **97** | **123** |

Fuente: Elaboración propia en base a \[60\] 2026

La alternativa D obtiene el mayor puntaje ponderado:

- Frente a la herramienta local monolítica (A), conserva la fidelidad y la confidencialidad del análisis local, pero agrega un servicio central que mantiene el historial de cada proyecto. Ese historial es la carencia que la Tabla 5 identifica en npm audit y OWASP Dependency-Check para el requisito R7.

- Frente a la aplicación web con análisis en el servidor (B), no requiere que el código del proyecto salga del equipo del desarrollador. Además, el análisis se realiza en el mismo entorno en que el desarrollador utiliza npm.

- Frente a los microservicios (C), obtiene la misma separación de responsabilidades mediante módulos dentro de un único servicio. Así evita la coordinación entre bases de datos y despliegues independientes, que dificulta las pruebas y el mantenimiento en un desarrollo individual \[60\].

### ***Arquitectura de despliegue***

El sistema sigue la arquitectura cliente-servidor descrita en la sección 2.1.1: la herramienta CLI y la aplicación web son los clientes, y el servicio central es el servidor que procesa y almacena los análisis.

El sistema se despliega en dos tipos de nodos, el equipo del desarrollador y el servidor del sistema, que se comunican con servicios externos de información de seguridad.

- **Equipo del desarrollador:** ejecuta la herramienta CLI sobre Node.js 26, junto al proyecto JavaScript o Node.js que se analiza. La CLI se instala desde el registro de npm, lee package.json y package-lock.json, construye el grafo de dependencias y envía al servicio central únicamente los metadatos del análisis. Al recibir la respuesta, presenta el resumen de resultados en la terminal.

- **Servidor del sistema:** ejecuta tres contenedores definidos con Docker Compose:

  - **Servicio central (NestJS):** expone la API REST, consulta las fuentes externas, realiza la correlación, la priorización y la optimización, y administra los proyectos y el historial.

  - **Aplicación web:** un servidor Nginx entrega los archivos estáticos compilados con Vite y redirige las solicitudes de la API al servicio central. Así, el navegador accede a la aplicación y a la API desde un mismo origen \[86\].

  - **Base de datos (PostgreSQL 18):** almacena los datos en un volumen persistente, de modo que la información se conserva al reconstruir o reiniciar los contenedores.

- **Navegador del usuario:** accede a la aplicación web mediante HTTPS para consultar los resultados y registrar el estado de remediación.

- **Servicios externos:** GitHub Advisory Database, OSV, NVD, la API de EPSS, el catálogo KEV y el registro público de npm. Solo el servicio central los consulta; la CLI no se comunica con ellos.

Durante el desarrollo y la evaluación del objetivo específico 6, el servidor del sistema y la CLI se ejecutan en el mismo equipo. Esto cumple la condición de los alcances de ejecutar todas las herramientas en el mismo equipo y con las mismas versiones de Node.js y npm. La Figura 2 muestra la disposición de los nodos y sus conexiones.

**Figura 2:** Arquitectura de despliegue del sistema integrado

<img src="media/image14.png" style="width:6.30676in;height:8.78481in" />

Fuente: Elaboración propia

### ***Arquitectura de estructura interna***

El código de los tres componentes se mantiene en un único repositorio organizado con npm workspaces, en cuatro paquetes:

- **Paquete compartido (packages/shared):** define los tipos y esquemas de validación que intercambian los componentes: paquete, arista, advertencia, hallazgo, prioridad y propuesta de actualización. La CLI, el servicio central y la aplicación web importan estas definiciones, de modo que un cambio en el formato de los datos se detecta al compilar.

- **Herramienta CLI (apps/cli):** se organiza en cuatro capas:

  - comandos, que interpreta las instrucciones del usuario mediante Commander.js;

  - análisis, que carga el *lockfile* con Arborist, construye el grafo, calcula rutas y profundidades y genera las advertencias;

  - comunicación, que envía el análisis al servicio central y consulta su resultado;

  - presentación, que muestra el resumen en la terminal.

- **Servicio central (apps/api):** combina las dos formas de partición descritas en la sección 2.1.2. En un primer nivel se divide por dominio en módulos de NestJS, uno por objetivo específico o responsabilidad, de modo que cada módulo puede desarrollarse en la iteración que le corresponde:

  - autenticación y usuarios;

  - proyectos y credenciales de la CLI;

  - recepción de análisis;

  - avisos, con un adaptador por fuente y una caché de consultas;

  - indicadores, con los adaptadores de EPSS y KEV;

  - correlación;

  - priorización;

  - optimización, con la obtención de versiones candidatas del registro de npm, la construcción del modelo y su resolución con HiGHS;

  - remediación, con los estados, la comparación entre análisis, los plazos objetivo y los reportes.

- Dentro de cada módulo, el código se organiza en capas: controladores que reciben las solicitudes HTTP, servicios que contienen la lógica de negocio y repositorios que acceden a la base de datos mediante Prisma. Esta separación permite probar la correlación, la priorización y la optimización sin depender de la base de datos ni de las fuentes externas.

- **Aplicación web (apps/web):** se organiza en tres bloques:

  - las páginas, que corresponden a las vistas de proyectos, análisis, hallazgos, grafo y remediación;

  - las funcionalidades, que agrupan la lógica y los componentes de cada vista;

  - los componentes compartidos, como la tabla de hallazgos, el indicador de prioridad y el panel del grafo con Cytoscape.js.

La integración continua se configura desde la iteración 1. GitHub Actions compila los cuatro paquetes y ejecuta sus pruebas con cada envío de cambios al repositorio \[83\].

**Selección de tecnologías**

Las tecnologías de la CLI y del servicio central se seleccionaron con tres criterios: reproducir la forma en que npm resuelve y evalúa las dependencias, utilizar un mismo lenguaje en los tres componentes, dado que el desarrollo es individual, y contar con soporte vigente durante todo el periodo del proyecto. La Tabla 13 presenta la tecnología elegida para cada componente, las alternativas consideradas y la razón de la elección.

**Tabla 13:** Selección de tecnologías por componente

|  |  |  |  |
|:--:|:--:|:--:|:--:|
| **Componente** | **Tecnología y versión** | **Alternativas consideradas** | **Razón de la elección** |
| Entorno de ejecución de la CLI y del servicio central | Node.js 26 LTS | Python, Go, Java | npm funciona sobre Node.js, por lo que sus bibliotecas pueden usarse directamente |
| Lenguaje y tipos compartidos | TypeScript 6 | JavaScript sin tipos, TypeScript 7 | Un mismo formato de datos verificado al compilar en los tres componentes |
| Análisis local de dependencias | @npmcli/arborist y semver | Lectura directa de package-lock.json | El grafo y la evaluación de rangos coinciden con lo que npm instala |
| Interfaz de línea de comandos | Commander.js | util.parseArgs de Node.js | Gestiona subcomandos y mensajes de ayuda |
| API y lógica de negocio | NestJS 12 | Express, FastAPI, Spring Boot | Estructura modular e inyección de dependencias en el mismo lenguaje |
| Acceso a datos | Prisma ORM 7 | Controlador pg con SQL manual | Esquema, tipos y migraciones sincronizados |
| Optimización | HiGHS mediante highs-js | javascript-lp-solver, OR-Tools, PuLP | Resolvedor especializado dentro del mismo proceso y lenguaje |
| Base de datos | PostgreSQL 18 | MySQL, MongoDB, SQLite | Integridad referencial, jsonb, consultas recursivas y migraciones transaccionales |
| Interfaz web | React 19.3 | Angular | Biblioteca limitada a la vista, que admite incorporar Cytoscape.js |
| Construcción del *frontend* | Vite 8 | Next.js | Construye solo el *frontend*, sin duplicar el servidor |
| Visualización del grafo | Cytoscape.js | D3.js | Modelo de grafo con recorrido y selección incorporados |
| Despliegue de servicios | Docker Compose | Instalación manual | Entorno reproducible a partir de un archivo versionado |
| Servidor web de la aplicación | Nginx | Servir los archivos desde el servicio central | Aplicación y API en un mismo origen |

Fuente: Elaboración propia 2026

**Entorno de ejecución y lenguaje.** Se eligió Node.js frente a Python, Go y Java porque npm funciona sobre él. Las bibliotecas que npm utiliza para leer el *lockfile* y evaluar rangos de versiones, Arborist y semver, están escritas en JavaScript (sección 2.3.6), de modo que la CLI y el servicio central pueden emplearlas directamente. En otro lenguaje habría que reimplementar esa lógica, y cualquier diferencia respecto del comportamiento de npm afectaría la identificación de las versiones instaladas y la evaluación de las actualizaciones. Además, la CLI se ejecuta en el mismo entorno en que el desarrollador ya utiliza npm, sin exigir otro intérprete, y el modelo asíncrono de Node.js permite que el servicio central consulte en paralelo las fuentes de avisos sin bloquear otras solicitudes (sección 2.3.1). Se seleccionó la versión 26 porque se encuentra en fase LTS durante todo el periodo de desarrollo y validación \[39\].

Se prefirió TypeScript frente a JavaScript sin tipos porque los datos del sistema provienen de fuentes externas con estructuras diferentes, y los errores en la forma de esos datos son difíciles de detectar sin verificación de tipos. Los tipos que representan un paquete, una arista, un aviso, un hallazgo y una propuesta de actualización se definen una sola vez en el paquete compartido; si cambia la estructura de un análisis, el compilador señala todos los puntos del código que deben adaptarse. Se eligió la versión 6 y no la 7 por compatibilidad con NestJS 12, cuyo comando de actualización lleva los proyectos a TypeScript 6 \[43\].

**Análisis de dependencias y línea de comandos.** La alternativa a Arborist sería leer package-lock.json como un documento JSON. Aunque su formato está documentado \[6\], reproducir la resolución de dependencias anidadas, opcionales, de pares y enlazadas exigiría reimplementar lógica que npm ya mantiene. Con Arborist y semver, el grafo y la evaluación de rangos coinciden con lo que npm instala en el proyecto analizado. Se eligió Commander.js frente al módulo util.parseArgs de Node.js porque este último solo interpreta argumentos y no gestiona subcomandos ni mensajes de ayuda.

**Servicio central y acceso a datos.** Frente a Express, que provee enrutamiento y middleware pero deja la organización del código a criterio del desarrollador, NestJS establece una estructura modular desde el inicio. Frente a FastAPI, en Python, o Spring Boot, en Java, que ofrecen estructuras comparables, NestJS mantiene el mismo lenguaje que la CLI y la aplicación web. Su inyección de dependencias permite definir una interfaz común para las fuentes de avisos e implementar un adaptador para cada una, de modo que una fuente puede agregarse o sustituirse sin modificar la priorización, y los adaptadores pueden reemplazarse por datos controlados durante las pruebas (sección 2.3.3).

Frente a la escritura manual de consultas con el controlador pg, Prisma mantiene sincronizados el esquema de la base de datos y los tipos del código, y sus migraciones versionadas reproducen la misma estructura en el entorno de desarrollo y en el de pruebas. Las consultas que recorren el grafo de forma recursiva se escriben en SQL y se envían mediante las consultas directas que Prisma permite (sección 2.3.4). Se eligió la versión 7 porque la 8 todavía figuraba como candidata a lanzamiento a fines de noviembre de 2026, mientras que la 7 recibirá correcciones y actualizaciones de seguridad durante 18 meses a partir de la salida de la 8.0 \[45\].

**Optimización.** Se eligió HiGHS frente a resolvedores escritos íntegramente en JavaScript, como javascript-lp-solver, porque cuenta con métodos de resolución especializados y con un uso documentado en herramientas científicas \[48\]. Frente a OR-Tools o PuLP, que se utilizan desde Python, highs-js permite construir y resolver el modelo dentro del mismo servicio central, sin un servicio adicional en otro lenguaje.

**Base de datos.** Frente a MySQL, que también admite JSON y consultas recursivas, PostgreSQL permite ejecutar los cambios de estructura dentro de transacciones, por lo que una migración fallida puede revertirse por completo \[56\]. Frente a MongoDB, garantiza la integridad referencial entre análisis, hallazgos y estados de remediación, necesaria para conservar el historial. Frente a SQLite, opera como servidor accesible por red para el servicio central. Las columnas jsonb conservan el registro original de cada aviso, las consultas recursivas obtienen las rutas de incorporación, las transacciones evitan análisis incompletos y la función uuidv7() conserva el orden cronológico de los registros (sección 2.5.1). Se eligió la versión 18 en lugar de la 19, publicada el 19 de noviembre de 2026 \[58\], porque al iniciar el desarrollo la 18 acumulaba más de un año de correcciones.

***Frontend*.** Frente a Angular, que constituye un *framework* completo con enrutamiento, formularios y cliente HTTP integrados, React se limita a la capa de vista y permite incorporar directamente bibliotecas especializadas como Cytoscape.js; ambos utilizan TypeScript, por lo que la elección no afecta los tipos compartidos. Frente a Next.js, que incorpora renderizado del lado del servidor y su propia capa de *backend*, Vite se limita a construir el *frontend* y no duplica las responsabilidades del servicio central. Frente a D3.js, que ofrece primitivas de dibujo de bajo nivel y exige construir desde cero la representación y la interacción con el grafo, Cytoscape.js incorpora un modelo de grafo con funciones de recorrido y selección (sección 2.4.3).

**Despliegue.** Docker Compose define tres servicios: la base de datos PostgreSQL 18, el servicio central y la aplicación web. Así, el entorno de desarrollo y el de las pruebas controladas del objetivo específico 6 utilizan las mismas versiones de cada componente, y el entorno completo puede reconstruirse a partir de un archivo versionado. La CLI no se ejecuta en un contenedor, porque debe funcionar en el equipo del desarrollador, junto al proyecto que analiza. El contenedor de la aplicación web utiliza Nginx para entregar los archivos estáticos y redirigir las solicitudes de la API al servicio central, de modo que el navegador accede a ambos desde un mismo origen \[86\].

### ***Arquitectura de comunicación***

Todas las comunicaciones del sistema utilizan HTTPS. Entre la CLI, la aplicación web y el servicio central se emplea una API REST con mensajes JSON \[61, 63\].

**Comunicación entre la CLI y el servicio central**

La CLI se identifica con la credencial del proyecto, que se genera en la aplicación web y se envía en el encabezado de autorización de cada solicitud. El servicio central guarda solo un resumen criptográfico (*hash*) de la credencial, no la credencial en texto plano. El intercambio se realiza en tres pasos:

- La CLI envía el análisis mediante POST /api/v1/analisis. El cuerpo contiene los metadatos de la ejecución (versiones de Node.js y npm y versión del *lockfile*), los paquetes con sus versiones, el tipo de dependencia y su profundidad, las aristas del grafo con los rangos declarados y las advertencias generadas.

- Como la consulta a las fuentes externas puede tardar varios segundos, el servicio central registra el análisis y responde de inmediato con el código 202 (Accepted) y el identificador del análisis \[63\].

- La CLI consulta GET /api/v1/analisis/{id} hasta que el procesamiento termina. Entonces recibe los hallazgos priorizados y el conjunto de actualizaciones seleccionado, y muestra el resumen en la terminal.

**Comunicación entre la aplicación web y el servicio central**

El usuario inicia sesión en la aplicación y su sesión se mantiene mediante una cookie protegida. La aplicación consulta mediante GET los proyectos, el historial de análisis, los hallazgos, el grafo y las propuestas de actualización. Cada cambio de estado de remediación se registra mediante POST /api/v1/hallazgos/{id}/estados, que agrega un registro al historial del hallazgo sin sobrescribir los anteriores.

**Comunicación entre el servicio central y los servicios externos**

Cada fuente se consulta mediante su adaptador:

- **OSV:** el servicio central utiliza el *endpoint* de consulta por lotes, con el que una sola solicitud revisa cientos de paquetes \[17\].

- **GitHub Advisory Database:** se consulta mediante su API REST de avisos globales \[12\].

- **NVD:** se consulta mediante su API de vulnerabilidades por identificador CVE \[13\].

- **EPSS:** la API pública devuelve las puntuaciones de hasta 100 CVE por solicitud, por lo que los CVE se consultan en grupos \[22\].

- **KEV:** la CISA publica el catálogo como archivo JSON, que el servicio central descarga una vez al día \[24\].

- **Registro de npm:** proporciona las versiones publicadas de cada paquete y los rangos de dependencias que declara cada versión, necesarios para construir las versiones candidatas \[85\].

Las respuestas de las fuentes se almacenan junto con la fecha de consulta. Esto reduce las consultas repetidas y permite reproducir un análisis con los avisos de una fecha determinada, como exige la evaluación del objetivo específico 6.

**Comunicación entre el servicio central y la base de datos**

El servicio central accede a PostgreSQL mediante Prisma y el adaptador pg, por una conexión TCP dentro de la red interna de Docker Compose. La base de datos no se expone fuera del servidor.

La Figura 3 muestra el flujo de comunicación de un análisis, desde su ejecución en la CLI hasta la presentación del resumen.

**Figura 3:** Flujo de comunicación de un análisis

<img src="media/image11.png" style="width:6.77612in;height:8.53616in" />

Fuente: Elaboración propia

La comunicación sigue el estilo REST (sección 2.1.4). Como cada solicitud de la CLI incluye su credencial, el servicio central no necesita conservar sesiones entre solicitudes. Se descartó una comunicación por eventos mediante WebSocket, que mantiene un canal abierto entre cliente y servidor, porque los análisis se envían de forma puntual al terminar cada ejecución de la CLI y no requieren notificaciones en tiempo real. Los cambios de estado de remediación se registran con POST, que agrega un registro al historial, y no con PUT, que reemplazaría el estado anterior (sección 2.1.4).

### ***Modelo de datos***

El modelo de datos combina tablas relacionales, que aseguran la integridad del historial, con columnas jsonb, que conservan la información con estructura variable, como el registro original de cada aviso. Los identificadores se generan con uuidv7(), de modo que su orden corresponde al orden cronológico de creación. Las tablas se organizan en cuatro bloques:

- **Usuarios y proyectos:** usuarios guarda las cuentas de la aplicación web; proyectos, los proyectos registrados; y credenciales_cli, los resúmenes criptográficos de las credenciales que la CLI utiliza para enviar análisis a cada proyecto.

- **Análisis y grafo:** analisis registra cada ejecución de la CLI con su fecha, las versiones de Node.js y npm, la versión del *lockfile*, su estado de procesamiento y sus advertencias. Las tablas paquetes y aristas almacenan el grafo de cada análisis:

  - paquetes: nombre, versión, tipo de dependencia, si es directa y profundidad;

  - aristas: paquete de origen, paquete de destino, rango declarado y tipo de dependencia.

- **Avisos e indicadores:** avisos guarda cada aviso consultado, con su identificador en la fuente, la fuente, si fue revisado, la fecha de consulta y el registro original en una columna jsonb. aliases relaciona cada aviso con sus identificadores en otras fuentes. indicadores_cve guarda, por cada CVE, la puntuación CVSS y su versión, la probabilidad EPSS con su fecha y la presencia en KEV con su fecha de verificación.

- **Hallazgos y remediación:** para comparar análisis sucesivos, se distingue entre la vulnerabilidad de un proyecto y su detección en un análisis.

  - hallazgos_proyecto identifica una vulnerabilidad en un paquete de un proyecto, con su identificador unificado y las fechas de primera y última detección.

  - detecciones vincula un hallazgo con cada análisis en que aparece, con la versión del paquete, la prioridad calculada, los factores que la componen y la clasificación de la correlación como confirmada o no concluyente.

  - estados_hallazgo registra cada cambio de estado de remediación (pendiente, en atención, corregido o riesgo aceptado), con el usuario y la fecha.

  - plazos_objetivo guarda los plazos por nivel de prioridad.

  - propuestas_actualizacion y detalle_propuesta guardan el conjunto de actualizaciones seleccionado para cada análisis: los pesos utilizados, el costo total y, por cada paquete, la versión actual, la versión seleccionada y si implica un cambio de versión mayor.

Como los estados de remediación se asocian al hallazgo del proyecto y no a cada detección, el estado de una vulnerabilidad se conserva entre análisis. La comparación con el análisis anterior se obtiene de las detecciones:

- un hallazgo con detección en ambos análisis persiste;

- uno con detección solo en el actual es nuevo;

- uno detectado solo en el anterior fue corregido.

La Figura 4 presenta el diagrama entidad-relación con las llaves primarias, las llaves foráneas y los tipos de datos.

**Figura 4:** Diagrama entidad-relación de la base de datos

<img src="media/image12.png" style="width:6.60425in;height:8.50955in" />

Fuente: Elaboración propia

### ***Diagramas C4 (niveles 1, 2 y 3)***

La arquitectura se documenta con los tres primeros niveles del modelo C4 \[62\]. Los diagramas usan la misma convención de colores: los actores humanos en azul oscuro, los contenedores del sistema en azul medio y los sistemas externos y almacenes de datos en gris, con líneas diferenciadas para las comunicaciones síncronas y asíncronas.

- **Nivel 1. Diagrama de contexto (Figura 5):** presenta el sistema como una caja central y su relación con sus actores y sistemas externos:

  - el desarrollador, que ejecuta los análisis con la CLI;

  - el responsable del proyecto, que consulta los resultados y registra el estado de remediación en la aplicación web;

  - GitHub Advisory Database, OSV, NVD, la API de EPSS, el catálogo KEV y el registro de npm.

- **Nivel 2. Diagrama de contenedores (Figura 6):** muestra los cuatro contenedores del sistema y el protocolo de cada conexión:

  - la herramienta CLI en el equipo del desarrollador;

  - la aplicación web servida por Nginx;

  - el servicio central en NestJS;

  - la base de datos PostgreSQL.

- **Nivel 3. Diagrama de componentes del servicio central (Figura 7):** descompone el servicio central en sus módulos:

  - autenticación y usuarios, proyectos y credenciales, y recepción de análisis;

  - avisos e indicadores;

  - correlación, priorización y optimización;

  - remediación.

- También muestra las dependencias entre los módulos y sus adaptadores hacia las fuentes externas y la base de datos.

**Figura 5:** Diagrama C4 de nivel 1 (contexto del sistema)

<img src="media/image16.png" style="width:6.23114in;height:8.83689in" />

Fuente: Elaboración propia

**Figura 6:** Diagrama C4 de nivel 2 (contenedores del sistema)

<img src="media/image8.png" style="width:6.89809in;height:7.62136in" />

Fuente: Elaboración propia

**Figura 7:** Diagrama C4 de nivel 3 (componentes del servicio central)

<img src="media/image3.png" style="width:6.89021in;height:7.93064in" />

Fuente: Elaboración propia

## **Desarrollo de la identificación de dependencias directas y transitivas** 

En esta sección se documenta la iteración 2, que corresponde al objetivo específico 2. Se presentan las historias de usuario y los casos de uso de la herramienta (4.2.1), su estructura lógica (4.2.2), la lectura del manifiesto y del *lockfile* (4.2.3), la construcción del grafo con sus rutas y profundidades (4.2.4), el envío del análisis al servicio central (4.2.5), la presentación del resumen en la terminal (4.2.6) y las pruebas de la iteración (4.2.7).

### ***Historias de usuario y casos de uso***

La iteración 2 implementa las historias HU-01 a HU-04 de la Tabla 11. La Tabla 14 presenta los criterios de aceptación con los que el tutor, en el rol de cliente, valida cada historia al cierre de la iteración.

**Tabla 14:** Criterios de aceptación de las historias de la iteración 2

|  |  |  |
|:--:|:--:|:--:|
| **Código** | **Historia** | **Criterios de aceptación** |
| HU-01 | Ejecutar un análisis y obtener el inventario de dependencias | El análisis lee package.json y el *lockfile* sin requerir la carpeta node_modules ni conexión a Internet. Cada paquete del inventario indica su nombre, versión resuelta, tipo de dependencia y profundidad. El conjunto de paquetes coincide con el que informa npm ls --all --package-lock-only para el mismo proyecto. |
| HU-02 | Ver las rutas de incorporación de cada paquete | Para un paquete se muestran sus rutas más cortas desde el proyecto y las dependencias directas que lo incorporan. Las dependencias circulares no impiden terminar el recorrido. |
| HU-03 | Recibir advertencias sobre el *lockfile* | Se distinguen el *lockfile* ausente, el dañado, el de formato no admitido y el que no corresponde a package.json. Cada advertencia indica su efecto sobre el análisis y la acción sugerida. |
| HU-04 | Enviar los resultados sin transmitir el código fuente | El cuerpo enviado contiene solo los campos de la Tabla 18. Un reintento de la misma ejecución no registra un segundo análisis. La credencial no aparece en la salida de la herramienta. |

Fuente: Elaboración propia 2026

La Tabla 15 resume los casos de uso de la iteración. La herramienta se ejecuta con el comando sgv; las rutas del servicio central se escriben con el prefijo /api/v1 definido en la sección 4.1.4.

**Tabla 15:** Casos de uso de la herramienta CLI y del servicio central en la iteración 2

|  |  |  |
|:--:|:--:|:--:|
| **Actor** | **Caso de uso** | **Comando o ruta** |
| Desarrollador | Configurar la dirección del servicio central y la credencial del proyecto | sgv configurar |
| Desarrollador | Ejecutar el análisis de un proyecto y enviarlo al servicio central | sgv analizar \<directorio\> |
| Desarrollador | Ejecutar el análisis sin enviarlo | sgv analizar --solo-local |
| Desarrollador | Exportar el resultado en formato JSON | sgv analizar --formato json --salida \<archivo\> |
| Desarrollador | Consultar las rutas de incorporación de un paquete | sgv rutas \<paquete\> |
| Desarrollador | Consultar el resultado de un análisis enviado | sgv resultado \<identificador\> |
| Herramienta CLI | Registrar un análisis | POST /api/v1/analisis |
| Herramienta CLI | Consultar el estado y el resultado de un análisis | GET /api/v1/analisis/{id} |
| Administrador del sistema | Crear un proyecto y su credencial | npm run proyecto:crear (servicio central) |

Fuente: Elaboración propia

En esta iteración, el alta de proyectos y credenciales se realiza con un comando del servicio central, que muestra la credencial una sola vez. Su gestión desde la aplicación web corresponde a la iteración 5. La Figura 8 representa los casos de uso de la Tabla 15 con sus actores.

**Figura 8:** Diagrama de casos de uso de la herramienta CLI

Fuente: Elaboración propia

### ***Estructura lógica de la herramienta CLI*** 

La herramienta mantiene las cuatro capas definidas en la sección 4.1.3. La Figura 9 muestra sus componentes y sus relaciones con el paquete compartido y con el servicio central.

- **Comandos:** define con Commander.js los comandos y opciones de la Tabla 15, valida los argumentos y establece el código de salida de cada ejecución \[52\].

- **Análisis:** reúne el lector del proyecto, que comprueba los archivos y carga el árbol con Arborist \[50\]; el constructor del grafo, que transforma el árbol en vértices y aristas; y el generador de advertencias.

- **Comunicación:** envía el análisis al servicio central, aplica los reintentos y consulta el resultado hasta que el procesamiento termina.

- **Presentación:** genera el resumen en la terminal o el documento JSON.

Las funciones que operan sobre el grafo, es decir, el cálculo de profundidades, de rutas más cortas y de dependencias directas responsables, se ubican en el paquete compartido packages/shared, junto con el esquema de validación del análisis. De esta forma, la herramienta y el servicio central obtienen las mismas profundidades a partir de las mismas aristas, y la aplicación web puede reutilizar esas funciones en la iteración 5.

Cada ejecución termina con uno de cuatro códigos de salida, que permiten utilizar la herramienta dentro de un flujo de integración continua:

- **0:** análisis completado.

- **1:** error de uso o de ejecución.

- **2:** *lockfile* ausente, dañado o con formato no admitido.

- **3:** servicio central no disponible o credencial rechazada.

**Figura 9:** Diagrama C4 de nivel 3 (componentes de la herramienta CLI)

Fuente: Elaboración propia

### ***Lectura del manifiesto y del lockfile***

El análisis parte del directorio del proyecto y no instala paquetes ni lee la carpeta node_modules. Primero se comprueba qué archivos de bloqueo existen. Si están presentes npm-shrinkwrap.json y package-lock.json, se utiliza el primero, porque npm le da precedencia \[6\]. Después, el árbol se carga con el método loadVirtual de Arborist, que lo construye únicamente a partir del archivo de bloqueo y del package.json del proyecto \[50\].

Arborist informa con el mismo código de error, ENOLOCK, tanto la ausencia del archivo como un contenido que no es JSON válido. Por ello, antes de invocar loadVirtual, la herramienta lee el archivo e intenta interpretarlo, de modo que ambas situaciones generan advertencias distintas. Arborist también carga archivos con *lockfileVersion* 1, por lo que la herramienta comprueba ese campo y detiene el análisis cuando corresponde al formato de npm 5 y 6, que el proyecto no contempla \[6\] (sección 1.5).

Para detectar que el *lockfile* no corresponde al manifiesto se utilizan las aristas que Arborist crea desde el proyecto hacia cada dependencia declarada en package.json. Cuando el *lockfile* no contiene la dependencia, la arista se marca como faltante (MISSING), y cuando la versión registrada no satisface el rango declarado, como inválida (INVALID) \[50\]. En esta situación, npm ci se detiene con un error \[88\]. La herramienta, en cambio, continúa con las versiones del *lockfile* y marca el análisis, porque ese archivo sigue describiendo lo que se instalaría a partir de él. La Tabla 16 resume las comprobaciones.

**Tabla 16:** Comprobaciones del manifiesto y del *lockfile*

|  |  |  |  |
|:--:|:--:|:--:|:--:|
| **Código** | **Condición** | **Efecto en el análisis** | **Acción sugerida** |
| ADV-01 | No existe package-lock.json ni npm-shrinkwrap.json | Se listan solo las dependencias directas declaradas, sin versiones resueltas. El análisis no se envía y termina con código 2. | Generar el *lockfile* con npm install --package-lock-only |
| ADV-02 | El *lockfile* no es un JSON válido | Igual que en ADV-01. | Regenerar el *lockfile* |
| ADV-03 | El *lockfile* tiene *lockfileVersion* 1 | El análisis se detiene con código 2. | Regenerar el *lockfile* con npm 7 o posterior |
| ADV-04 | Una dependencia de package.json no figura en el *lockfile* o su versión registrada no satisface el rango declarado | El análisis continúa con las versiones del *lockfile*, se marca como posiblemente desactualizado y se listan las dependencias afectadas. | Sincronizar los archivos con npm install |
| ADV-05 | El *lockfile* contiene paquetes que ninguna ruta incorpora | Los paquetes se excluyen del grafo y se informa su cantidad. | Eliminarlos con npm prune |
| ADV-06 | Una dependencia no opcional de un paquete no tiene un paquete correspondiente en el *lockfile* | La arista se omite y el inventario transitivo puede estar incompleto. | Regenerar el *lockfile* |
| ADV-07 | Un paquete no proviene del registro público de npm | El paquete forma parte del grafo, pero no se consulta en fuentes externas (Tabla 17). | Ninguna; es informativa |

Fuente: Elaboración propia en base a \[6, 50, 88\]

En ADV-01 y ADV-02 el análisis no se envía porque, sin versiones resueltas, la correlación tendría que basarse en los rangos declarados, lo que daría lugar a las asociaciones ambiguas que los alcances excluyen (sección 1.4). Las dependencias opcionales que no tienen paquete en el *lockfile* no generan advertencia, porque npm continúa la instalación cuando una dependencia opcional no puede instalarse, por ejemplo, en una plataforma que no admite \[5\].

El origen de cada paquete se clasifica a partir del campo resolved del *lockfile*, según la Tabla 17. Solo los paquetes del registro público se consultan en las fuentes de avisos, por dos razones: las fuentes públicas no registran avisos de paquetes privados, y consultar sus nombres en servicios externos expondría información interna de la organización. Al servicio central se envía la categoría de origen, no la dirección registrada en resolved, que puede revelar servidores internos.

**Tabla 17:** Clasificación del origen de los paquetes

|  |  |  |
|:--:|:--:|:--:|
| **Origen** | **Condición en el *lockfile*** | **Consulta en fuentes externas** |
| Registro público | resolved comienza con <https://registry.npmjs.org/> | Sí |
| Otro registro | resolved es otra dirección HTTP o HTTPS | No |
| Git | resolved comienza con git+ o con el prefijo de un proveedor git | No |
| Local | El paquete es un enlace o una ruta de archivo, incluidos los espacios de trabajo | No |
| Desconocido | El paquete no tiene campo resolved | No |

Fuente: Elaboración propia en base a \[6\]

### ***Construcción del grafo, rutas y profundidad***

El constructor transforma el árbol de Arborist en el grafo dirigido descrito en la sección 2.6.3. Cada vértice representa un paquete en una versión, identificado por su nombre real y su versión, y el proyecto constituye el vértice raíz. Arborist puede representar un mismo paquete y versión en varias ubicaciones de node_modules, o bajo un alias declarado con la forma npm:paquete@versión; en ambos casos, las ubicaciones se combinan en un solo vértice que conserva los nombres declarados y la cantidad de ubicaciones. Para la correlación se utiliza el nombre real, porque es el que registran los avisos. En los enlaces se toma el paquete de destino.

El tipo de cada vértice se obtiene de las marcas que Arborist asigna a cada paquete: producción cuando no tiene ninguna marca; opcional cuando solo se alcanza mediante dependencias opcionales; y desarrollo cuando solo se alcanza desde las devDependencies del proyecto \[50\]. Si un mismo vértice combina ubicaciones con tipos distintos, prevalece el de mayor exposición, en el orden producción, opcional y desarrollo. Por ejemplo, un paquete declarado como dependencia de desarrollo e incorporado también mediante un alias de producción se registra como de producción.

Cada arista del árbol que tiene un paquete de destino se convierte en una arista del grafo, con el rango declarado y su tipo: prod, dev, optional, peer o peerOptional \[50\]. Solo las devDependencies del proyecto generan aristas de tipo dev, porque npm instala las dependencias de desarrollo de la raíz y no las de los paquetes que incorpora \[5\].

**Profundidad.** La profundidad se calcula mediante búsqueda en anchura (BFS) desde la raíz \[68\]. Se realizan dos recorridos:

- Sobre todas las aristas, que da la profundidad del paquete.

- Sin las aristas de tipo dev que salen de la raíz, que da la profundidad de producción. Los paquetes que este recorrido no alcanza son exclusivamente de desarrollo.

El factor de contexto D(h) utiliza la profundidad de producción para los paquetes de producción y opcionales, y la profundidad total para los de desarrollo (sección 4.3.5). Así, un paquete que es dependencia directa de desarrollo y, a la vez, dependencia transitiva de producción a profundidad 3 recibe el contexto de la ruta de producción. Como npm admite dependencias circulares, cada recorrido registra los vértices visitados; cada vértice y cada arista se procesan una sola vez, por lo que el costo del recorrido crece de forma lineal con el número de vértices y aristas \[68\].

**Rutas de incorporación.** Durante el primer recorrido se registran, para cada vértice, sus predecesores a una distancia menor en una unidad. Con ellos se reconstruyen las rutas más cortas desde la raíz, con un máximo de tres por paquete, que puede modificarse con la opción --max-rutas. No se enumeran todas las rutas porque su número puede crecer de forma exponencial: cada nivel en el que dos paquetes incorporan a un mismo tercero duplica la cantidad de rutas posibles.

**Dependencias directas responsables.** Para cada paquete se obtiene el conjunto de dependencias directas desde las que puede alcanzarse, mediante un recorrido inverso desde el paquete hacia la raíz. Este conjunto responde a la pregunta de la historia HU-02, es decir, qué dependencia directa debe actualizarse para corregir una dependencia transitiva, y constituye una entrada del modelo de optimización de la iteración 4.

### ***Envío del análisis al servicio central***

Al terminar el análisis local, la herramienta envía al servicio central el contenido de la Tabla 18. El cuerpo se valida contra el esquema del paquete compartido, por lo que un campo no previsto se rechaza tanto en la herramienta como en el servicio central.

**Tabla 18:** Contenido del análisis enviado al servicio central

|  |  |
|:--:|:--:|
| **Bloque** | **Campos** |
| Ejecución | Identificador de la ejecución generado por la herramienta, fecha y hora, versiones de la herramienta, de Node.js y de npm, archivo de bloqueo utilizado y su *lockfileVersion* |
| Proyecto | Nombre y versión declarados en package.json |
| Paquetes | Por cada vértice: clave dentro del análisis, nombre real, versión, nombres declarados, origen (Tabla 17), tipo, si es dependencia directa, profundidad, profundidad de producción y cantidad de ubicaciones |
| Aristas | Clave del paquete de origen y del de destino, tipo y rango declarado |
| Advertencias | Código (Tabla 16), descripción y paquetes relacionados |
| Resumen | Totales de dependencias directas y transitivas por tipo y profundidad máxima |

Fuente: Elaboración propia

No se envían el código fuente, los scripts declarados en package.json, las direcciones del campo resolved, los valores integrity, las rutas absolutas del equipo ni las variables de entorno.

**Credencial.** La dirección del servicio central y la credencial del proyecto se registran con sgv configurar, que solicita la credencial sin mostrarla en pantalla y la guarda en el directorio de configuración del usuario con permisos de lectura exclusivos para él. En un flujo de integración continua, la credencial se toma de la variable de entorno SGV_CREDENCIAL. La herramienta la envía en el encabezado de autorización y no la incluye en el resumen ni en el documento JSON. El servicio central conserva solo su resumen SHA-256: como la credencial es un valor aleatorio de 32 bytes y no una contraseña elegida por una persona, ese resumen basta para compararla sin almacenarla en texto plano.

**Registro y procesamiento.** El intercambio sigue el flujo de la Figura 3 y se detalla en la Figura 10:

- La herramienta envía el análisis mediante POST /api/v1/analisis.

- El módulo de recepción identifica el proyecto a partir de la credencial y valida el cuerpo. Responde 401 si la credencial no es válida, 413 si el cuerpo supera el tamaño máximo configurado y 422 si su estructura no es válida, por ejemplo, cuando una arista apunta a una clave de paquete inexistente \[63\].

- Dentro de una sola transacción, el servicio central registra el análisis en estado recibido, junto con sus paquetes y aristas, y responde 202 con el identificador asignado \[63\]. Si algún registro falla, no queda un análisis incompleto.

- Un proceso de fondo del mismo servicio toma los análisis en estado recibido mediante una consulta SELECT … FOR UPDATE SKIP LOCKED, que bloquea la fila elegida y omite las bloqueadas por otro proceso \[56\]. Así, cada análisis se procesa una sola vez sin incorporar una cola de mensajes adicional, en coherencia con el atributo de simplicidad operativa (sección 4.1.1). En la iteración 2, el procesamiento recalcula las profundidades con las funciones del paquete compartido, comprueba que coincidan con las recibidas, conserva las calculadas por el servicio central si difieren y marca el análisis como completado. En la iteración 3 se agrega la priorización descrita en la sección 4.3.

- La herramienta consulta GET /api/v1/analisis/{id} cada dos segundos hasta que el estado cambia o vence el tiempo de espera, de 120 segundos por omisión y configurable con --tiempo-espera. Si el tiempo vence, muestra el identificador y la forma de consultarlo después con sgv resultado.

El análisis pasa por los estados recibido, procesando y completado. La iteración 3 agrega completado parcial, cuando una fuente externa no está disponible, y con error. Si el servicio central se reinicia durante el procesamiento, los análisis que permanecen en estado procesando por más de diez minutos vuelven a recibido. Una consulta sobre un análisis de otro proyecto recibe la misma respuesta 404 que un análisis inexistente, de modo que la respuesta no revela qué identificadores existen.

**Reintentos e idempotencia.** Ante un error de red o una respuesta 429 o 5xx, la herramienta repite el envío hasta tres veces, con esperas de 1, 2 y 4 segundos, y con el mismo identificador de ejecución. El par formado por el proyecto y el identificador de ejecución es único en la base de datos. Si llega de nuevo un envío con ese par y el mismo contenido, comprobado mediante el resumen SHA-256 del cuerpo, el servicio central devuelve el análisis ya registrado; si el contenido es distinto, responde 409 \[63\]. De esta forma, una respuesta perdida no genera un segundo análisis.

**Figura 10:** Diagrama de secuencia del envío de un análisis con reintento

Fuente: Elaboración propia

### ***Presentación del resumen en la terminal*** 

Al terminar, la herramienta muestra en la terminal:

- el proyecto, el archivo de bloqueo utilizado y su versión;

- la cantidad de dependencias directas por tipo, la cantidad de dependencias transitivas y la profundidad máxima;

- las advertencias, con su código y la acción sugerida;

- el identificador y el estado del análisis enviado.

Con la opción --formato json, el mismo contenido se genera como un documento JSON, con la estructura de la Tabla 18 más el resultado devuelto por el servicio central, para su uso en flujos automatizados. Los colores se desactivan cuando la salida no es una terminal.

El comando sgv rutas muestra, para un paquete, su versión, su tipo, su profundidad, sus rutas más cortas y las dependencias directas que lo incorporan. En el proyecto de prueba del Anexo 1, la consulta de minimist indica que es una dependencia transitiva de producción a profundidad 2, con la ruta proyecto → mkdirp → minimist, y que mkdirp es la dependencia directa que la incorpora. La Figura 11 muestra el resumen de un análisis.

**Figura 11:** Resumen de un análisis en la terminal

Fuente: Elaboración propia

### ***Pruebas***

Las pruebas de la iteración siguen los niveles de la sección 2.9 y utilizan seis proyectos de prueba cuyos archivos package.json y package-lock.json se escribieron a mano y se mantienen en el repositorio. Como el análisis se basa solo en el *lockfile*, estas pruebas no requieren conexión a Internet ni instalar paquetes.

- **PP-01:** dependencia transitiva incorporada por mkdirp, equivalente al proyecto del Anexo 1.

- **PP-02:** dependencias circulares y en forma de diamante, en la que dos paquetes incorporan a un mismo tercero.

- **PP-03:** dependencia declarada mediante alias, dependencia de desarrollo y dependencia opcional sin paquete en el *lockfile*.

- **PP-04:** package.json que no corresponde al *lockfile* y paquete que ninguna ruta incorpora.

- **PP-05:** paquetes de otro registro, de git y de una ruta local.

- **PP-06:** directorios sin *lockfile*, con *lockfile* dañado y con *lockfileVersion* 1.

Para verificar la fidelidad respecto a npm (sección 4.1.1), el inventario de cada proyecto se compara con el que informa npm ls --all --package-lock-only --json, que también se obtiene solo a partir del *lockfile*. La Tabla 19 presenta los casos de prueba con su resultado esperado.

**Tabla 19:** Casos de prueba de la iteración 2

|  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|
| **Código** | **Nivel** | **Caso** | **Resultado esperado** | **Resultado** |
| P2-01 | Unitaria | Profundidad y ruta en PP-01 | minimist es transitiva de producción con profundidad 2, ruta proyecto → mkdirp → minimist y dependencia directa responsable mkdirp |  |
| P2-02 | Unitaria | Dependencias circulares en PP-02 | El recorrido termina y cada vértice conserva su distancia mínima a la raíz |  |
| P2-03 | Unitaria | Estructura de diamante en PP-02 | El paquete compartido tiene profundidad 3, dos rutas más cortas y una sola dependencia directa responsable |  |
| P2-04 | Unitaria | Límite de rutas | Con --max-rutas 1 se informa una sola ruta por paquete |  |
| P2-05 | Unitaria | Alias y tipo combinado en PP-03 | El alias y la dependencia de desarrollo del mismo paquete y versión forman un solo vértice de producción, que conserva ambos nombres declarados |  |
| P2-06 | Unitaria | Dependencia opcional sin paquete en PP-03 | No se genera advertencia |  |
| P2-07 | Funcional | *Lockfile* ausente en PP-06 | ADV-01, lista de dependencias directas declaradas, sin envío y código de salida 2 |  |
| P2-08 | Funcional | *Lockfile* dañado en PP-06 | ADV-02, distinta de ADV-01, y código de salida 2 |  |
| P2-09 | Funcional | *lockfileVersion* 1 en PP-06 | ADV-03 y código de salida 2 |  |
| P2-10 | Funcional | Manifiesto distinto del *lockfile* en PP-04 | ADV-04 con la dependencia faltante y la de rango insatisfecho, las mismas que npm ls informa como missing e invalid; el análisis continúa |  |
| P2-11 | Funcional | Paquete que ninguna ruta incorpora en PP-04 | ADV-05 para el mismo paquete que npm ls informa como extraneous; el paquete no forma parte del grafo |  |
| P2-12 | Funcional | Origen de los paquetes en PP-05 | Cada paquete recibe el origen de la Tabla 17; el cuerpo enviado no contiene direcciones de resolved |  |
| P2-13 | Funcional | Fidelidad respecto a npm en PP-01 a PP-05 | El conjunto de paquetes con su versión coincide con el de npm ls --all --package-lock-only, sin los paquetes que este marca como extraneous o missing |  |
| P2-14 | Integración | Envío y consulta del análisis | POST responde 202 con un identificador; GET devuelve el estado hasta completado |  |
| P2-15 | Integración | Reintento con el mismo identificador de ejecución | Se registra un solo análisis |  |
| P2-16 | Integración | Mismo identificador de ejecución con otro contenido | Respuesta 409 |  |
| P2-17 | Integración | Credencial inválida | Respuesta 401, código de salida 3 y credencial ausente de la salida |  |
| P2-18 | Integración | Arista hacia una clave inexistente | Respuesta 422 y ningún registro en la base de datos |  |
| P2-19 | Integración | Consulta de un análisis de otro proyecto | Respuesta 404, igual que para un análisis inexistente |  |
| P2-20 | Integración | Reinicio durante el procesamiento | El análisis vuelve a recibido y se procesa una sola vez |  |

Fuente: Elaboración propia

Las pruebas unitarias y funcionales se ejecutan en GitHub Actions con cada envío de cambios al repositorio. Las pruebas de integración utilizan una base de datos PostgreSQL 18 creada como contenedor de servicio dentro del mismo flujo de integración continua \[83\]. Una historia de la iteración se considera terminada cuando cumple sus criterios de la Tabla 14, sus casos de prueba se ejecutan sin errores y el tutor revisa el incremento (sección 3.1).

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

## **Desarrollo del seguimiento de la remediación de vulnerabilidades** 

### ***Historias de usuario y casos de uso***

### ***Gestión de usuarios y proyectos*** 

### ***Estados de remediación y comparación de análisis*** 

### ***Plazos objetivo y reportes*** 

### ***Pruebas***

## **Evaluación del sistema integrado** 

### ***Entorno y proyectos de prueba***

### ***Métricas de evaluación***

### ***Comparación con npm audit y OWASP Dependency-Check***

### ***Resultados y discusión***

\
=

# **CONCLUSIONES Y RECOMENDACIONES** 

## **Conclusiones** 

## **Recomendaciones** 

\
-

# **BIBLIOGRAFÍA** 

1.  Souppaya, M., Scarfone, K. y Dodson, D. (2022). *Secure Software Development Framework* (SSDF) Version 1.1: *Recommendations for Mitigating the Risk of Software Vulnerabilities*. NIST Special Publication 800-218. National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-218

2.  Boyens, J., Smith, A., Bartol, N., Winkler, K., Holbrook, A. y Fallon, M. (2024, 1 de noviembre). Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations (NIST Special Publication 800-161 Rev. 1, Update 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-161r1-upd1

3.  Cybersecurity and Infrastructure Security Agency (CISA), National Security Agency (NSA), Federal Bureau of Investigation (FBI), et al. (2026, 29 de julio). 2026 Minimum Elements for a Software Bill of Materials (SBOM). https://content.govdelivery.com/accounts/USDHSCISA/bulletins/422a7eb

4.  OWASP Foundation. (s. f.). CycloneDX Specification Overview. https://cyclonedx.org/specification/overview/

5.  npm. (s. f.). package.json. npm Documentation. https://docs.npmjs.com/cli/configuring-npm/package-json/

6.  npm. (s. f.). package-lock.json. npm Documentation. https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json

7.  OpenJS Foundation. (s. f.). Introduction to Node.js. Node.js Learn. https://nodejs.org/learn/getting-started/introduction-to-nodejs

8.  Arvanitis, I., Ntousakis, G., Ioannidis, S. y Vasilakis, N. (2022). A systematic analysis of the event-stream incident. En Proceedings of the 15th European Workshop on Systems Security (EuroSec '22) (pp. 22–28). Association for Computing Machinery. https://doi.org/10.1145/3517208.3523753

9.  CERT Coordination Center (CERT/CC). (2025). VU#534320: NPM supply chain compromise exposes challenges to securing the ecosystem from credential theft and self-propagation. https://kb.cert.org/vuls/id/534320

10. Cybersecurity and Infrastructure Security Agency (CISA). (2025, 23 de septiembre). Widespread Supply Chain Compromise Impacting npm Ecosystem. https://content.govdelivery.com/accounts/USDHSCISA/bulletins/3f408db

11. Zerouali, A., Mens, T., Decan, A. y De Roover, C. (2022). On the impact of security vulnerabilities in the npm and RubyGems dependency networks. Empirical Software Engineering, 27(5). https://doi.org/10.1007/s10664-022-10154-1

12. GitHub. (s. f.). REST API endpoints for global security advisories. GitHub Documentation. https://docs.github.com/en/rest/security-advisories/global-advisories

13. National Vulnerability Database (NVD). (s. f.). NVD Developers: Vulnerability API. National Institute of Standards and Technology. https://nvd.nist.gov/developers/vulnerabilities

14. Open Source Vulnerabilities (OSV). (s. f.). CVE-2021-44906: minimist prototype pollution. https://osv.dev/vulnerability/CVE-2021-44906

15. Open Source Vulnerabilities (OSV). (s. f.). CVE-2021-23337: lodash command injection. https://osv.dev/vulnerability/CVE-2021-23337

16. National Vulnerability Database (NVD). (2024). CVE-2024-39338 Detail. National Institute of Standards and Technology. https://nvd.nist.gov/vuln/detail/CVE-2024-39338

17. Open Source Vulnerabilities (OSV). (s. f.). OSV API Documentation. https://google.github.io/osv.dev/api/

18. Forum of Incident Response and Security Teams (FIRST). (2019). Common Vulnerability Scoring System Version 3.1: Specification Document. https://www.first.org/cvss/v3-1/specification-document

19. National Vulnerability Database (NVD). (s. f.). CVE-2021-44906 Detail: minimist prototype pollution. National Institute of Standards and Technology. https://nvd.nist.gov/vuln/detail/CVE-2021-44906

20. National Vulnerability Database (NVD). (s. f.). CVE-2021-23337 Detail: lodash command injection. National Institute of Standards and Technology. https://nvd.nist.gov/vuln/detail/CVE-2021-23337

21. GitHub. (2024). GHSA-8hc4-vh64-cxmj: Server-Side Request Forgery in axios (CVE-2024-39338). GitHub Advisory Database. https://github.com/advisories/GHSA-8hc4-vh64-cxmj

22. Forum of Incident Response and Security Teams (FIRST). (s. f.). Exploit Prediction Scoring System (EPSS): Frequently Asked Questions. https://www.first.org/epss/faq

23. Forum of Incident Response and Security Teams (FIRST). (s. f.). Exploit Prediction Scoring System (EPSS): How It Works. https://www.first.org/epss/how-it-works.html

24. Cybersecurity and Infrastructure Security Agency (CISA). (s. f.). Known Exploited Vulnerabilities (KEV) Catalog. https://www.cisa.gov/known-exploited-vulnerabilities-catalog

25. Forum of Incident Response and Security Teams (FIRST). (s. f.). Using EPSS. https://www.first.org/epss/using-epss

26. Decan, A., Mens, T. y Constantinou, E. (2018). On the impact of security vulnerabilities in the npm package dependency network. En Proceedings of the 15th International Conference on Mining Software Repositories (MSR '18) (pp. 181–191). Association for Computing Machinery. https://doi.org/10.1145/3196398.3196401

27. Zimmermann, M., Staicu, C.-A., Tenny, C. y Pradel, M. (2019). Small World with High Risks: A Study of Security Threats in the npm Ecosystem. En Proceedings of the 28th USENIX Security Symposium (pp. 995–1010). USENIX Association. https://www.usenix.org/conference/usenixsecurity19/presentation/zimmerman

28. OWASP Foundation. (s. f.). OWASP Dependency-Track: Software Supply Chain Security. https://owasp.org/projects/dependency-track

29. npm. (s. f.). npm audit. npm Documentation. https://docs.npmjs.com/cli/commands/npm-audit/

30. OWASP Foundation. (s. f.). OWASP Dependency-Check. https://owasp.org/projects/dependency-check

31. Snyk. (s. f.). Snyk Open Source Documentation. https://docs.snyk.io/

32. Socket. (s. f.). Socket CLI Documentation. https://docs.socket.dev/docs/socket-cli

33. GitHub. (s. f.). About Dependabot alerts. GitHub Documentation. https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-alerts

34. Preston-Werner, T. (s. f.). Semantic Versioning 2.0.0. https://semver.org/

35. GitHub. (s. f.). Dependabot security updates. GitHub Documentation. <https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-security-updates>

36. GitHub. (2022). GHSA-xvch-5gv4-984h: Prototype Pollution in minimist (CVE-2021-44906). GitHub Advisory Database. <https://github.com/advisories/GHSA-xvch-5gv4-984h>

37. GitHub. (s. f.). About the GitHub Advisory Database. GitHub Documentation. <https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/github-advisory-database>

38. GitHub. (s. f.). GitHub Advisory Database. <https://github.com/advisories>

39. OpenJS Foundation. (s. f.). Node.js Releases. <https://nodejs.org/about/releases/>

40. Microsoft. (s. f.). The TypeScript Handbook. TypeScript Documentation. <https://www.typescriptlang.org/docs/handbook/intro.html>

41. Rosenwasser, D. (2026, 23 de marzo). Announcing TypeScript 6.0. TypeScript Blog, Microsoft. <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

42. NestJS. (s. f.). NestJS Documentation: Modules and Providers. <https://docs.nestjs.com/>

43. Curtis, D. (2026, 19 de octubre). NestJS 12: ESM Packages, Standard Schema Validation and Native Observability. InfoQ. <https://www.infoq.com/news/2026/10/nestjs-12-observability/>

44. Prisma Data. (s. f.). Prisma ORM 7 Documentation. <https://www.prisma.io/docs/orm/v7>

45. Prisma Data. (s. f.). Release status. Prisma Documentation. <https://www.prisma.io/docs/prisma-orm/release-status>

46. HiGHS. (s. f.). HiGHS: High performance software for linear optimization. <https://highs.dev/>

47. Huangfu, Q. y Hall, J. A. J. (2018). Parallelizing the dual revised simplex method. Mathematical Programming Computation, 10(1), 119–142. <https://doi.org/10.1007/s12532-017-0130-5>

48. University of Edinburgh, School of Mathematics. (s. f.). Software: Optimization and Operational Research Group. <https://www.maths.ed.ac.uk/school-of-mathematics/research/data-decisions/optimization-and-operational-research/software>

49. Lojkine, O. (s. f.). highs-js: Javascript linear programming library. GitHub. <https://github.com/lovasoa/highs-js>

50. npm. (s. f.). @npmcli/arborist. GitHub. <https://github.com/npm/cli/tree/latest/workspaces/arborist>

51. npm. (s. f.). node-semver: The semantic versioner for npm. GitHub. <https://github.com/npm/node-semver>

52. Holowaychuk, T. J. et al. (s. f.). Commander.js. GitHub. <https://github.com/tj/commander.js>

53. Meta Open Source. (s. f.). React Documentation. <https://react.dev/>

54. Vite. (2026, 12 de marzo). Vite 8.0 is out!. <https://vite.dev/blog/announcing-vite8>

55. Franz, M., Lopes, C. T., Huck, G., Dong, Y., Sumer, O. y Bader, G. D. (2016). Cytoscape.js: a graph theory library for visualisation and analysis. Bioinformatics, 32(2), 309–311. <https://doi.org/10.1093/bioinformatics/btv557>

56. PostgreSQL Global Development Group. (s. f.). PostgreSQL 18 Documentation. <https://www.postgresql.org/docs/18/>

57. PostgreSQL Global Development Group. (2025, 25 de septiembre). PostgreSQL 18 Released!. <https://www.postgresql.org/about/news/postgresql-18-released-3142/>

58. PostgreSQL Global Development Group. (2026, 19 de noviembre). PostgreSQL 19 Released!. <https://www.postgresql.org/about/news/postgresql-19-released-3449/>

59. Docker. (s. f.). Docker Compose. Docker Docs. <https://docs.docker.com/compose/>

60. Richards, M. y Ford, N. (2020). Fundamentals of Software Architecture: An Engineering Approach. O'Reilly Media.

61. Fielding, R. T. (2000). Architectural Styles and the Design of Network-based Software Architectures \[Tesis doctoral, University of California, Irvine\]. <https://ics.uci.edu/~fielding/pubs/dissertation/top.htm>

62. Brown, S. (s. f.). The C4 model for visualising software architecture. <https://c4model.com/>

63. Fielding, R., Nottingham, M. y Reschke, J. (Eds.). (2022). RFC 9110: HTTP Semantics. Internet Engineering Task Force. <https://doi.org/10.17487/RFC9110>

64. Beck, K., Beedle, M., van Bennekum, A., Cockburn, A., Cunningham, W., Fowler, M. et al. (2001). Manifesto for Agile Software Development. <https://agilemanifesto.org/>

65. Sommerville, I. (2016). Software Engineering (10.ª ed.). Pearson.

66. Beck, K. y Andres, C. (2004). Extreme Programming Explained: Embrace Change (2.ª ed.). Addison-Wesley.

67. Schwaber, K. y Sutherland, J. (2020). The Scrum Guide. <https://scrumguides.org/scrum-guide.html>

68. Cormen, T. H., Leiserson, C. E., Rivest, R. L. y Stein, C. (2022). Introduction to Algorithms (4.ª ed.). MIT Press.

69. CVE Program. (s. f.). Process. <https://www.cve.org/About/Process>

70. National Institute of Standards and Technology (NIST). (2026, abril). NIST Updates NVD Operations to Address Record CVE Growth. <https://www.nist.gov/news-events/news/2026/04/nist-updates-nvd-operations-address-record-cve-growth>

71. Open Source Security Foundation (OpenSSF). (s. f.). Open Source Vulnerability format (OSV Schema). <https://ossf.github.io/osv-schema/>

72. Forum of Incident Response and Security Teams (FIRST). (2023). Common Vulnerability Scoring System Version 4.0: Specification Document. <https://www.first.org/cvss/v4.0/specification-document>

73. Jacobs, J., Romanosky, S., Edwards, B., Adjerid, I. y Roytman, M. (2021). Exploit Prediction Scoring System (EPSS). Digital Threats: Research and Practice, 2(3), Article 20. <https://doi.org/10.1145/3436242>

74. Cybersecurity and Infrastructure Security Agency (CISA). (2026, 10 de junio). CISA Releases Binding Operational Directive 26-04 on Prioritizing Security Updates Based on Risk. <https://content.govdelivery.com/accounts/USDHSCISA/bulletins/41b445a>

75. Spring, J. M., Hatleback, E., Householder, A. D., Manion, A. y Shick, D. (2021). Prioritizing Vulnerability Response: A Stakeholder-Specific Vulnerability Categorization (Version 2.0). Software Engineering Institute, Carnegie Mellon University.

76. Wolsey, L. A. (2020). Integer Programming (2.ª ed.). Wiley.

77. Mancinelli, F., Boender, J., Di Cosmo, R., Vouillon, J., Durak, B., Leroy, X. y Treinen, R. (2006). Managing the Complexity of Large Free and Open Source Package-Based Software Distributions. En Proceedings of the 21st IEEE/ACM International Conference on Automated Software Engineering (ASE '06) (pp. 199–208). IEEE. <https://xavierleroy.org/publi/edos-ase06.pdf>

78. Tucker, C., Shuffelton, D., Jhala, R. y Lerner, S. (2007). OPIUM: Optimal Package Install/Uninstall Manager. En Proceedings of the 29th International Conference on Software Engineering (ICSE '07) (pp. 178–188). IEEE. <https://cseweb.ucsd.edu/~lerner/papers/opium.html>

79. Marler, R. T. y Arora, J. S. (2004). Survey of multi-objective optimization methods for engineering. Structural and Multidisciplinary Optimization, 26(6), 369–395. <https://doi.org/10.1007/s00158-003-0368-6>

80. Land, A. H. y Doig, A. G. (1960). An automatic method of solving discrete programming problems. Econometrica, 28(3), 497–520. <https://doi.org/10.2307/1910129>

81. Manning, C. D., Raghavan, P. y Schütze, H. (2008). Introduction to Information Retrieval. Cambridge University Press.

82. GitHub. (s. f.). Planning and tracking with Projects. GitHub Documentation. <https://docs.github.com/en/issues/planning-and-tracking-with-projects>

83. GitHub. (s. f.). GitHub Actions documentation. GitHub Documentation. <https://docs.github.com/en/actions>

84. Cohn, M. (2004). User Stories Applied: For Agile Software Development. Addison-Wesley.

85. npm. (s. f.). Registry API. GitHub. <https://github.com/npm/registry/blob/main/docs/REGISTRY-API.md>

86. NGINX. (s. f.). NGINX Documentation. <https://nginx.org/en/docs/>

87. Forum of Incident Response and Security Teams (FIRST). (s. f.). Exploit Prediction Scoring System (EPSS): API. <https://www.first.org/epss/api>

88. npm. (s. f.). npm ci. npm Documentation. <https://docs.npmjs.com/cli/commands/npm-ci/>

89. National Vulnerability Database (NVD). (s. f.). Start Here: Rate Limits. National Institute of Standards and Technology. <https://nvd.nist.gov/developers/start-here>

90. Cybersecurity and Infrastructure Security Agency (CISA). (s. f.). Known Exploited Vulnerabilities Catalog (JSON). <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json>

91. GitHub. (s. f.). Rate limits for the REST API. GitHub Documentation. <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>

92. Forum of Incident Response and Security Teams (FIRST). (s. f.). Exploit Prediction Scoring System (EPSS). <https://www.first.org/epss/>

93. npm. (s. f.). npm update. npm Documentation. <https://docs.npmjs.com/cli/commands/npm-update/>

94. ISO/IEC/IEEE. (2015). *ISO/IEC/IEEE 15288:2015. Systems and software engineering — System life cycle processes*. International Organization for Standardization.

95. SEBoK Editorial Board. (s. f.). System Integration. En *Guide to the Systems Engineering Body of Knowledge (SEBoK)*. [<u>https://sebokwiki.org/wiki/System_Integration</u>](https://sebokwiki.org/wiki/System_Integration)

96. MITRE. (s. f.). CWE-1321: Improperly Controlled Modification of Object Prototype Attributes ('Prototype Pollution'). Common Weakness Enumeration. [<u>https://cwe.mitre.org/data/definitions/1321.html</u>](https://cwe.mitre.org/data/definitions/1321.html)

97. MDN Web Docs. (s. f.). JavaScript prototype pollution. [<u>https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/Prototype_pollution</u>](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/Prototype_pollution)

98. Committee on National Security Systems. (2022). *CNSSI 4009: Committee on National Security Systems (CNSS) Glossary*.

# **ANEXOS**

## **Anexo 1. Ruta de incorporación de una dependencia transitiva vulnerable**

El Anexo 1 muestra un caso de este tipo con los paquetes mkdirp y minimist.

Versiones utilizadas: Node.js 22.14.0 y npm 10.9.2

Fecha de ejecución: 1 de diciembre de 2026

**Figura A1: Árbol de incorporación de minimist en el proyecto de prueba**

<img src="media/image15.png" style="width:6.26772in;height:2.16667in" />

<img src="media/image6.png" style="width:6.26772in;height:2.48611in" />

Fuente: Elaboración propia

\
-

## **Anexo 2. Avisos del ecosistema npm en GitHub Advisory Database según su tipo** 

Resultado de filtrar GitHub Advisory Database por el ecosistema npm y por tipo de aviso: revisados, no revisados y de malware. Los avisos no revisados se publican de forma automática a partir de la NVD, sin la revisión que verifica el ecosistema y el paquete afectado \[37\]. La Figura A2-b muestra los avisos no revisados que aparecen al filtrar por el ecosistema npm.

Fecha de consulta: 1 de diciembre de 2026

**Figura A2: Avisos del ecosistema npm en GitHub Advisory Database**

**A2-a:** Revisados

<img src="media/image7.png" style="width:6.26772in;height:4.30556in" />

**A2-b:** No revisados

<img src="media/image13.png" style="width:6.26772in;height:3.375in" />

**A2-c:** Malware

<img src="media/image10.png" style="width:6.26772in;height:3.375in" />

Fuente: Elaboración propia en base a \[38\]

\
-

## **Anexo 3. Reporte de npm audit sobre el proyecto de prueba**

Resultado de ejecutar npm audit sobre el proyecto de prueba descrito en el Anexo 1. El reporte muestra el nivel de severidad asignado a cada hallazgo y la forma de corrección indicada por la herramienta, que en este caso requiere la opción --force \[29\].

Fecha de ejecución: 1 de diciembre de 2026

Versiones utilizadas: Node.js 22.14.0 y npm 10.9.2

**Figura A3: Reporte de npm audit del proyecto de prueba**

<img src="media/image4.png" style="width:5.30729in;height:5.50852in" />

<img src="media/image2.png" style="width:5.47129in;height:5.6681in" />

<img src="media/image5.png" style="width:6.26772in;height:2.83333in" />

Fuente: Elaboración propia

[^1]: Debilidad propia de JavaScript en la que un atacante agrega o modifica propiedades del prototipo de un objeto. Todos los objetos que derivan de él heredan esas propiedades, por lo que el cambio alcanza partes de la aplicación a las que el atacante no tiene acceso directo. MITRE la cataloga como CWE-1321 \[96, 97\].

[^2]: Billetera de criptomonedas cuyo árbol de dependencias incorporaba event-stream \[8\].

[^3]: Un sistema es una combinación de elementos que interactúan, organizados para lograr uno o más propósitos declarados \[94\]. Un sistema integrado es aquel cuyos elementos, desarrollados por separado, se combinan y verifican para que funcionen correctamente como un todo \[95\]. En este proyecto, esos elementos son la herramienta de línea de comandos, el servicio central y la aplicación web, que comparten un mismo modelo de datos.

[^4]: Modelo matemático que minimiza o maximiza una función lineal con variables que solo toman valores enteros; véase la sección 2.8.1 \[76\].

[^5]: Porción del riesgo que permanece después de aplicar los controles o contramedidas \[2\].

[^6]: Métricas que comparan los resultados de un sistema con una lista de referencia; véase la sección 2.9.4 \[81\].

[^7]: Campo de package-lock.json que indica la versión de su formato; véase la sección 2.6.2 \[6\].

[^8]: Vulnerabilidad que no es conocida previamente. Un ataque de día cero es el que la aprovecha \[98\].
