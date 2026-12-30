# Índice de la especificación

Fuente: `docs/fuente/CORREGIDO avance 50.docx` (versión del 29/12/2026), convertido con pandoc 3.15 (`-t gfm --wrap=none`) a `avance-50.md` (documento completo, incluye bibliografía y anexos). Las notas al pie del capítulo 1 se copian al final de `01-marco-contextual.md`. Las secciones 4.5 y 4.6 solo tienen títulos y no tienen archivo propio.

## Archivos

- [01-marco-contextual.md](01-marco-contextual.md)
- [02-marco-teorico.md](02-marco-teorico.md)
- [03-marco-metodologico.md](03-marco-metodologico.md)
- [04-1-arquitectura.md](04-1-arquitectura.md)
- [04-2-iteracion-2.md](04-2-iteracion-2.md)
- [04-3-iteracion-3.md](04-3-iteracion-3.md)
- [04-4-iteracion-4.md](04-4-iteracion-4.md)

## Tablas

| N.º | Título | Archivo |
|----:|--------|---------|
| 1 | Realización actual de las etapas del proceso con npm audit y GitHub Dependabot | [01-marco-contextual.md](01-marco-contextual.md) |
| 2 | Vulnerabilidades de ejemplo y fuentes que las registran | [01-marco-contextual.md](01-marco-contextual.md) |
| 3 | Indicadores para la priorización de vulnerabilidades | [01-marco-contextual.md](01-marco-contextual.md) |
| 4 | Requisitos derivados del proceso de gestión de vulnerabilidades | [01-marco-contextual.md](01-marco-contextual.md) |
| 5 | Evaluación de herramientas existentes según los requisitos | [01-marco-contextual.md](01-marco-contextual.md) |
| 6 | Plazos objetivo de remediación por prioridad | [01-marco-contextual.md](01-marco-contextual.md) |
| 7 | Prácticas primarias de XP | [02-marco-teorico.md](02-marco-teorico.md) |
| 8 | Aplicación de las prácticas de XP en el proyecto | [03-marco-metodologico.md](03-marco-metodologico.md) |
| 9 | Peso según complejidad técnica | [03-marco-metodologico.md](03-marco-metodologico.md) |
| 10 | Planificación de iteraciones | [03-marco-metodologico.md](03-marco-metodologico.md) |
| 11 | Historias de usuario iniciales | [03-marco-metodologico.md](03-marco-metodologico.md) |
| 12 | Análisis comparativo de alternativas de arquitectura | [04-1-arquitectura.md](04-1-arquitectura.md) |
| 13 | Selección de tecnologías por componente | [04-1-arquitectura.md](04-1-arquitectura.md) |
| 14 | Criterios de aceptación de las historias de la iteración 2 | [04-2-iteracion-2.md](04-2-iteracion-2.md) |
| 15 | Casos de uso de la herramienta CLI y del servicio central en la iteración 2 | [04-2-iteracion-2.md](04-2-iteracion-2.md) |
| 16 | Comprobaciones del manifiesto y del *lockfile* | [04-2-iteracion-2.md](04-2-iteracion-2.md) |
| 17 | Clasificación del origen de los paquetes | [04-2-iteracion-2.md](04-2-iteracion-2.md) |
| 18 | Contenido del análisis enviado al servicio central | [04-2-iteracion-2.md](04-2-iteracion-2.md) |
| 19 | Casos de prueba de la iteración 2 | [04-2-iteracion-2.md](04-2-iteracion-2.md) |
| 20 | Criterios de aceptación de las historias de la iteración 3 | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 21 | Casos de uso de la priorización contextual | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 22 | Consultas a las fuentes de avisos e indicadores | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 23 | Reglas de clasificación de la correlación | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 24 | Orden de selección de la puntuación CVSS | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 25 | Valores del factor de contexto D(h) | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 26 | Pesos y umbrales de la priorización | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 27 | Casos ilustrativos del cálculo de P(h) | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 28 | Tablas incorporadas en las migraciones de las iteraciones 2 y 3 | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 29 | Casos de prueba de la iteración 3 | [04-3-iteracion-3.md](04-3-iteracion-3.md) |
| 30 | Criterios de aceptación de las historias de la iteración 4 | [04-4-iteracion-4.md](04-4-iteracion-4.md) |
| 31 | Casos de uso del modelo de optimización | [04-4-iteracion-4.md](04-4-iteracion-4.md) |
| 32 | Reglas para construir las versiones candidatas | [04-4-iteracion-4.md](04-4-iteracion-4.md) |
| 33 | Criterios de costo del modelo de optimización | [04-4-iteracion-4.md](04-4-iteracion-4.md) |
| 34 | Pesos del modelo de optimización | [04-4-iteracion-4.md](04-4-iteracion-4.md) |
| 35 | Costo de las combinaciones del ejemplo ilustrativo | [04-4-iteracion-4.md](04-4-iteracion-4.md) |
| 36 | Comparación con criterios fijos en el ejemplo ilustrativo | [04-4-iteracion-4.md](04-4-iteracion-4.md) |
| 37 | Casos de prueba de la iteración 4 | [04-4-iteracion-4.md](04-4-iteracion-4.md) |

## Figuras

Las fuentes de draw.io exportadas a JSON están en [docs/figuras/](../figuras/). "Sin imagen" indica que el documento tiene el título de la figura, pero todavía no la figura.

| N.º | Título | Archivo | Fuente |
|----:|--------|---------|--------|
| 1 | Proceso de gestión de vulnerabilidades en dependencias npm | [01-marco-contextual.md](01-marco-contextual.md) | Solo imagen en el .docx |
| 2 | Arquitectura de despliegue del sistema integrado | [04-1-arquitectura.md](04-1-arquitectura.md) | [Figura2_despliegue.json](../figuras/Figura2_despliegue.json) |
| 3 | Flujo de comunicación de un análisis | [04-1-arquitectura.md](04-1-arquitectura.md) | [Figura3_flujo_comunicacion.json](../figuras/Figura3_flujo_comunicacion.json) |
| 4 | Diagrama entidad-relación de la base de datos | [04-1-arquitectura.md](04-1-arquitectura.md) | [Figura4_entidad_relacion.json](../figuras/Figura4_entidad_relacion.json) |
| 5 | Diagrama C4 de nivel 1 (contexto del sistema) | [04-1-arquitectura.md](04-1-arquitectura.md) | [Figura5_C4_contexto.json](../figuras/Figura5_C4_contexto.json) |
| 6 | Diagrama C4 de nivel 2 (contenedores del sistema) | [04-1-arquitectura.md](04-1-arquitectura.md) | [Figura6_C4_contenedores.json](../figuras/Figura6_C4_contenedores.json) |
| 7 | Diagrama C4 de nivel 3 (componentes del servicio central) | [04-1-arquitectura.md](04-1-arquitectura.md) | [Figura7_C4_componentes.json](../figuras/Figura7_C4_componentes.json) |
| 8 | Diagrama de casos de uso de la herramienta CLI | [04-2-iteracion-2.md](04-2-iteracion-2.md) | Sin imagen |
| 9 | Diagrama C4 de nivel 3 (componentes de la herramienta CLI) | [04-2-iteracion-2.md](04-2-iteracion-2.md) | Sin imagen |
| 10 | Diagrama de secuencia del envío de un análisis con reintento | [04-2-iteracion-2.md](04-2-iteracion-2.md) | Sin imagen |
| 11 | Resumen de un análisis en la terminal | [04-2-iteracion-2.md](04-2-iteracion-2.md) | Sin imagen |
| 12 | Diagrama de casos de uso de la priorización contextual | [04-3-iteracion-3.md](04-3-iteracion-3.md) | Sin imagen |
| 13 | Diagrama C4 de nivel 3 (componentes de avisos, indicadores, correlación y priorización) | [04-3-iteracion-3.md](04-3-iteracion-3.md) | Sin imagen |
| 14 | Diagrama de actividades del procesamiento de un análisis | [04-3-iteracion-3.md](04-3-iteracion-3.md) | Sin imagen |
| 15 | Hallazgos priorizados de un análisis en la terminal | [04-3-iteracion-3.md](04-3-iteracion-3.md) | Sin imagen |
| 16 | Diagrama entidad-relación de las tablas de las iteraciones 2 y 3 | [04-3-iteracion-3.md](04-3-iteracion-3.md) | Sin imagen |
| 17 | Diagrama de casos de uso del modelo de optimización | [04-4-iteracion-4.md](04-4-iteracion-4.md) | Sin imagen |
| 18 | Diagrama de actividades de la construcción y resolución del modelo | [04-4-iteracion-4.md](04-4-iteracion-4.md) | Sin imagen |
| 19 | Diagrama entidad-relación de las tablas de la iteración 4 | [04-4-iteracion-4.md](04-4-iteracion-4.md) | Sin imagen |
