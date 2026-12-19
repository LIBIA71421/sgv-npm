# Correcciones propuestas para el documento (avance 50 %)

Estas son diferencias entre las figuras y el texto del documento. En cada una se indica dónde está, qué dice hoy y qué se propone. Las figuras ya están corregidas en `docs/figuras/*.json`. El texto de `docs/especificacion/` no se modificó: se volverá a generar desde el .docx cuando aplique estos cambios.

Las exportaciones JSON no guardan posiciones ni estilos. Por eso, cada cambio de figura debe hacerse también en el archivo original de draw.io, y la imagen debe volver a insertarse en el .docx.

---

## 1. Figura 3: condición del bucle de consulta

**Dónde:** sección 4.1.4, Figura 3 (Flujo de comunicación de un análisis), recuadro del fragmento `loop`.

**Dice:** «Hasta que el estado sea procesado»

**Propuesta:** «Hasta que el procesamiento termine»

**Motivo:** «procesado» no es un estado del análisis. La sección 4.2.5 define recibido, procesando y completado, y la iteración 3 agrega completado parcial y con error. El texto de 4.1.4 ya dice «hasta que el procesamiento termina», así que la propuesta lo repite y sirve para todas las iteraciones.

---

## 2. Protocolo dentro del servidor del sistema

**Dónde:** sección 4.1.4 (Arquitectura de comunicación), primer párrafo.

**Dice:**
> Todas las comunicaciones del sistema utilizan HTTPS. Entre la CLI, la aplicación web y el servicio central se emplea una API REST con mensajes JSON [61, 63].

**Propuesta:**
> Las comunicaciones que salen del servidor del sistema utilizan HTTPS: entre la CLI y el servicio central, entre el navegador y la aplicación web, y entre el servicio central y los servicios externos. Dentro del servidor, Nginx reenvía las solicitudes de la API al servicio central por HTTP, y el servicio central accede a la base de datos por TCP, ambos a través de la red interna de Docker Compose, que no se expone fuera del servidor. Entre la CLI, la aplicación web y el servicio central se emplea una API REST con mensajes JSON [61, 63].

**Motivo:** las Figuras 2 y 6 muestran la conexión entre la aplicación web y el servicio central como «HTTP /api», por la red interna. La 4.1.4 también describe la conexión a PostgreSQL por TCP en la red interna. Así que el texto «Todas las comunicaciones… HTTPS» contradice dos conexiones del propio documento. Las figuras no cambian.

**Por confirmar:** en la Figura 2, la CLI se conecta con HTTPS directamente al servicio central, sin pasar por Nginx. Eso obliga a que NestJS tenga su propio certificado TLS. La otra opción es que la CLI también entre por Nginx, como el navegador; en ese caso, la flecha de la Figura 2 debería llegar al contenedor de la aplicación web. Ninguna de las dos se contradice con el texto actual, pero conviene elegir una antes de la iteración 2.

---

## 3. Nombre del contenedor web

**Dónde:**

| Figura | Dice | Propuesta |
|--------|------|-----------|
| Figura 2 (despliegue) | «Aplicacion web» | «Aplicación web» |
| Figura 6 (C4 contenedores) | «Plataforma web» | «Aplicación web» |
| Figura 7 (C4 componentes), contenedor | «Aplicacion web» | «Aplicación web» |
| Figura 7, componente Autenticación y usuarios | «Sesiones de la plataforma web» | «Sesiones de la aplicación web» |

**Motivo:** el texto (4.1.2, 4.1.3, 4.1.4 y 4.1.6) usa siempre «aplicación web». En la Figura 2 y en el contenedor de la Figura 7 falta la tilde.

---

## 4. Figura 4: identificador de ejecución en `analisis`

**Dónde:** sección 4.1.5 (Modelo de datos), Figura 4, tabla `analisis`, y el párrafo «Análisis y grafo».

**Dice (figura):** `analisis` tiene id, proyecto_id, ejecutado_en, version_node, version_npm, version_lockfile, estado y advertencias.

**Propuesta (figura):** agregar dos columnas:

| Columna | Tipo | Uso |
|---------|------|-----|
| id_ejecucion | uuid | Identificador de la ejecución generado por la herramienta (Tabla 18). Único junto con proyecto_id. |
| hash_cuerpo | varchar | Resumen SHA-256 del cuerpo recibido, para distinguir un reintento (mismo contenido) de un conflicto 409. |

**Dice (texto):**
> analisis registra cada ejecución de la CLI con su fecha, las versiones de Node.js y npm, la versión del *lockfile*, su estado de procesamiento y sus advertencias.

**Propuesta (texto):**
> analisis registra cada ejecución de la CLI con su identificador de ejecución, su fecha, las versiones de Node.js y npm, la versión del *lockfile*, el resumen SHA-256 del cuerpo recibido, su estado de procesamiento y sus advertencias.

**Motivo:** la Tabla 28 exige «par proyecto e identificador de ejecución único en analisis». La sección 4.2.5 (Reintentos e idempotencia) compara el resumen SHA-256 del cuerpo para responder 409, y las pruebas P2-15 y P2-16 dependen de ambos datos. La Figura 4 no tiene dónde guardarlos.

**Por confirmar:** los nombres `id_ejecucion` y `hash_cuerpo` y el tipo `uuid` son una propuesta que sigue el estilo de las demás columnas, como `hash_contrasena` y `hash_credencial`. La Tabla 18 no fija el formato del identificador. Si prefiere otro, se usará el suyo en la migración 0001.

---

## Después de aplicar los cambios

1. Actualizar los diagramas en draw.io, exportar de nuevo el JSON y reemplazar la imagen en el .docx.
2. Volver a convertir el .docx: `docs/especificacion/` se regenera desde él.
