# Visión y alcance del producto

## 1. Resumen

Leidy-Book es el nombre actual del repositorio y una denominación provisional del proyecto; el nombre definitivo de la aplicación no está decidido.

La aplicación será móvil, para Android, gratuita y de uso personal. Reunirá cuatro áreas relacionadas: lectura, estadísticas de lectura, escritura y preparación de publicaciones literarias.

La lectura constituye el eje principal. Las otras áreas amplían la experiencia de una persona que lee y también desea registrar sus lecturas, escribir y crear contenido sobre literatura.

## 2. Necesidad que aborda

Las actividades de una vida lectora suelen estar distribuidas entre distintas aplicaciones: una para leer, otra para registrar libros, otra para redactar y otras para diseñar publicaciones. El producto busca reunir esas tareas y permitir que la información relacionada con un libro —progreso, notas, frases y valoración— conserve su contexto.

## 3. Áreas del producto

### 3.1 Lectura y biblioteca
Permite importar libros digitales PDF y EPUB desde el dispositivo, organizarlos y leerlos. El MVP incluye frases destacadas, resaltados personalizados y marcadores. La lectura en voz alta y las notas vinculadas a fragmentos se reservan para una versión posterior.

### 3.2 Estadísticas e historial
Son secciones independientes y relacionadas. Las estadísticas presentan resúmenes, métricas y tendencias; el historial conserva la cronología de experiencias y acontecimientos de lectura. Incluye fichas literarias y estadísticas por períodos, géneros y autores. Debe permitir registrar retrospectivamente libros leídos fuera de la aplicación o antes de instalarla.

### 3.3 Escritura
Ofrece dos modalidades: notas personales organizadas por carpetas o temas, y proyectos de escritura, como novelas, con organización de borradores y capítulos. Se planifica para una etapa posterior al MVP.

### 3.4 Preparación de publicaciones
Permite preparar reseñas, citas, reflexiones y carruseles destinados principalmente a Instagram y Facebook. Se planifica para una etapa posterior. La publicación automática en redes no forma parte de la primera versión.

## 4. Usuarios y uso

- **Aprobado:** aplicación de uso personal, sin multiusuario.
- **Aprobado:** no se contemplan perfiles, roles ni permisos para distintos usuarios.
- **Aprobado:** la aplicación estará en español en su primera versión.
- **Pendiente:** definición más detallada de escenarios de uso, accesibilidad y necesidades de distintos tipos de lectores.

## 5. Principios rectores

1. **Lectura como centro:** la experiencia de lectura tiene prioridad funcional.
2. **Offline-first:** las funciones esenciales deben funcionar sin conexión a Internet.
3. **Experiencia ligera:** evitar consumos innecesarios de almacenamiento y memoria.
4. **Integración coherente:** los módulos comparten datos cuando exista una relación funcional real.
5. **Datos personales bajo control local:** la información permanece en el dispositivo, con mecanismos de copia de seguridad por definir.
6. **Separación de conceptos:** el libro, la ficha de recopilación y el archivo digital son conceptos distintos. Eliminar la ficha o el archivo no debe eliminar la información que permanece asociada al libro.
7. **Evolución gradual:** el MVP prioriza lectura, registro, historial y estadísticas antes de ampliar escritura y publicaciones.
8. **Decisiones trazables:** no convertir ideas o recomendaciones en requisitos aprobados sin confirmación.

## 6. Alcance de la primera versión (MVP)

La primera versión se limita al **MVP de lectura y estadísticas**. Su recorrido principal es importar o registrar un libro, leerlo cuando exista un archivo compatible, guardar información de lectura, consultar su historial y revisar estadísticas.

Incluye:
- Biblioteca e importación de archivos PDF y EPUB.
- Lectores PDF y EPUB.
- Seguimiento de progreso, posición y estados de lectura.
- Fichas de libro y registro de primeras lecturas y relecturas.
- Estadísticas e historial como secciones diferenciadas.
- Guardado de frases destacadas.
- Resaltados personalizados.
- Marcadores.
- Exportación de fichas y estadísticas como imágenes.

No incluye en el MVP:
- Notas vinculadas a fragmentos ni un espacio independiente de notas.
- Lectura en voz alta (TTS).
- Animaciones de cambio de página configurables.
- Proyectos de escritura y editor de borradores.
- Taller de publicaciones.
- Publicación automática o programación en redes sociales.

La exclusión de una capacidad del MVP no significa que se descarte del producto: algunas se consideran para versiones posteriores.

## 7. Límites explícitos

- Plataforma inicial: Android.
- Aplicación gratuita.
- Uso individual, no colaborativo.
- Funcionamiento esencial sin Internet.
- Formatos de lectura iniciales: PDF y EPUB.
- Idioma inicial: español.
- Sin OCR en el MVP.
- Sin publicación automática en redes en el MVP.
- Sin tecnología, lenguaje, motor de base de datos ni arquitectura seleccionados todavía.

## 8. Referencias de producto

UB Reader, Lite Writer y Wattpad son referencias para analizar experiencias y patrones. No son especificaciones que deban copiarse ni implican que Leidy-Book vaya a reproducir sus servicios, marcas, contenidos o funcionamiento.

## 9. Estado de definición

La decisión de alcance del MVP de lectura y estadísticas está aprobada. Permanecen abiertas decisiones de detalle sobre paginación EPUB, contabilización de páginas leídas, restauración, copias de seguridad, navegación, accesibilidad y especificaciones de exportación. Se mantienen registradas en [Decisiones pendientes](../open-decisions.md).
