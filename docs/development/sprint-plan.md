# Plan de desarrollo por Sprints

> **Estado:** planificación inicial propuesta.  
> **Repositorio:** Leidy-Book.  
> **Base:** visión, requisitos funcionales y no funcionales, documentos de módulos, conceptos de datos, UX, hoja de ruta y decisiones pendientes.

Este plan convierte la hoja de ruta funcional en una secuencia de trabajo ejecutable. No sustituye los requisitos del producto ni convierte decisiones pendientes en decisiones aprobadas. Las estimaciones son orientativas y deberán revisarse cuando se conozcan el stack, los motores PDF/EPUB, los dispositivos objetivo y los resultados de las pruebas de concepto.

## 1. Capacidad y calendario de referencia

- **Jornada:** 4 horas y 30 minutos de trabajo efectivo.
- **Sprint:** 5 días laborables.
- **Capacidad por Sprint:** 22,5 horas.
- **Plan base:** 19 Sprints (Sprint 0 a Sprint 18), 95 días laborables y 427,5 horas.
- **Reserva recomendada:** añadir un 20–30 % para aprendizaje, integración, compatibilidad, defectos y riesgos. La previsión ajustada sería aproximadamente 513–556 horas.

No se asignan fechas de calendario: el plan se expresa en días de trabajo y debe adaptarse a la disponibilidad real.

### Distribución diaria recomendada

| Actividad | Tiempo |
|---|---:|
| Revisar objetivo, contexto y plan del día | 15 min |
| Desarrollo o tarea principal | 3 h |
| Pruebas y comprobaciones | 1 h |
| Documentar avances y actualizar GitHub | 15 min |
| **Total** | **4 h 30 min** |

La distribución es una guía. Si una tarea exige más pruebas, se debe reducir el alcance de implementación del día, no omitir la validación.

## 2. Etapas y objetivos

| Etapa | Sprints | Capacidad | Resultado |
|---|---:|---:|---|
| Preparación | 0–1 | 45 h | Especificaciones críticas cerradas, tecnologías evaluadas y arquitectura aprobada. |
| Núcleo: lectura y estadísticas | 2–13 | 270 h | Biblioteca, lectores PDF/EPUB, anotaciones, diario, estadísticas, respaldo y MVP validado. |
| Escritura y publicaciones | 14–17 | 90 h | Notas, proyectos de escritura y taller de publicaciones. |
| Validación y lanzamiento | 18 | 22,5 h | Integración, pruebas finales y compilación candidata. |
| **Total** | **0–18** | **427,5 h** | **Primera versión completa prevista.** |

La primera entrega de valor es el MVP de lectura y estadísticas al terminar el Sprint 13. Las funcionalidades de escritura y publicaciones no deben retrasar ese hito.

---

# 3. Backlog por Sprint y por día

## Etapa 0 — Preparación

### Sprint 0 — Cierre de especificaciones del producto

**Objetivo:** convertir los requisitos existentes en reglas y criterios de aceptación suficientes para diseñar e implementar el MVP.

| Día | Trabajo previsto |
|---|---|
| 1 | **Completado:** aprobar el MVP de lectura y estadísticas; incluir frases destacadas, resaltados personalizados, marcadores y exportación de fichas/estadísticas como imágenes. Excluir notas vinculadas a fragmentos, TTS, animaciones configurables, escritura y publicaciones del MVP. Aclarar independencia entre libro, ficha de recopilación y archivo; aprobar reglas estadísticas iniciales; separar estadísticas e historial. Actualizar documentación y decisiones pendientes. |
| 2 | **Completado:** aprobar páginas lógicas estables; definir página leída, saltos, retrocesos, última página, umbral de cinco páginas, rechazo y nueva pregunta tras diez páginas adicionales, conservación del progreso, pausa, abandono y relecturas. Se decide no contabilizar sesiones ni tiempo efectivo en el MVP. Mantener pendiente la validación técnica de paginación EPUB y compatibilidad por formato. |
| 3 | **Completado:** definir varios archivos por libro; agrupación opcional o separación de ediciones; experiencias de lectura independientes; estado general por prioridad; relación de frases, resaltados y marcadores con el libro y referencia opcional al archivo; ficha persistente que puede recrearse sin recuperar personalizaciones eliminadas; valoración individual y promedio general. Actualizar los conceptos de datos y requisitos relacionados. |
| 4 | **Completado:** aprobar reglas de eliminación, papelera, restauración, copias de seguridad, alcance de los datos respaldados y protección reforzada. Los detalles técnicos permanecen pendientes. |
| 5 | **Completado:** aprobar criterios de aceptación detallados, documentar los nueve flujos principales del MVP, establecer el mapa inicial de navegación, limitar la búsqueda a biblioteca y priorizar decisiones pendientes. Trasladar a versiones posteriores las tareas de notas vinculadas y animaciones configurables. |

**Entregables:** especificación del MVP revisada, criterios de aceptación detallados, flujos principales, mapa inicial de navegación y decisiones pendientes priorizadas. Los cinco días del Sprint 0 quedan completados y documentados.

**Criterio de salida:** no quedan contradicciones críticas en los flujos de importar, leer, registrar, consultar, eliminar y recuperar información. Las cuestiones que necesiten evidencia técnica permanecen explícitamente abiertas.

### Sprint 1 — Evaluación tecnológica y arquitectura

**Objetivo:** seleccionar tecnologías con evidencia y documentar sus consecuencias.

| Día | Trabajo previsto |
|---|---|
| 1 | **Completado:** aprobar la matriz ponderada de evaluación (escala 1–5 y criterios/pesos documentados), aplicar los filtros obligatorios de descarte y seleccionar **Kotlin + Android nativo + Jetpack Compose**. Registrar que las puntuaciones comparativas son estimaciones documentales preliminares, no resultados de pruebas experimentales. Mantener sin seleccionar base de datos, arquitectura, motor PDF, versión mínima Android y mecanismos de seguridad/persistencia. Readium Kotlin queda como candidato recomendado para EPUB, no como selección definitiva. |
| 2 | Crear pruebas de concepto para abrir y navegar PDF; evaluar documentos grandes y uso de memoria. |
| 3 | Evaluar motores EPUB, selección de texto, persistencia de posición, importación y exportación. Investigar paginación EPUB estable independiente del tamaño de letra y compatibilidad con referencias de página originales. |
| 4 | Comparar almacenamiento local, arquitectura, estrategia offline, seguridad, respaldo y restauración. |
| 5 | Documentar alternativas, resultados, riesgos y recomendación. Aprobar el stack y registrar decisiones arquitectónicas (ADR). |

**Entregables:** decisión inicial de lenguaje, plataforma e interfaz documentada; matriz de evaluación; pruebas de concepto PDF/EPUB; evaluación de persistencia, arquitectura, seguridad y respaldo; ADR con decisiones y cuestiones abiertas.

**Criterio de salida:** el stack base está aprobado y las tecnologías críticas restantes cuentan con evidencia suficiente de pruebas. La selección de Kotlin + Android nativo + Jetpack Compose no implica que el motor PDF, la solución EPUB, la base de datos ni la arquitectura estén resueltos.

---

## Etapa 1 — Lectura y estadísticas

### Sprint 2 — Configuración y estructura inicial

**Objetivo:** crear una base Android compilable y mantenible.

| Día | Trabajo previsto |
|---|---|
| 1 | Crear el proyecto, configurar SDK, herramientas, dependencias y compilación local. |
| 2 | Establecer estructura de módulos y capas, convenciones y manejo de errores. |
| 3 | Implementar navegación base, menú lateral y destinos principales. |
| 4 | Crear componentes visuales iniciales, tema claro y oscuro y recursos en español. |
| 5 | Configurar pruebas, análisis estático y flujo de compilación. Generar e instalar una primera compilación. |

**Entregable:** aplicación instalable con navegación inicial y herramientas de calidad configuradas.

### Sprint 3 — Modelo de datos y persistencia local

**Objetivo:** implementar el núcleo de datos sin confundir la obra con su archivo digital.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar entidades y operaciones de ficha bibliográfica y metadatos. |
| 2 | Implementar persistencia local y repositorios/servicios de acceso a datos. |
| 3 | Modelar archivos, procedencia, estados, eventos de lectura y relecturas. |
| 4 | Modelar frases, resaltados y marcadores del MVP y sus relaciones con el libro; gestionar referencias a archivos. Las notas vinculadas a fragmentos quedan fuera del MVP y se trasladan a una etapa posterior. |
| 5 | Probar creación, edición, consulta, persistencia tras reinicio e integridad de relaciones. |

**Entregable:** capa de datos local probada.

### Sprint 4 — Biblioteca e importación

**Objetivo:** importar y organizar libros.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar selección e importación de archivos PDF y EPUB mediante mecanismos compatibles con Android. |
| 2 | Implementar creación y edición de fichas, con metadatos mínimos y opcionales. |
| 3 | Crear listado de biblioteca y vistas de libro. |
| 4 | Implementar búsqueda por título/autor y ordenación por título, autor y fecha de incorporación, ascendente y descendente. |
| 5 | Implementar estados de lectura en biblioteca y probar archivos no disponibles, duplicados y persistencia de fichas. |

**Entregable:** biblioteca local funcional.

### Sprint 5 — Lector PDF

**Objetivo:** ofrecer lectura PDF estable y eficiente.

| Día | Trabajo previsto |
|---|---|
| 1 | Integrar el motor PDF seleccionado y abrir documentos desde la biblioteca. |
| 2 | Implementar desplazamiento vertical y horizontal y navegación por páginas. |
| 3 | Implementar zoom y persistencia/restauración de la posición de lectura. |
| 4 | Optimizar carga visible, preparación de contenido cercano, saltos bajo demanda y liberación de recursos. |
| 5 | Probar documentos extensos, páginas apaisadas, archivos dañados o incompatibles y PDF escaneados. |

**Entregable:** lector PDF funcional y con pruebas de rendimiento iniciales.

**Límite:** OCR no forma parte de la primera versión. Un PDF escaneado puede visualizarse sin que su texto sea seleccionable.

### Sprint 6 — Lector EPUB

**Objetivo:** implementar lectura EPUB adaptable.

| Día | Trabajo previsto |
|---|---|
| 1 | Integrar el motor EPUB y abrir libros importados. |
| 2 | Implementar redistribución y ajuste de tamaño de letra. |
| 3 | Implementar navegación por capítulos y recuperación de posición. |
| 4 | Implementar y validar los controles de presentación y preferencias visuales acordados, sin incorporar animaciones configurables de cambio de página al MVP. |
| 5 | Probar EPUB con distintas estructuras, imágenes, capítulos y casos incompatibles. Documentar límites del motor. |

**Entregable:** lector EPUB funcional y probado con un conjunto representativo de archivos.

### Sprint 7 — Herramientas del lector

**Objetivo:** incorporar selección, frases destacadas, resaltados y marcadores del MVP.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar selección de texto y menú contextual en los formatos donde sea compatible. |
| 2 | Implementar guardado y edición de frases asociadas al libro y, cuando sea posible, a su ubicación. Las notas vinculadas a fragmentos quedan fuera del MVP. |
| 3 | Implementar resaltados, colores configurables con nombres y marcadores personales. |
| 4 | Probar persistencia, edición y recuperación de frases, resaltados y marcadores en PDF y EPUB. TTS queda fuera del MVP. |
| 5 | Probar herramientas en PDF y EPUB, verificando persistencia y diferencias entre motores. |

**Entregable:** frases destacadas, resaltados personalizados y marcadores integrados.

**Criterio:** no asumir que ambos formatos ofrecen idénticas capacidades de selección o ubicación. Informar correctamente cuando una función no esté disponible.

### Sprint 8 — Seguimiento de lecturas y relecturas

**Objetivo:** registrar la actividad de lectura con confirmaciones explícitas.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar eventos de lectura y su asociación con una ficha. |
| 2 | Implementar medición del progreso y la regla de cinco páginas conforme a las definiciones aprobadas. |
| 3 | Implementar pregunta para iniciar registro al alcanzar el umbral; solo iniciar tras confirmación. |
| 4 | Implementar estados Pendiente, Leyendo, En pausa, Abandonado y Leído, conservando progreso e historial. |
| 5 | Implementar registros históricos, fechas exactas/aproximadas y relecturas independientes. Probar casos límite. |

**Entregable:** seguimiento de lectura y relecturas.

**Criterios:** llegar al final del archivo no marca automáticamente el libro como leído; se requiere confirmación. Una relectura no crea otra ficha ni incrementa libros únicos terminados.

### Sprint 9 — Fichas literarias y estadísticas

**Objetivo:** implementar el diario literario y sus métricas.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar la ficha de recopilación con título, autor, fechas, calificación, género, frases y sinopsis, sin hacerla propietaria exclusiva de los datos del libro. |
| 2 | Implementar conteos de libros únicos, primeras lecturas y relecturas según las reglas acordadas. |
| 3 | Implementar vistas y agregaciones mensuales y anuales. |
| 4 | Implementar análisis por géneros, autores, preferencias y rachas según las reglas aprobadas; resolver los detalles de cálculo que continúen pendientes. |
| 5 | Probar fechas aproximadas, registros retrospectivos, períodos sin actividad y consistencia de resultados. |

**Entregable:** fichas y estadísticas funcionales.

**Criterio:** no presentar precisión falsa cuando los datos históricos no permiten calcular una métrica con exactitud.

### Sprint 10 — Exportación de fichas y estadísticas

**Objetivo:** generar imágenes que puedan guardarse y compartirse.

| Día | Trabajo previsto |
|---|---|
| 1 | Definir plantillas, dimensiones, campos y reglas de presentación para fichas. |
| 2 | Implementar generación de imágenes de fichas con título y autor identificativos. |
| 3 | Implementar plantillas de estadísticas mensuales y anuales. |
| 4 | Implementar guardado en galería y compartir mediante mecanismos del dispositivo. |
| 5 | Probar calidad, legibilidad, dimensiones, permisos y errores de exportación. |

**Entregable:** exportación de fichas y estadísticas como imágenes.

### Sprint 11 — Eliminación y papelera

**Objetivo:** eliminar y recuperar información sin romper relaciones, respetando la papelera única, el plazo de 30 días y la inclusión de elementos eliminados en estadísticas e historial.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar por separado eliminación de archivo digital, ficha y libro completo, enviándolos a la papelera única. |
| 2 | Implementar clasificación de elementos eliminados y conservación de sus relaciones; mantenerlos incluidos en estadísticas e historial. |
| 3 | Implementar restauración agrupada de libros y revisión de conflictos, respetando los elementos que ya estaban individualmente en papelera. |
| 4 | Implementar expiración a los 30 días naturales desde cada eliminación y vaciado manual. |
| 5 | Probar eliminación/restauración, integridad de relaciones y ausencia de duplicación en estadísticas e historial. |

**Entregable:** papelera y reglas de eliminación verificadas.

### Sprint 12 — Copias de seguridad y recuperación

**Objetivo:** proteger los datos personales frente a pérdidas mediante copias manuales y automáticas locales, con frecuencia configurable y protección reforzada. Las copias incluyen datos de la aplicación y excluyen archivos PDF/EPUB importados.

| Día | Trabajo previsto |
|---|---|
| 1 | Especificar formato, contenido, exclusiones, frecuencia configurable y protección reforzada sin anticipar tecnología. |
| 2 | Implementar creación de copias manuales y automáticas en almacenamiento local. |
| 3 | Implementar restauración y validación de integridad, contemplando que los PDF/EPUB deberán importarse nuevamente. |
| 4 | Gestionar interrupciones, errores, espacio insuficiente, copias inválidas y configuración de frecuencia. |
| 5 | Probar respaldo/restauración, privacidad y funcionamiento sin conexión; documentar limitaciones del respaldo local. |

**Entregable:** respaldo y restauración probados.

### Sprint 13 — Validación del MVP de lectura y estadísticas

**Objetivo:** validar el recorrido principal antes de ampliar el producto.

| Día | Trabajo previsto |
|---|---|
| 1 | Probar el flujo completo de importar, abrir, leer, cerrar y reanudar PDF/EPUB. |
| 2 | Probar frases, resaltados, marcadores, progreso, estados, fichas y relecturas. |
| 3 | Probar estadísticas, fechas, exportación y papelera. |
| 4 | Probar offline, rendimiento, documentos grandes, interrupciones y recuperación. |
| 5 | Corregir defectos prioritarios, ejecutar regresión y preparar una versión candidata del MVP. |

**Entregable/hito:** MVP de lectura y estadísticas utilizable y validado. La lista de defectos conocidos y los límites de compatibilidad deben quedar documentados.

---

## Etapa 2 — Escritura y publicaciones

### Sprint 14 — Notas personales

**Objetivo:** incorporar notas independientes y organizables.

| Día | Trabajo previsto |
|---|---|
| 1 | Definir e implementar el modelo de notas y su persistencia. |
| 2 | Implementar creación, consulta, edición y eliminación de notas. |
| 3 | Implementar organización por carpetas o temas según la decisión de producto. |
| 4 | Implementar búsqueda y ordenación acordadas. |
| 5 | Probar persistencia, uso offline y asociación opcional con libros si fue aprobada. |

**Entregable:** módulo de notas personales.

### Sprint 15 — Proyectos de escritura

**Objetivo:** permitir desarrollar textos extensos organizados en proyectos.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar creación, edición y gestión de proyectos. |
| 2 | Implementar estructura y ordenación de capítulos. |
| 3 | Implementar borradores y editor con las funciones mínimas aprobadas. |
| 4 | Implementar guardado automático, indicador de estado y recuperación de escritura interrumpida. |
| 5 | Probar documentos extensos, cierres inesperados, recuperación y funcionamiento offline. |

**Entregable:** espacio de proyectos de escritura.

**Límite:** el historial avanzado de versiones, comparación de revisiones y colaboración no se incorporan sin una nueva decisión de alcance.

### Sprint 16 — Taller de publicaciones

**Objetivo:** crear y organizar borradores literarios.

| Día | Trabajo previsto |
|---|---|
| 1 | Implementar modelo, creación y persistencia de publicaciones en borrador. |
| 2 | Implementar tipos reseña, cita y reflexión. |
| 3 | Implementar estructura y edición de carruseles. |
| 4 | Implementar organización temática y recuperación de borradores. |
| 5 | Integrar reutilización opcional de contenido propio de fichas/frases y probar el flujo offline. |

**Entregable:** taller de publicaciones con borradores organizados.

### Sprint 17 — Diseño y exportación de publicaciones

**Objetivo:** convertir borradores en piezas visuales exportables.

| Día | Trabajo previsto |
|---|---|
| 1 | Cerrar formatos, dimensiones, calidad y restricciones de exportación para los destinos previstos. |
| 2 | Implementar plantillas y controles básicos de diseño. |
| 3 | Implementar composición y previsualización de carruseles. |
| 4 | Implementar incorporación de imágenes y elementos visuales, con controles sobre derechos de uso. |
| 5 | Implementar exportación y compartir mediante el dispositivo; probar calidad y compatibilidad. |

**Entregable:** publicaciones exportables para compartir manualmente.

**Límite:** no se implementa publicación automática ni programación de publicaciones en redes.

---

## Sprint 18 — Integración, validación y lanzamiento

**Objetivo:** comprobar la aplicación completa como un único producto.

| Día | Trabajo previsto |
|---|---|
| 1 | Ejecutar pruebas de recorridos completos entre biblioteca, lectura, estadísticas e historial. |
| 2 | Verificar el funcionamiento offline de todas las funciones esenciales y detectar dependencias de red accidentales. |
| 3 | Revisar permisos, privacidad, persistencia, respaldo, restauración y recuperación ante fallos. |
| 4 | Revisar rendimiento, accesibilidad, temas, escalado de texto, pantallas pequeñas y corregir defectos prioritarios. |
| 5 | Generar y probar la compilación final candidata, documentar instalación/uso, limitaciones y versión. |

**Entregable:** versión completa candidata a distribución, con documentación y defectos conocidos registrados.

---

# 4. Criterios generales de finalización

Una tarea no se considera terminada solo porque el código esté escrito. Debe cumplir, según corresponda, lo siguiente:

1. Implementación integrada en la arquitectura acordada.
2. Validaciones y estados de error contemplados.
3. Persistencia comprobada cuando la función maneje datos.
4. Funcionamiento offline verificado cuando sea requisito.
5. Pruebas automatizadas o manuales documentadas.
6. Sin regresiones conocidas en las funciones relacionadas.
7. Documentación actualizada si cambia un comportamiento o una decisión.
8. Cambios confirmados en GitHub con un mensaje de commit descriptivo.

## 5. Gestión en GitHub

Se recomienda representar cada Sprint como un **Milestone** y cada unidad de trabajo verificable como un **Issue**.

Convención sugerida:

- Milestones: `Sprint 00 — Cierre de especificaciones`, `Sprint 01 — Evaluación tecnológica`, etc.
- Issues: `[S00-D1] Revisar alcance del MVP`, `[S04-D1] Implementar importación PDF/EPUB`, etc.
- Etiquetas: `area:reader`, `area:library`, `area:statistics`, `area:writing`, `area:publishing`, `type:testing`, `type:documentation`, `priority:high`, `blocked`.

No es obligatorio crear todos los Issues desde el primer día. Conviene crear el Milestone y el backlog detallado del Sprint próximo, refinar las tareas siguientes cuando haya evidencia y evitar que un plan rígido perpetúe estimaciones que ya no son realistas.

### Revisión al cierre de cada Sprint

- ¿Se cumplió el objetivo y qué evidencia lo demuestra?
- ¿Qué tareas quedaron incompletas y por qué?
- ¿Qué defectos o riesgos aparecieron?
- ¿Qué cambió en las estimaciones?
- ¿Qué decisiones deben documentarse?
- ¿Está el incremento integrado y probado?

## 6. Riesgos y dependencias que pueden modificar la estimación

- **Compatibilidad PDF/EPUB:** los motores pueden diferir en selección de texto, ubicación, navegación y memoria. Las pruebas de concepto del Sprint 1 son una dependencia crítica.
- **Regla de cinco páginas:** debe definirse de forma coherente entre PDF y EPUB, especialmente con saltos, cambios de tamaño de letra y reanudaciones.
- **Respaldo y restauración:** las reglas funcionales están aprobadas: copias locales de datos de la aplicación, sin PDF/EPUB, manuales y automáticas con frecuencia configurable y protección reforzada. El formato, el mecanismo de protección y la posible exportación a otra ubicación requieren evaluación técnica.
- **Fechas aproximadas y rachas:** no se deben inventar fechas para completar estadísticas.
- **TTS:** depende del motor y de las voces disponibles en el dispositivo.
- **Accesibilidad y dispositivos:** los objetivos mínimos y dispositivos de referencia afectan las pruebas y los umbrales de rendimiento.
- **Diseño de publicaciones:** dimensiones, tipografías, plantillas y derechos de autor deben especificarse antes de completar la exportación.

## 7. Fuera del alcance de esta planificación

- OCR integrado para PDF escaneados.
- Publicación o programación automática en redes sociales.
- Sincronización entre dispositivos, salvo que se apruebe posteriormente.
- Cuentas, perfiles y colaboración multiusuario.
- Historial avanzado de versiones de escritura.
- PWA: no forma parte del alcance Android documentado.

## 8. Relación con la documentación del producto

Este plan debe leerse junto con:

- [Visión y alcance](../product/vision-and-scope.md)
- [Requisitos funcionales](../requirements/functional-requirements.md)
- [Requisitos no funcionales](../requirements/non-functional-requirements.md)
- [Lectura y biblioteca](../features/reading-and-library.md)
- [Estadísticas y diario](../features/reading-statistics.md)
- [Espacio de escritura](../features/writing.md)
- [Taller de publicaciones](../features/publication-workspace.md)
- [Conceptos y relaciones de datos](../architecture/product-data-concepts.md)
- [Navegación y lenguaje visual](../ux/navigation-and-visual-language.md)
- [Hoja de ruta](../roadmap.md)
- [Decisiones pendientes](../open-decisions.md)

**Regla de mantenimiento:** si cambia un requisito aprobado, una decisión técnica o el alcance, actualizar primero el documento responsable y después este plan. Las propuestas y decisiones pendientes no deben tratarse como compromisos implementables.
