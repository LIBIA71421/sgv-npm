# Reglas del repositorio sgv-npm

## Fuente de verdad
- El diseño está en docs/especificacion/. Antes de programar una sección, léela completa, con sus tablas.
- Los nombres del documento son contrato:
  - el comando sgv y sus opciones (Tablas 15, 21 y 31), incluidas --max-rutas (sgv rutas) y --tiempo-espera (sgv analizar), que solo están en el texto de 4.2;
  - los comandos de administración del servicio central: npm run proyecto:crear (Tabla 15) y npm run analisis:reprocesar (desviación registrada, sección 5 de docs/correcciones-documento.md);
  - las rutas /api/v1/... (Tablas 15, 21 y 31);
  - los códigos ADV-01 a ADV-09 y los estados del análisis;
  - las tablas y migraciones (4.1.5, Figura 4, Tabla 28 y 0003_propuestas de 4.4.3);
  - los pesos y umbrales (Tablas 24 a 26);
  - los pesos del modelo de optimización (Tabla 34) y las reglas de candidatas (Tabla 32);
  - los códigos de prueba P2-01 a P2-20, P3-01 a P3-20 y P4-01 a P4-18 (Tablas 19, 29 y 37).
- Valores literales de los enumerados (el documento solo los da en prosa; se usan igual en la API, la base de datos y los esquemas Zod):
  - estado del análisis: recibido, procesando, completado, completado_parcial, con_error;
  - clasificación de la correlación: confirmada, no_concluyente;
  - nivel de prioridad: critica, alta, media, baja;
  - estado del resolvedor: optima, factible_no_optima, error_verificacion.
- Las correcciones pendientes del documento y las decisiones tomadas están en docs/correcciones-documento.md (sección 5). Léelas antes de empezar cada prompt.
- Si algo no puede implementarse tal como está escrito, o es ambiguo, elige la opción más cercana al texto, regístrala en docs/desviaciones.md y menciónala en tu resumen final. No improvises en silencio.

## Tecnologías (Tabla 13)
- Base: Node.js 26 LTS, TypeScript 6 estricto, ESM y npm workspaces.
- CLI: Commander.js, @npmcli/arborist y semver.
- Servicio central: NestJS 12 y Prisma ORM 7 con @prisma/adapter-pg sobre PostgreSQL 18.
- Aplicación web: React 19.3 y Vite 8, servida por Nginx.
- Entorno: Docker Compose.
- Esquemas compartidos: Zod, compatible con Standard Schema, que NestJS 12 admite.
- Pruebas: Vitest, con supertest para HTTP.
- No agregues otras dependencias de producción sin consultarme.

## Pruebas
- Cada caso de las Tablas 19, 29 y 37 es una prueba cuyo nombre empieza con su código, por ejemplo: it('P2-01 profundidad y ruta en PP-01', ...). A cada código le corresponde una sola prueba o un solo describe.
- Se aplica la programación con pruebas primero (Tabla 8): escribe la prueba, comprueba que falla y después escribe el código.
- Las pruebas unitarias no usan red. Las de fuentes externas usan las respuestas registradas en apps/api/test/fixtures/fuentes/.
- Las pruebas de integración usan PostgreSQL 18 real: en local, docker compose up -d db; en la CI, un contenedor de servicio.
- Nunca cambies un resultado esperado para que una prueba pase. Si la prueba contradice el documento, corrige la prueba según el documento. Si el error está en el documento, detente y explícamelo.

## Integridad de la evidencia
- Nunca inventes, completes ni estimes resultados de pruebas, cifras, capturas ni fechas. Todo lo que entra en docs/resultados/ sale de una ejecución real, con su fecha, su commit y el enlace a GitHub Actions.
- No alteres fechas ni reescribas historia de git: nada de --date, GIT_COMMITTER_DATE ni rebase de commits ya enviados.
- Las fallas se documentan en docs/resultados/incidencias.md y como issue con la etiqueta "error". No se ocultan.

## GitHub Projects y git
- Tablero: Project n.º 4 "SGV - Gestion de vulnerabilidades npm" del usuario LIBIA71421, vinculado a este repositorio. Usa siempre la GitHub CLI: gh issue, gh project, gh pr; búscalo por su número.
- Rama por issue: <n>-descripcion-corta.
- Commit: "HU-0x tipo(alcance): descripción en español (#n)". Para tareas sin historia: "OEx tipo(alcance): descripción (#n)".
- PR a main con el código de la historia en el título.
  - Issue de tarea o de error: "Closes #n" en la descripción.
  - Historia: "Refs #n" en la descripción, nunca "Closes". La historia no se cierra al integrar, porque la definición de terminado (3.1) exige la revisión del tutor.
- Al empezar un issue, pon su Status en "En desarrollo". Al abrir el PR, ponlo en "En pruebas".
- Cierre de cada issue:
  1. Ejecuta npm run verificar.
  2. Haz commit y push, y abre el PR.
  3. Espera la CI con gh pr checks --watch e integra con gh pr merge --squash --delete-branch.
  4. Comenta en el issue los casos aprobados, el commit y el enlace a la ejecución de Actions.
  - Tarea o error: el issue se cierra solo y el flujo del Project lo pasa a Terminado. Compruébalo.
  - Historia: queda en "En pruebas" con el comentario "Pendiente de revisión del tutor". Nunca la cierres tú. Cuando yo te confirme la revisión del tutor, con su fecha, comenta "Revisada por el tutor el <fecha>" y ciérrala con gh issue close; el flujo la pasa a Terminado.
- Un defecto encontrado durante las pruebas se registra como issue nuevo, con las etiquetas "error" y "OEx", que menciona la historia afectada (#n) y se agrega como sub-issue de esa historia con gh api repos/LIBIA71421/sgv-npm/issues/<historia>/sub_issues -F sub_issue_id=<id del issue, no su número>.
- Los secretos (GITHUB_TOKEN, NVD_API_KEY y la credencial de la CLI) van solo en .env o en los secretos de GitHub, nunca en el repositorio ni en una salida.

## Estilo
- El vocabulario de dominio va en español, igual que en el documento: tablas analisis, paquetes y aristas; estados recibido, procesando y completado; mensajes de la CLI. Los mensajes al usuario van en español.
