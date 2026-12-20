# Hoja de ruta del producto

## Principio de planificación

La hoja de ruta prioriza las capacidades que permiten validar el núcleo del producto antes de ampliar el alcance. Las etapas representan prioridades funcionales, no fechas ni compromisos de entrega.

## Etapa 0 — Definición y documentación

**Estado:** etapa actual.

Objetivos:
- Definir visión y alcance.
- Especificar requisitos funcionales y no funcionales.
- Definir comportamientos de lectura y estadísticas.
- Identificar reglas de datos, privacidad, recuperación y eliminación.
- Resolver decisiones de UX y cerrar requisitos suficientes para evaluar opciones técnicas.

Criterio de salida: documentación coherente, sin contradicciones importantes, con decisiones aprobadas diferenciadas de las pendientes.

## Etapa 1 — MVP de lectura y estadísticas

**Prioridad:** máxima. **Alcance aprobado para la primera versión.**

Capacidades incluidas:
- Importar y leer PDF y EPUB.
- Organizar la biblioteca.
- Mantener progreso y posición de lectura.
- Guardar frases destacadas, aplicar resaltados personalizados y crear marcadores.
- Registrar libros, estados de lectura y relecturas.
- Consultar fichas literarias, historial y estadísticas.
- Exportar fichas y estadísticas como imágenes.
- Funcionamiento esencial offline, persistencia local, respaldo y recuperación.

Las estadísticas y el historial serán secciones independientes, aunque se alimenten de los mismos registros de lectura.

Esta etapa debe validar que el flujo central —importar o registrar, leer, guardar información, consultar historial y estadísticas— funciona de forma fiable y sin depender de Internet.

## Etapa 2 — Escritura y publicaciones

Capacidades previstas para versiones posteriores:
- Notas personales organizadas.
- Notas vinculadas a fragmentos de libros.
- Proyectos de escritura y borradores.
- Guardado automático.
- Preparación de reseñas, citas, reflexiones y carruseles.
- Exportación de contenido preparado.

La lectura en voz alta (TTS) y las animaciones configurables de página también quedan fuera del MVP y podrán reevaluarse para una versión posterior.

## Etapa 3 — Integraciones y publicación

Posibilidades futuras:
- Programación de publicaciones.
- Integraciones directas con plataformas sociales.
- Automatización de publicación, si las APIs, políticas y permisos lo permiten.

Esta etapa no está aprobada como compromiso de implementación. Se reevaluará cuando las etapas anteriores estén definidas y validadas.

## Dependencias transversales

El funcionamiento offline, la persistencia local, el respaldo, la recuperación ante fallos, la privacidad y el rendimiento no son extras que deban dejarse para el final. Deben considerarse desde el diseño de la primera etapa.

## No definido

No se han fijado fechas, duración, tamaño de equipo, presupuesto, versiones de lanzamiento ni tecnología. La hoja de ruta no debe interpretarse como calendario.
