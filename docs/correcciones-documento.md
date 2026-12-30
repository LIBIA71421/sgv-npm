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

## 5. Revisión de los prompts frente a la especificación (método spec-kit)

**Fecha:** 29/12/2026, actualizada con el orden de ejecución y los prompts nuevos. **Método:** se aplicaron los criterios de los comandos `/speckit.analyze` y `/speckit.clarify` de [github/spec-kit](https://github.com/github/spec-kit) (v1.5.1), sin instalar `specify` en el repositorio. Equivalencias usadas:

| spec-kit | En este repositorio |
|----------|---------------------|
| Constitución (`constitution.md`) | `CLAUDE.md` |
| `spec.md` y `plan.md` | `docs/especificacion/` (Capítulo 3 y secciones 4.1 a 4.4) |
| `data-model.md` | Sección 4.1.5, Figura 4, Tabla 28 y 4.4.3 |
| `tasks.md` | `docs/PROMPTS/`, en el orden de ejecución de 5.1 |

**Estado del repositorio al revisar:** el Prompt 0 está aplicado. El Project n.º 4 se llama «SGV - Gestion de vulnerabilidades npm». El repositorio no tiene issues ni las etiquetas OE1 a OE6, y `apps/`, `packages/`, `fixtures/` y `scripts/` están vacíos.

Severidad según spec-kit: **CRÍTICA**, contradice una regla obligatoria de `CLAUDE.md` o bloquea la funcionalidad base; **ALTA**, conflicto entre documentos o una prueba que no puede pasar como está escrita; **MEDIA**, ambigüedad o caso límite sin definir; **BAJA**, redacción.

### 5.1 Orden de ejecución

| Paso | Prompt | Alcance | Casos de prueba |
|-----:|--------|---------|-----------------|
| 1 | 0 | Especificación en Markdown, `CLAUDE.md` y primer commit (aplicado) | — |
| 2 | 1 | Etiquetas, campos, issues y vistas del Project | — |
| 3 | 2 | Monorepo, Docker Compose e integración continua (OE1) | Pruebas humo |
| 4 | 3 | Proyectos PP-01 a PP-06 y pruebas que fallan | P2-01 a P2-13 |
| 5 | 4 | Implementación de HU-01 a HU-03 | P2-01 a P2-13 |
| 6 | 5 | HU-04, migración 0001 y `proyecto:crear` | P2-14 a P2-20 |
| 7 | 6 | Respuestas registradas de las fuentes y pruebas que fallan | P3-01 a P3-15 |
| 8 | 7 | Implementación de OE3, migración 0002 y `analisis:reprocesar` | P3-01 a P3-20 |
| 9 | 10 | Respuestas del registro de npm y pruebas que fallan | P4-01 a P4-13 y P4-18 |
| 10 | 11 | Versiones candidatas y restricciones | P4-01 a P4-05 y P4-14 |
| 11 | 12 | Modelo con highs-js, migración 0003 y CLI de la propuesta | P4-06 a P4-13 y P4-15 a P4-18 |
| 12 | 8B | Figuras 2 a 19 en draw.io | — |
| 13 | 13 | Resultados de las Tablas 19, 29 y 37, capturas y tablero | — |
| 14 | 9 | Texto para el .docx | — |

El antiguo Prompt 8 ya no existe: lo reemplazan el 8B (figuras) y el 13 (resultados).

### 5.2 Hallazgos abiertos

La columna «Corregir en» indica el prompt o el archivo que debe cambiar antes de ejecutarse.

| ID | Severidad | Corregir en | Hallazgo | Recomendación |
|----|-----------|-------------|----------|---------------|
| C1 | CRÍTICA | `CLAUDE.md`; Prompts 4, 5, 7, 11, 12, 13 y 9 | El documento (3.1, 4.2.7 y 4.3.7) exige que el tutor revise una historia antes de darla por terminada. Con el flujo de `CLAUDE.md`, el PR lleva «Closes #n» y el issue pasa a Terminado al integrarse, sin esa revisión. El Prompt 13 (punto 5) tampoco la menciona. | Decidir (D1). Opción cercana al texto: el PR de una historia lleva «Refs #n», y la historia se cierra a mano después de la revisión del tutor, con un comentario que lo registre. Las tareas pueden seguir usando «Closes #n». |
| C3 | ALTA | Prompt 2 | El patrón `.env*` del `.gitignore` también ignora `.env.example`, que el Prompt 2 debe versionar. | Agregar `!.env.example` al `.gitignore`. |
| C4 | ALTA | `CLAUDE.md`; Prompt 1 | La iteración 4 ya tiene prompts (10 a 12) y casos asignados, pero `CLAUDE.md` todavía no incluye como contrato la Tabla 31 (`--propuesta`, `--pesos` y sus rutas), los códigos P4-01 a P4-18 (Tabla 37), la migración `0003_propuestas` ni el comando `analisis:reprocesar`. Además, el Prompt 1 dice «HU-13: sin casos por ahora» y no menciona HU-10 a HU-12. | Agregar esos elementos a «Fuente de verdad» de `CLAUDE.md`. En el Prompt 1, escribir «HU-10 a HU-13: sin casos por ahora». |
| C5 | ALTA | Prompt 1 (punto 2) | La Iteración 4 aparece como «04/01/2026 – 07/01/2027». El año de inicio está mal, porque daría una iteración de un año que empieza antes que la Iteración 1. Además, el prompt dice usar «las fechas de la Tabla 10», que fija del 18/12/2026 al 10/01/2027, y quedan sin iteración los días 08 a 10/01/2027. | Decidir (D2). Recomendado: usar las fechas de la Tabla 10, porque el Prompt 9 la conserva como planificación y las fechas reales salen de `tablero-ejecucion.md`. |
| U2 | ALTA | Prompts 5 y 7 | El Prompt 5 ya agrega columnas a `analisis`, pero no `procesando_desde`, que hace falta para devolver un análisis a recibido a los 10 minutos (P2-20). Tampoco agrega `fecha_corte` («cada análisis registra su fecha de corte», 4.3.3), que `analisis:reprocesar` (Prompt 7) y P3-19 necesitan. | Agregar `procesando_desde timestamptz` en el Prompt 5 (migración 0001) y `fecha_corte timestamptz` en el Prompt 7 (migración 0002, como alteración de `analisis`). |
| U3 | ALTA | Prompt 5 | La Figura 4 da a `proyectos` una llave foránea `usuario_id` hacia `usuarios`, pero `usuarios` se crea en la iteración 5. El Prompt 5 no dice qué hacer con ella. | En 0001, crear `proyectos` sin `usuario_id`, agregarlo en la migración de la iteración 5 e indicarlo en 4.3.6. |
| I1 | ALTA | Prompt 7 («Prioridad»); 4.3.5 | El Prompt 7 dice «D(h) con los valores de la Tabla 25». Con el f(d) redondeado de esa tabla (0,67 y 0,57), el caso C da 0,3473 en lugar de 0,3470 y el D, 0,6032 en lugar de 0,6034, así que P3-13 falla con tolerancia 0,0001. La Tabla 27 usa la fórmula exacta 1 / (1 + 0,25·(d − 1)). | En el Prompt 7, cambiar a «con la fórmula de f(d) de 4.3.5 y los valores t(p) de la Tabla 25». Fijar también el redondeo de P(h) en mitad hacia arriba, igual que `numeric(·,4)` de PostgreSQL (el caso F, 0,20415, queda en el punto medio). |
| I2 | ALTA | Prompt 7; Tabla 29 (P3-17) | 4.3.3 dice que cada adaptador «repite la consulta hasta tres veces»: un intento más tres reintentos. El Prompt 7 y P3-17 simulan «tres respuestas 503», así que la cuarta consulta tendría éxito y no habría ADV-08. El Prompt 11 hereda la misma política para el registro de npm. | En el Prompt 7, simular 503 en todos los intentos (cuatro) y corregir P3-17 en el documento. Fijar las esperas de los adaptadores, por ejemplo 1, 2 y 4 s, como en la CLI. |
| I3 | ALTA | Prompt 2 (punto 6) | La corrección 2 decidió que Nginx atiende HTTPS para el navegador y la CLI. El Prompt 2 no configura TLS: no hay certificado ni puerto 443, y no se indica cómo confía la CLI en un certificado local. | Agregar un certificado local (autofirmado o mkcert, fuera del repositorio), el puerto 443 con redirección desde el 80, y `NODE_EXTRA_CA_CERTS` para la CLI en desarrollo. Agregar a `.env.example` las rutas del certificado. |
| G5 | ALTA | Prompt 9 | El Prompt 9 no está actualizado para la iteración 4. Sus adjuntos no incluyen `tabla-37.md` ni `propuesta-pp01.txt`, y el punto 4 solo completa las Tablas 19 y 29 (4.2.7 y 4.3.7), no la Tabla 37 (4.4.5). | Agregar esos dos adjuntos y la sección 4.4.5 con la Tabla 37 al punto 4. |
| U4 | MEDIA | Prompt 7 | `npm run analisis:reprocesar` resuelve la falta de interfaz para la fecha de corte, pero el comando no figura en la Tabla 21, y el prompt no pide registrarlo. | Registrarlo en `docs/desviaciones.md` y proponer en este archivo una fila nueva para la Tabla 21 (actor: Administrador del sistema). |
| I4 | MEDIA | Prompt 5 (punto 6); 4.2.5 | El Prompt 5 consulta «cada 2 s durante 120 s», sin decir cuándo detenerse. 4.2.5 dice «hasta que el estado cambia», pero el paso de recibido a procesando ya es un cambio de estado. El Prompt 8B ya dibuja «hasta un estado final». | En el Prompt 5 y en 4.2.5: «hasta un estado final: completado, completado parcial o con error». |
| I5 | MEDIA | Prompt 5; Figura 4 | Los nombres de columna del Prompt 5 no coinciden con los de la Figura 4: `fecha_ejecucion` en lugar de `ejecutado_en`, `lockfile_version` en lugar de `version_lockfile` y `tipo` en lugar de `tipo_dependencia`. `CLAUDE.md` declara contrato los nombres de las tablas, y el Prompt 8B dibujará la Figura 4 con los del código. | Decidir (D3). Recomendado: usar en el Prompt 5 los nombres de la Figura 4 y agregar con nombre nuevo solo las columnas que no están en ella. |
| A1 | MEDIA | Prompts 5 y 7; 4.2.5 | Los estados, la clasificación y el nivel solo aparecen en prosa («completado parcial», «con error»), sin valores literales para la API, la base de datos y Zod. El Prompt 12 agrega más estados en prosa: óptima, factible no óptima y error de verificación. | Fijar los valores: `recibido`, `procesando`, `completado`, `completado_parcial` y `con_error`; `confirmada` y `no_concluyente`; `critica`, `alta`, `media` y `baja`; `optima`, `factible_no_optima` y `error_verificacion`. |
| A2 | MEDIA | Prompt 7; Tabla 16 | ADV-08 y ADV-09 no figuran en la Tabla 16: no tienen condición, efecto ni acción sugerida, y la HU-03 exige las tres. Tampoco se dice que las genera el servicio central y no la CLI. | Agregar sus filas a la Tabla 16, o crear una tabla de advertencias del servicio central en 4.3.3. |
| A3 | MEDIA | Prompt 7; Tabla 21 | La CLI recibe `--hallazgo <vulnerabilidad>` (CVE o GHSA), y la ruta, un `hallazgoId`. Una misma vulnerabilidad puede estar en varios paquetes o versiones, y no se dice si `hallazgoId` es de `hallazgos_proyecto` o de `detecciones`. | Definir `hallazgoId` como el id de `detecciones`. Si la CLI encuentra varias coincidencias, las lista y termina con código 1. |
| A4 | MEDIA | Prompt 7; 4.3.5 | El último criterio de desempate es «por identificador». Si es el identificador unificado, dos hallazgos de la misma vulnerabilidad en paquetes distintos siguen empatados, y P3-15 no queda garantizado. | Terminar el desempate con: identificador unificado, nombre del paquete y versión. |
| A5 | MEDIA | Prompts 7 y 11; 4.3.3 | No se define dónde se guarda la copia local de KEV ni su fecha, que ADV-09 necesita. Tampoco la granularidad de la clave de caché en `consultas_fuente`: una clave por lote de hasta 1.000 paquetes impide reutilizar la respuesta de un paquete en otro proyecto. | Guardar una entrada por fuente y paquete (por CVE en NVD y EPSS, y por paquete en el registro de npm), aunque la consulta se haga por lotes. El catálogo KEV se guarda como una entrada con su fecha de descarga. |
| A6 | MEDIA | Prompt 2 (punto 3); Tabla 15 | `--max-rutas` y `--tiempo-espera` solo aparecen en el texto, y el Prompt 2 declara «las opciones de la Tabla 15», así que quedarían fuera. Ya están `--propuesta` y `--pesos` (Tabla 31). | En el Prompt 2, listar `sgv rutas <paquete> [--max-rutas n]` y `sgv analizar [--tiempo-espera s]`, y agregarlos a la Tabla 15. |
| A7 | MEDIA | Prompt 3 (PP-01) | La versión de mkdirp sigue en blanco («______»). En el Anexo 1 solo está dentro de la imagen (Figura A1), y ese anexo usa Node.js 22.14.0 y npm 10.9.2. P4-15 y el Prompt 12 suponen mkdirp de la clase 0.5.x. | Decidir (D4). Si la versión no es 0.5.x, revisar P4-15. Registrar en el README de PP-01 la versión de npm usada. |
| G2 | MEDIA | Prompt 1 (punto 2) | El Prompt 1 no configura los flujos automáticos del Project (elemento agregado → Pendiente, cerrado → Terminado, PR integrado → Terminado, reabierto → En desarrollo). `CLAUDE.md`, el Prompt 13 y el Prompt 9 dependen de ellos, y la API no permite configurarlos. | Pedir en el Prompt 1 los clics exactos en Workflows y comprobarlos antes del Prompt 2. |
| G4 | MEDIA | Prompt 8B | (a) El issue «Figuras de las iteraciones 1 a 3», con OE1 a OE3, y el commit «figuras 2 a 16» no cubren las Figuras 17 a 19 de la iteración 4. (b) Dice que las Figuras 11 y 15 son del «Prompt 8», que ya no existe; ahora son del 13. (c) `docs/figuras/fuentes/` no existe, y los JSON no guardan posiciones ni estilos, así que las Figuras 2 a 7 se reconstruirían con otro diseño. (d) Crea `docs/figuras/indice-figuras.md`, que repite la lista de figuras de `docs/especificacion/indice.md`. (e) «Agrega también las columnas de U1, U2 y U3; si no, avísame» no dice qué condición se comprueba. (f) Remite a la sección 5.1 de este archivo; los hallazgos ahora están en 5.2. | (a) «Figuras de las iteraciones 1 a 4», con OE1 a OE4, y «figuras 2 a 19». (b) Cambiar a Prompt 13. (c) Copiar antes a `docs/figuras/fuentes/` los originales .drawio de las Figuras 1 a 7. (d) Actualizar la lista de `indice.md` o enlazarla. (e) «Si alguna no está en `schema.prisma`, avísame y no la dibujes». (f) Cambiar «5.1» por «5.2». |
| G6 | MEDIA | Prompt 10 | El Prompt 10 edita `docs/especificacion/04-4-iteracion-4.md` y registra el cambio en `docs/desviaciones.md`. Pero `docs/especificacion/` se regenera desde el .docx, así que el cambio se perdería, y `desviaciones.md` es para diferencias de la implementación. | Registrar la corrección de la Tabla 37 en este archivo y aplicarla en el .docx (el Prompt 9 ya lo pide para P4-09). Si se edita el .md, que sea con una nota de cambio provisional. |
| G7 | MEDIA | Prompts 10, 11 y 12 | Las respuestas del registro de npm (Prompt 10) tendrán una fecha posterior a las de las fuentes de avisos (Prompt 6). Si se reprocesa PP-01 con la fecha de corte de las respuestas de avisos, no habrá respuestas del registro anteriores a esa fecha, y la propuesta no podrá calcularse. | En P4-15, inyectar las respuestas registradas sin fecha de corte. Antes de OE6, registrar todas las fuentes el mismo día. Definir qué pasa sin respuesta del registro (D5). |
| E1 | MEDIA | Prompt 9; 3.2 | El texto de 3.2 dice que en el hito del 17/12/2026 «se presentan concluidas las iteraciones 2 y 3», pero al 29/12/2026 no hay código. | Conservar la Tabla 10 como planificación, usar solo fechas reales en «Ejecución de las iteraciones 1 a 4» y revisar en 3.2 la frase del hito del 50 % para que no afirme algo que la evidencia no respalda. No modificar fechas en git ni en el tablero. |
| C2 | BAJA | `CLAUDE.md` y Prompt 1 | El Project ya se renombró a «SGV - Gestion de vulnerabilidades npm», pero el texto dice «SGV – Gestión de vulnerabilidades npm» (con raya y tilde). `gh` lo encuentra por su número, 4. | Usar el mismo nombre en los tres lugares. |
| A8 | BAJA | Prompt 5; 4.2.5 | No se fijan el tamaño máximo del cuerpo (413) ni el esquema del encabezado de autorización. | 5 MB configurable por omisión y `Authorization: Bearer <credencial>`. |
| A9 | BAJA | Prompt 5; 4.2.5 | El texto dice que, si las profundidades difieren, se indica «en el resultado», sin decir dónde. | Una entrada en `analisis.advertencias` con un código propio, o en `resumen`. |
| G3 | BAJA | `CLAUDE.md` | `gh issue` no tiene un subcomando para sub-issues. | Usar `gh api` sobre `/repos/{owner}/{repo}/issues/{n}/sub_issues`. |
| E2 | BAJA | 4.2.7 | El texto dice que los proyectos de prueba «se escribieron a mano», pero el Prompt 3 genera PP-01 con npm. | «se generaron con npm o se escribieron a mano, según se indica en cada proyecto». |
| E3 | BAJA | 4.1.4 | Dice que la credencial «se genera en la aplicación web». En las iteraciones 2 a 4 se genera con `npm run proyecto:crear`. | Agregar «(a partir de la iteración 5; antes, con el comando de la sección 4.2.1)». |
| E4 | BAJA | Prompt 3 (PP-02) | Los paquetes ficticios `sgv-pp02-*` tienen `resolved` del registro público. Si alguien publica esos nombres, un `npm install` sobre PP-02 instalaría código ajeno. | Indicar en el README que nunca se ejecuta `npm install` sobre PP-02, y comprobar que los nombres no existen en el registro. |

Hallazgos abiertos: 1 crítico, 9 altos, 15 medios y 7 bajos (32 en total).

### 5.3 Hallazgos resueltos por los prompts actualizados

| ID | Hallazgo | Resuelto en |
|----|----------|-------------|
| U1 | Faltaban en `paquetes` la clave, los nombres declarados, el origen, la profundidad de producción y las ubicaciones. | Prompt 5 (columnas de `paquetes`) |
| U4 | El procesamiento con fecha de corte no tenía interfaz. | Prompt 7 (`analisis:reprocesar`); queda registrarlo (U4 en 5.2) |
| G1 | Ningún prompt producía las Figuras 8, 9, 10, 12, 13 y 14. | Prompt 8B |
| A10 | Las versiones corregidas no tenían dónde guardarse. | Prompt 11: cada candidata se evalúa con la correlación, sin depender de ese dato |
| — | La iteración 4 no tenía prompts, casos asignados ni tareas. | Prompts 1, 10, 11 y 12; queda lo indicado en C4 |

### 5.4 Cobertura

| Elemento | Total | Con prompt | Sin prompt |
|----------|------:|-----------:|------------|
| Historias (Tabla 11) | 13 | 9 (HU-01 a HU-09) | HU-10 a HU-13 (iteración 5) |
| Casos P2 (Tabla 19) | 20 | 20 | — |
| Casos P3 (Tabla 29) | 20 | 20 | — |
| Casos P4 (Tabla 37) | 18 | 18 | — |
| Migraciones | 3 | 3 | — |
| Figuras 2 a 19 | 18 | 18 (16 en el 8B; 11 y 15 en el 13) | — |
| Resultados por tabla | 3 | 3 en el Prompt 13 | El Prompt 9 solo traslada 2 (G5) |

### 5.5 Decisiones tomadas

El 29/12/2026 se aceptaron las opciones recomendadas. D4 se resolvió leyendo la Figura A1 del .docx.

| N.º | Pregunta | Decisión | Opciones descartadas |
|-----|----------|----------|----------------------|
| D1 | ¿Cómo se registra la revisión del tutor (C1)? | El PR usa «Refs #n», y la historia se cierra a mano tras la revisión, con un comentario que la registre. | Mantener el cierre automático y quitar la revisión del tutor de 3.1. O agregar un estado «Revisión del tutor» entre En pruebas y Terminado. |
| D2 | ¿Qué fechas lleva la Iteración 4 en el Project (C5)? | Las de la Tabla 10: del 18/12/2026 al 10/01/2027. | Del 04/01/2027 al 10/01/2027, registrado como replanificación en la tabla de ejecución del Prompt 9, sin cambiar la Tabla 10. |
| D3 | ¿Qué nombres de columna se usan (I5)? | Los de la Figura 4: `ejecutado_en`, `version_lockfile` y `tipo_dependencia`. | Los del Prompt 5, corrigiendo la Figura 4 y 4.1.5. |
| D4 | ¿Qué versión de mkdirp muestra la Figura A1 (A7)? | mkdirp@0.5.1, que incorpora minimist@0.0.8. La figura muestra además que el proyecto del Anexo 1 se creó con `npm install --save-exact --ignore-scripts axios@1.7.3 lodash@4.17.20 mkdirp@0.5.1`, así que PP-01 lleva las tres dependencias directas (4.2.7: «equivalente al proyecto del Anexo 1»). | — |
| D5 | ¿Qué pasa si el registro de npm no responde (Prompt 12, punto 6, y G7)? | El análisis termina como completado parcial, con ADV-08 para «registro de npm», y sin propuesta, igual que con las demás fuentes en 4.3.3. | Registrar una propuesta que conserva las versiones actuales, marcada como no calculada. |

Cada decisión se refleja en `CLAUDE.md` o en el prompt afectado (5.6). Lo que se implemente de forma distinta al texto se registrará en `docs/desviaciones.md` al ejecutar el prompt, y las correcciones al texto del documento las aplica el Prompt 9.

### 5.6 Correcciones aplicadas (29/12/2026)

| ID | Dónde se aplicó | Qué queda pendiente |
|----|-----------------|---------------------|
| C1 | `CLAUDE.md` (las historias usan «Refs #n», quedan en En pruebas y se cierran a mano después de la revisión del tutor); Prompts 1, 4, 5, 7, 12, 13 y 9 | Que el tutor revise cada historia; la fecha de cada revisión la das tú |
| C2 | `CLAUDE.md` y Prompt 1: Project n.º 4 «SGV - Gestion de vulnerabilidades npm» | — |
| C3 | Prompt 2: `!.env.example` y `certs/` en el `.gitignore` | — |
| C4 | `CLAUDE.md` (Tablas 31 y 37, `0003_propuestas`, `analisis:reprocesar`, valores de los enumerados); Prompt 1 (HU-10 a HU-13) | — |
| C5 | Prompt 1: Iteración 4 del 18/12/2026 al 10/01/2027 (Tabla 10) | — |
| U2 | Prompt 5 (`procesando_desde`); Prompt 7 (`fecha_corte` en 0002) | Figura 4 (Prompt 8B) |
| U3 | Prompt 5 (`proyectos` sin `usuario_id` hasta la iteración 5) | Figura 4 (Prompt 8B) y 4.3.6 (Prompt 9) |
| U4 | Prompt 7: se registra `analisis:reprocesar` en `desviaciones.md` | Fila nueva de la Tabla 21 (Prompt 9) |
| I1 | Prompt 7: f(d) con la fórmula y redondeo de la mitad hacia arriba | Nota en 4.3.5 y Tabla 25 (Prompt 9) |
| I2 | Prompt 7: cuatro intentos con esperas de 1, 2 y 4 s; P3-17 con 503 en todos los intentos | Texto de P3-17 y de 4.3.3 (Prompt 9) |
| I3 | Prompt 2: HTTPS en Nginx con certificado local, puerto 443 y `NODE_EXTRA_CA_CERTS`; Prompt 5 usa `https://localhost` | — |
| I4 | Prompt 5: consultar hasta un estado final | Texto de 4.2.5 (Prompt 9) |
| I5 | Prompt 5: nombres de la Figura 4 y columnas nuevas registradas como desviación | — |
| A1 | `CLAUDE.md` (valores literales); Prompts 5, 7 y 12 | Texto de 4.2.5 (Prompt 9) |
| A2 | Prompt 7: ADV-08 y ADV-09 definidas en `packages/shared` y registradas | Tabla 16 o 4.3.3 (Prompt 9) |
| A3 | Prompt 7: `hallazgoId` es el id de `detecciones`; ambigüedad en la CLI → código 1 | — |
| A4 | Prompt 7: desempate final por identificador unificado, paquete y versión | Texto de 4.3.5 (Prompt 9) |
| A5 | Prompts 7 y 11: caché por fuente y elemento; KEV como entrada con su fecha de descarga | — |
| A6 | Prompt 2: opciones de `analizar`, `rutas` y `resultado` listadas | Tabla 15 (Prompt 9) |
| A7 | Prompt 3: PP-01 igual que el Anexo 1 | — |
| A8 | Prompt 5: 5 MB configurables y `Authorization: Bearer` | — |
| A9 | Prompt 5: `resumen.profundidades_recalculadas` | — |
| G2 | Prompt 1: los cuatro flujos automáticos, con clics y comprobación | — |
| G3 | `CLAUDE.md`: sub-issues con `gh api …/sub_issues` | — |
| G4 | Prompt 8B: iteraciones 1 a 4, Figuras 2 a 19, sección 5.2, se detiene si faltan los originales .drawio, actualiza `indice.md` | Copiar los originales .drawio de las Figuras 1 a 7 a `docs/figuras/fuentes/` |
| G5 | Prompt 9: Tabla 37, `tabla-37.md` y `propuesta-pp01.txt` | — |
| G6 | Prompt 10: no edita `docs/especificacion/`; registra la corrección de la Tabla 37 en este archivo | — |
| G7 | Prompts 10, 11 y 12: P4-15 inyecta las respuestas sin fecha de corte; sin respuesta del registro se aplica D5 | Volver a registrar todas las fuentes el mismo día antes de OE6 |
| E1 | Prompt 9: revisar la frase del hito del 50 % | — |
| E2, E3 | — | Texto de 4.2.7 y 4.1.4 (Prompt 9) |
| E4 | Prompt 3: comprobar los nombres `sgv-pp02-*` y advertir en el README | — |
| E5 | `docs/especificacion/` vuelto a convertir desde el .docx del 29/12/2026; `indice.md` y Prompt 9 actualizados | Ver 5.7 |

### 5.7 Hallazgo nuevo: el .docx fuente cambió

**E5 (MEDIA).** `docs/fuente/` contiene ahora «CORREGIDO avance 50.docx», modificado el 29/12/2026. El Prompt 0 y `indice.md` nombran `corregido-avance-50.docx`, y `docs/especificacion/` se generó el 19/12/2026. Si el .docx nuevo tiene cambios de contenido, la especificación en Markdown, que es la fuente de verdad según `CLAUDE.md`, está desactualizada.

**Recomendación:** antes del Prompt 1, volver a convertir el .docx con el paso 1 del Prompt 0, revisar las diferencias con `git diff docs/especificacion/` y actualizar el nombre del archivo en `indice.md`.

**Resultado (29/12/2026):** se volvió a convertir con pandoc 3.15 (`-t gfm --wrap=none`), con los mismos cortes de archivo que antes. Diferencias:

- **Capítulo 1 (`01-marco-contextual.md`):**
  - nuevo planteamiento del problema: «Las limitaciones técnicas de las herramientas disponibles, basadas en criterios fijos y determinísticos, … comprometen la confidencialidad, integridad y disponibilidad de la información»;
  - ocho notas al pie nuevas (contaminación de prototipos, Copay, sistema integrado, programación lineal entera, riesgo residual, métricas, *lockfileVersion* y día cero), que se copiaron al final del archivo;
  - punto final en cuatro fuentes de tablas, y «provoca» sin negrita.
- **Bibliografía:** entradas nuevas [94] a [98]. El Prompt 9 numeraba las entradas nuevas desde [94]; se corrigió para que empiece en [99].
- **Sección 4.1 (`04-1-arquitectura.md`):** solo cambia la numeración interna de las imágenes. El texto no cambia, y la Figura 4 del .docx sigue sin `id_ejecucion` ni `hash_cuerpo`: las correcciones 1 a 4 todavía no están aplicadas en el .docx.
- **Capítulos 2 y 3, y secciones 4.2 a 4.4:** sin cambios. Los hallazgos de la sección 5 y los prompts siguen vigentes.
- **Tablas 1 a 37:** están todas. El .docx ya no tiene «││» en la Tabla 29; se ajustó ese pendiente del Prompt 9.
- **`indice.md`:** se actualizó el nombre del archivo fuente.

E5 queda resuelto.

---

## Después de aplicar los cambios

1. Actualizar los diagramas en draw.io, exportar de nuevo el JSON y reemplazar la imagen en el .docx.
2. Volver a convertir el .docx: `docs/especificacion/` se regenera desde él.
