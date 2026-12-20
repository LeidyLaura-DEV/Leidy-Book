# Leidy-Book

**Leidy-Book** es el nombre provisional del proyecto y del repositorio de una aplicación móvil Android, gratuita y de uso personal, que reúne cuatro áreas: lectura, estadísticas de lectura, escritura y preparación de publicaciones literarias.

> **Estado:** definición y documentación del producto. Este repositorio contiene especificaciones y decisiones de producto. No contiene una implementación de la aplicación y todavía no se ha seleccionado el stack tecnológico.

## Visión

El objetivo es concentrar en una misma aplicación las herramientas que acompañan la vida lectora: importar y leer libros PDF y EPUB, registrar libros y relecturas, consultar estadísticas, escribir notas o proyectos y preparar contenido literario para compartir.

La aplicación será offline-first: las funciones principales deberán funcionar sin conexión a Internet y los datos principales se conservarán localmente. La lectura es la prioridad de la primera etapa.

## Áreas del producto

1. **Lectura y biblioteca:** importación local PDF/EPUB, búsqueda, organización, marcadores, resaltados, notas, frases y lectura en voz alta cuando el dispositivo lo permita.
2. **Estadísticas y diario:** estados de lectura, fichas literarias, registros históricos, estadísticas y relecturas sin duplicar el conteo de libros únicos.
3. **Escritura:** notas personales organizadas y proyectos de escritura con borradores y capítulos.
4. **Taller de publicaciones:** preparación de reseñas, citas, reflexiones y carruseles para Instagram y Facebook, con exportación; sin publicación automática en la primera etapa.

## Documentación

La documentación completa está en [docs/](docs/README.md).

| Área | Documento |
|---|---|
| Visión y alcance | [Visión del producto](docs/product/vision-and-scope.md) |
| Requisitos | [Funcionales](docs/requirements/functional-requirements.md) · [No funcionales](docs/requirements/non-functional-requirements.md) |
| Lectura | [Lectura y biblioteca](docs/features/reading-and-library.md) |
| Estadísticas | [Estadísticas y diario](docs/features/reading-statistics.md) |
| Escritura | [Espacio de escritura](docs/features/writing.md) |
| Publicaciones | [Taller de publicaciones](docs/features/publication-workspace.md) |
| Experiencia | [Navegación y lenguaje visual](docs/ux/navigation-and-visual-language.md) |
| Conceptos de datos | [Modelo conceptual del producto](docs/architecture/product-data-concepts.md) |
| Planificación | [Hoja de ruta](docs/roadmap.md) |
| Decisiones | [Decisiones pendientes](docs/open-decisions.md) |

## Principios de trabajo

- Documentar antes de implementar.
- Diferenciar decisiones aprobadas, propuestas y cuestiones pendientes.
- No seleccionar tecnologías sin evaluar los requisitos y justificar la decisión.
- Mantener el producto ligero, privado, local y funcional sin conexión.
- Respetar los derechos de autor y la privacidad de la información.
- No convertir las aplicaciones de referencia —UB Reader, Lite Writer y Wattpad— en especificaciones que deban copiarse.

## Alcance actual

- Plataforma inicial: Android.
- Aplicación gratuita y de uso individual.
- Idioma inicial: español.
- Formatos iniciales de lectura: PDF y EPUB.
- Sin OCR en la primera versión.
- Sin publicación automática en redes en la primera etapa.
- Sin lenguaje, framework, base de datos o arquitectura elegidos.

Las decisiones que siguen abiertas están registradas en [Decisiones pendientes](docs/open-decisions.md). La ausencia de una decisión no autoriza a un agente a inventarla.

## Instrucciones para agentes

Consulta [AGENTS.md](AGENTS.md) antes de modificar la documentación. Las instrucciones allí establecen los límites de trabajo y el tratamiento de decisiones no confirmadas.

---

**Leidy-Book** — leer, registrar, escribir y preparar contenido literario.
