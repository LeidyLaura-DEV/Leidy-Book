# ADR-001 — Stack base Android

- **Estado:** Aprobado
- **Fecha de decisión:** Sprint 1, Día 1
- **Ámbito:** lenguaje, plataforma Android y toolkit de interfaz
- **Decisión responsable:** responsable del producto

## Contexto

Leidy-Book es una aplicación Android personal, gratuita y offline-first. El stack debe permitir construir una experiencia de lectura y biblioteca local, con integración PDF y EPUB, herramientas de lectura, estadísticas y evolución posterior. La selección se realizó después de una evaluación comparativa documentada, con una matriz ponderada de escala 1–5 y filtros obligatorios de descarte.

## Criterios de evaluación aprobados

| Criterio | Peso |
|---|---:|
| Compatibilidad funcional | 17 % |
| Integración PDF y EPUB | 17 % |
| Offline y almacenamiento | 13 % |
| Rendimiento | 13 % |
| Mantenimiento y evolución | 8 % |
| Accesibilidad | 8 % |
| Ecosistema y continuidad | 5 % |
| Curva de aprendizaje | 5 % |
| Costes futuros | 4 % |
| Documentación | 4 % |
| Pruebas automatizadas | 6 % |
| **Total** | **100 %** |

La matriz usa una escala de cinco niveles. Los filtros obligatorios de descarte son: compatibilidad con Android, funcionamiento offline real, almacenamiento local, viabilidad de integración PDF/EPUB, ausencia de servicios de pago obligatorios incompatibles con una aplicación gratuita y licencias compatibles.

## Alternativas comparadas

La evaluación documental preliminar produjo estas puntuaciones ponderadas:

| Alternativa | Puntuación |
|---|---:|
| Kotlin + Android nativo | 91,2 |
| Flutter | 78,2 |
| Java + Android nativo | 76,8 |
| React Native | 67,2 |

Estas cifras son estimaciones de la matriz documental, no mediciones experimentales ni resultados de benchmarks. No deben interpretarse como una garantía de rendimiento ni como una prueba de que las integraciones críticas ya funcionan. Las pruebas de concepto previstas en el Sprint 1 siguen siendo necesarias.

## Decisión

Se aprueba el siguiente stack base:

- **Lenguaje:** Kotlin.
- **Plataforma:** Android nativo.
- **Interfaz:** Jetpack Compose.

La decisión establece la base de desarrollo, pero no autoriza por sí sola a comenzar la implementación. El proyecto continúa en fase de evaluación y documentación hasta que se cierre la arquitectura y se autorice el cambio de fase.

## Consecuencias y límites

- Las futuras evaluaciones técnicas deben tomar Kotlin, Android nativo y Jetpack Compose como base, salvo que nueva evidencia justifique revisar la decisión.
- No se ha seleccionado una base de datos ni una biblioteca de persistencia.
- No se ha aprobado una arquitectura de aplicación, estructura de módulos ni patrón arquitectónico.
- No se ha seleccionado un motor PDF.
- Readium Kotlin queda como candidato recomendado para EPUB, no como dependencia ni selección definitiva.
- La paginación lógica estable de EPUB, la compatibilidad de selección/resaltado, el comportamiento con documentos reales y la recuperación de posición deben validarse.
- La versión mínima de Android, dispositivos objetivo, seguridad, protección de datos y persistencia siguen pendientes.
- Las bibliotecas candidatas mencionadas durante la evaluación —por ejemplo, Room, DataStore, WorkManager, JUnit y herramientas de pruebas de Compose— no quedan aprobadas por este ADR.

## Próximos pasos

1. Probar motores PDF con documentos representativos, documentos grandes y medición de memoria.
2. Evaluar motores EPUB, incluida la paginación estable, referencias originales, selección y recuperación de posición.
3. Comparar opciones de almacenamiento local, persistencia, arquitectura, seguridad y respaldo.
4. Registrar decisiones adicionales en ADR separados, con evidencia y aprobación explícita.

## Referencias

- [Plan de desarrollo por Sprints](../development/sprint-plan.md)
- [Decisiones pendientes](../open-decisions.md)
- [Requisitos funcionales](../requirements/functional-requirements.md)
