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
