# Decisiones pendientes

Este documento reúne cuestiones que todavía no tienen una respuesta aprobada. Las recomendaciones pueden servir para decidir, pero no son requisitos hasta que se confirmen.

## 1. Identidad y organización

- **DEC-01 — Nombre definitivo:** Leidy-Book es el nombre del repositorio y del proyecto por ahora; el nombre de la aplicación no está decidido.
- **DEC-02 — Estanterías:** falta confirmar la estructura de biblioteca, filtros automáticos y listas personalizadas.
- **DEC-03 — Géneros:** falta definir si habrá catálogo inicial, géneros personalizados, etiquetas o ambas cosas.

## 2. Lectura

- **DEC-04 — Página leída:** definir cómo se contabiliza una página en PDF y EPUB, especialmente tras saltos, cambios de tamaño de letra o reanudaciones.
- **DEC-05 — Paginación EPUB:** investigar cómo conservar una paginación lógica estable independiente del tamaño de letra, tomando UB Reader como referencia. Evaluar el uso de referencias originales cuando el EPUB las incluya y alternativas de paginación virtual cuando no las incluya.
- **DEC-06 — Archivos y ediciones:** **cerrada funcionalmente** en Sprint 0, Día 3. Un libro admite varios archivos; la persona decide si agrupa distintas ediciones o las registra como libros independientes. Las ediciones separadas mantienen independientes sus datos y elementos asociados.
- **DEC-07 — Compatibilidad:** establecer variantes de PDF/EPUB y casos de prueba que se soportarán.

## 3. Estadísticas e historial

- **DEC-30 — Modelo conceptual de libro y lectura:** **cerrada funcionalmente** en Sprint 0, Día 3. Se aprueban registros de lectura independientes, estado general calculado por prioridad (Leído > Leyendo > En pausa > Abandonado; Pendiente si no hay registros), ficha persistente regenerable sin recuperar personalizaciones eliminadas, y valoración general calculada como promedio de las valoraciones individuales de experiencias terminadas.\n\n- **DEC-29 — Seguimiento de progreso:** **cerrada funcionalmente** en Sprint 0, Día 2. Se aprueba el umbral inicial de cinco páginas; si se rechaza el registro, se vuelve a preguntar tras diez páginas adicionales y se permite inicio manual. Se conserva automáticamente el progreso; pausar/abandonar no elimina progreso ni historial; al regresar se puede continuar o iniciar una relectura independiente. No se contabilizan sesiones ni tiempo efectivo en el MVP.

Las reglas semánticas principales ya están aprobadas y se encuentran en `docs/features/reading-statistics.md`. Quedan por precisar:

- **DEC-08 — Rachas:** definir el flujo para registrar actividad de lectura realizada fuera de la aplicación, los días sin actividad y el tratamiento de zonas horarias/cambios de fecha.
- **DEC-09 — Datos aproximados:** definir cómo se muestran y computan períodos o años sin fecha exacta.
- **DEC-10 — Distribución de géneros:** definir cómo presentar distribuciones cuando una obra tiene género principal y géneros secundarios, sin contar la misma obra varias veces.
- **DEC-11 — Relecturas por período:** definir la presentación de relecturas completadas en los totales por período, manteniéndolas separadas del conteo de obras únicas.

## 4. Eliminación y respaldo

Las reglas funcionales de papelera y respaldo quedaron **cerradas en Sprint 0, Día 4**:

- Papelera única para libros, fichas y archivos; recuperación durante 30 días naturales y vaciado manual.
- Restauración de libro en grupo, recuperando los elementos asociados en el momento de eliminación; los elementos previamente enviados individualmente a papelera permanecen allí.
- Los elementos en papelera siguen incluidos en estadísticas e historial.
- Los conflictos de restauración requieren aviso y revisión antes de completar la operación.
- Copias manuales y automáticas, locales, con frecuencia configurable y protección reforzada.
- Las copias incluyen datos de la aplicación, pero excluyen los archivos PDF/EPUB importados.

Quedan pendientes únicamente detalles de especificación y evaluación técnica:

- **DEC-12 — Conflictos de restauración:** definir criterios y opciones concretas para resolver los conflictos después de la revisión, sin reemplazo automático.
- **DEC-13 — Copias de seguridad:** definir formato, validación de integridad, comportamiento ante interrupciones y opciones de frecuencia configurable.
- **DEC-14 — Protección y ubicación:** elegir el mecanismo técnico de protección reforzada y evaluar si las copias podrán exportarse a otra ubicación para proteger frente a pérdida, robo o avería del dispositivo.

## 5. Escritura y publicaciones (versiones posteriores)

- **DEC-15 — Editor:** determinar funciones necesarias del editor de textos cuando se planifique el módulo de escritura.
- **DEC-16 — Proyectos:** definir estructura de proyectos, capítulos y documentos auxiliares.
- **DEC-17 — Exportación de escritura:** definir formatos disponibles.
- **DEC-18 — Plantillas sociales:** definir dimensiones, formatos, tipografías, plantillas y limitaciones de exportación.
- **DEC-19 — Derechos de autor:** definir reglas de uso de portadas, imágenes y fragmentos de obras al generar publicaciones.

## 6. Exportación de fichas y estadísticas (MVP)

- **DEC-20 — Plantillas y formatos:** definir dimensiones, formatos de imagen, campos opcionales, plantillas y calidad de exportación.

## 7. UX y accesibilidad

- **DEC-21 — Mapa de navegación:** el mapa inicial de áreas del MVP está aprobado: Biblioteca, Estadísticas, Historial, Papelera y Ajustes. Escritura y Preparación de publicaciones pueden mostrarse como «Próximamente», sin funcionalidad disponible. La definición de pantallas, rutas completas y navegación secundaria sigue pendiente.
- **DEC-22 — Identidad visual:** elegir paleta, tipografías, iconos y logotipo.
- **DEC-23 — Accesibilidad:** definir criterios verificables de contraste, texto escalable, accesibilidad del lector y navegación asistida.

## 8. Tecnología

- **DEC-24 — Lenguaje y framework:** **cerrada parcialmente** en Sprint 1, Día 1. Se aprueba Kotlin como lenguaje, Android nativo como plataforma y Jetpack Compose como toolkit de interfaz. La decisión y sus límites se documentan en [ADR-001: Stack base Android](architecture/adr-001-android-stack.md).
- **DEC-25 — Base de datos:** pendiente de evaluación y selección.
- **DEC-26 — Arquitectura:** pendiente. No se ha aprobado todavía una arquitectura de aplicación, estructura de módulos ni patrón de presentación/dominio/datos.
- **DEC-27 — Seguridad y persistencia:** pendiente de evaluación técnica. Incluye protección de datos, persistencia local, gestión de claves y estrategia de copias.
- **DEC-28 — Dispositivos objetivo:** pendiente. Falta definir versiones mínimas de Android y dispositivos de referencia para pruebas.
- **DEC-31 — Motor PDF:** pendiente de evaluación comparativa y pruebas de concepto; no se ha seleccionado una biblioteca.
- **DEC-32 — Motor EPUB:** Readium Kotlin es un candidato recomendado para investigar, pero todavía no está seleccionado. Deben validarse navegación, selección, anotaciones, persistencia de posición y paginación.
- **DEC-33 — Paginación EPUB estable:** pendiente de investigación y prueba. Debe distinguirse entre referencias de página originales presentes en el EPUB y paginación virtual cuando no existan.

## 9. Priorización de decisiones pendientes

Las decisiones abiertas se priorizarán por impacto y dependencia:

- **Bloqueantes:** impiden diseñar o implementar correctamente una función del MVP; deben resolverse antes de avanzar con esa función.
- **Importantes:** son necesarias antes de completar y validar la función correspondiente.
- **Posteriores:** pueden esperar a una versión futura o a resultados de investigación y pruebas técnicas.

Esta clasificación no cierra por sí misma ninguna decisión técnica ni convierte recomendaciones en requisitos aprobados. La prioridad debe revisarse cuando cambien las dependencias o aparezca nueva evidencia.

## 10. Regla para cerrar una decisión

Cada decisión importante deberá registrar:
1. Contexto y necesidad.
2. Opciones consideradas.
3. Ventajas, desventajas y riesgos.
4. Decisión aprobada.
5. Consecuencias para requisitos, UX y arquitectura.

No se debe cerrar una decisión por conveniencia del agente que redacta el documento.
