# Visión y alcance del producto

## 1. Resumen

Leidy-Book es el nombre actual del repositorio y una denominación provisional del proyecto; el nombre definitivo de la aplicación no está decidido.

La aplicación será móvil, para Android, gratuita y de uso personal. Reunirá cuatro áreas relacionadas: lectura, estadísticas de lectura, escritura y preparación de publicaciones literarias.

La lectura constituye el eje principal. Las otras áreas amplían la experiencia de una persona que lee y también desea registrar sus lecturas, escribir y crear contenido sobre literatura.

## 2. Necesidad que aborda

Las actividades de una vida lectora suelen estar distribuidas entre distintas aplicaciones: una para leer, otra para registrar libros, otra para redactar y otras para diseñar publicaciones. El producto busca reunir esas tareas y permitir que la información relacionada con un libro —progreso, notas, frases y valoración— conserve su contexto.

## 3. Áreas del producto

### 3.1 Lectura y biblioteca
Permite importar libros digitales PDF y EPUB desde el dispositivo, organizarlos y leerlos. Incluye marcadores, selección de texto, resaltados, notas y lectura en voz alta mediante las capacidades disponibles en Android.

### 3.2 Estadísticas y diario
Permite registrar libros leídos, lecturas en curso, pausas, abandonos y relecturas. Incluye fichas literarias y estadísticas por períodos, géneros y autores. Debe permitir registrar retrospectivamente libros leídos fuera de la aplicación o antes de instalarla.

### 3.3 Escritura
Ofrece dos modalidades: notas personales organizadas por carpetas o temas, y proyectos de escritura, como novelas, con organización de borradores y capítulos. El guardado automático es un requisito importante.

### 3.4 Preparación de publicaciones
Permite preparar reseñas, citas, reflexiones y carruseles destinados principalmente a Instagram y Facebook. La primera etapa contempla crear y exportar contenido; no contempla publicar automáticamente en redes.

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
6. **Separación de conceptos:** una ficha bibliográfica no depende de que el archivo digital esté presente.
7. **Evolución gradual:** priorizar lectura y estadísticas antes de ampliar escritura y publicaciones.
8. **Decisiones trazables:** no convertir ideas o recomendaciones en requisitos aprobados sin confirmación.

## 6. Alcance de la primera versión

La prioridad inicial es que la persona pueda importar un libro, abrirlo, leerlo, desplazarse por su contenido y registrar información de esa experiencia en las estadísticas.

El producto completo contempla las cuatro áreas, pero su desarrollo debe ser progresivo. La planificación está descrita en [la hoja de ruta](../roadmap.md).

## 7. Límites explícitos

- Plataforma inicial: Android.
- Aplicación gratuita.
- Uso individual, no colaborativo.
- Funcionamiento esencial sin Internet.
- Formatos de lectura iniciales: PDF y EPUB.
- Idioma inicial: español.
- Sin OCR en la primera versión.
- Sin publicación automática en redes en la primera etapa.
- Sin tecnología, lenguaje, motor de base de datos ni arquitectura seleccionados todavía.

## 8. Referencias de producto

UB Reader, Lite Writer y Wattpad son referencias para analizar experiencias y patrones. No son especificaciones que deban copiarse ni implican que Leidy-Book vaya a reproducir sus servicios, marcas, contenidos o funcionamiento.

## 9. Estado de definición

La visión general y las cuatro áreas están acordadas. Permanecen abiertas decisiones de detalle sobre navegación de la biblioteca, reglas de eliminación de datos relacionados, copia de seguridad, métricas exactas y aspectos técnicos. Se mantienen registradas en [Decisiones pendientes](../open-decisions.md).
