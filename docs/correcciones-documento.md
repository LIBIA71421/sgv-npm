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

**Decisión:** Nginx es el único punto de entrada al servidor, tanto para el navegador como para la CLI. Nginx atiende HTTPS y reenvía las solicitudes de la API al servicio central por HTTP, por la red interna. El servicio central no se expone fuera del servidor.

**Propuesta:**
> Las comunicaciones que salen del servidor del sistema utilizan HTTPS: las de la CLI y del navegador hacia el servidor, y las del servicio central hacia los servicios externos. El contenedor de la aplicación web, con Nginx, es el único punto de entrada al servidor: atiende las conexiones HTTPS y reenvía las solicitudes de la API, tanto las de la CLI como las del navegador, al servicio central por HTTP. Esa conexión y la del servicio central con la base de datos, por TCP, pasan por la red interna de Docker Compose, que no se expone fuera del servidor. Entre la CLI, la aplicación web y el servicio central se emplea una API REST con mensajes JSON [61, 63].

**Motivo:** las Figuras 2 y 6 muestran la conexión entre la aplicación web y el servicio central como «HTTP /api», por la red interna. La 4.1.4 también describe la conexión a PostgreSQL por TCP en la red interna. Así que el texto «Todas las comunicaciones… HTTPS» contradice dos conexiones del propio documento. Si la CLI entra por Nginx, basta con un solo certificado TLS, el de Nginx, y el servicio central no necesita exponer ningún puerto.

### 2.1 Cambios relacionados con la entrada por Nginx

**Figura 2 (despliegue), ya corregida en el JSON:** la flecha «HTTPS · REST/JSON, credencial del proyecto» sale de la Herramienta CLI y ahora llega al contenedor **Aplicación web (Nginx)**, no al Servicio central. La flecha «HTTP /api, red interna», de la aplicación web al servicio central, se mantiene.

**Figuras 3, 6 y 7: sin cambios.** Representan la comunicación lógica: la CLI usa la API del servicio central. Nginx solo reenvía las solicitudes, y el nivel 2 de C4 no muestra los proxies inversos dentro de un contenedor.

**Sección 4.1.2 (Arquitectura de despliegue), viñeta «Aplicación web»**

**Dice:**
> **Aplicación web:** un servidor Nginx entrega los archivos estáticos compilados con Vite y redirige las solicitudes de la API al servicio central. Así, el navegador accede a la aplicación y a la API desde un mismo origen [86].

**Propuesta:**
> **Aplicación web:** un servidor Nginx entrega los archivos estáticos compilados con Vite y redirige las solicitudes de la API al servicio central. Es el único contenedor accesible desde fuera del servidor: atiende las conexiones HTTPS del navegador y de la CLI. Así, el navegador accede a la aplicación y a la API desde un mismo origen [86], y el servicio central solo es accesible desde la red interna.

**Sección 4.1.3 (Selección de tecnologías), párrafo «Despliegue», última oración**

**Dice:**
> El contenedor de la aplicación web utiliza Nginx para entregar los archivos estáticos y redirigir las solicitudes de la API al servicio central, de modo que el navegador accede a ambos desde un mismo origen [86].

**Propuesta:**
> El contenedor de la aplicación web utiliza Nginx para entregar los archivos estáticos y redirigir al servicio central las solicitudes de la API, tanto del navegador como de la CLI. Así, el navegador accede a ambos desde un mismo origen [86], y el servidor expone un único punto de entrada con HTTPS.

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

**Decisión:** se usan `id_ejecucion` (uuid) y `hash_cuerpo` (varchar), con restricción única sobre (`proyecto_id`, `id_ejecucion`), en la migración 0001_proyectos_analisis_grafo. La Tabla 28 ya menciona el par único, así que no cambia.

---

## Después de aplicar los cambios

1. Actualizar los diagramas en draw.io, exportar de nuevo el JSON y reemplazar la imagen en el .docx.
2. Volver a convertir el .docx: `docs/especificacion/` se regenera desde él.
