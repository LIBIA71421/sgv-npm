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

<img src="media/image13.png" style="width:6.30676in;height:8.78481in" />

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

<img src="media/image10.png" style="width:6.77612in;height:8.53616in" />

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

<img src="media/image8.png" style="width:6.60425in;height:8.50955in" />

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

<img src="media/image15.png" style="width:6.23114in;height:8.83689in" />

Fuente: Elaboración propia

**Figura 6:** Diagrama C4 de nivel 2 (contenedores del sistema)

<img src="media/image3.png" style="width:6.89809in;height:7.62136in" />

Fuente: Elaboración propia

**Figura 7:** Diagrama C4 de nivel 3 (componentes del servicio central)

<img src="media/image16.png" style="width:6.89021in;height:7.93064in" />

Fuente: Elaboración propia
