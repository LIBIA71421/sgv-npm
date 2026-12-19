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
