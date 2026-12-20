# Conceptos y relaciones de datos del producto

## 1. Propósito

Define conceptos del dominio para evitar confusiones entre información bibliográfica, archivos del dispositivo y eventos de lectura.

No establece un esquema de base de datos, tablas, clases, lenguaje ni tecnología. Esas decisiones pertenecen a una etapa técnica posterior.

## 2. Conceptos principales

### Libro o ficha
Representa una obra en la biblioteca personal. Puede existir sin archivo digital asociado. Incluye datos bibliográficos, género, sinopsis y otros campos definidos en la especificación de estadísticas.

### Archivo digital
Es el documento concreto importado desde el dispositivo, inicialmente PDF o EPUB. Puede estar disponible, faltar o eliminarse sin que eso implique necesariamente eliminar la ficha.

### Procedencia
Indica dónde o en qué soporte se realizó una lectura: físico, Wattpad, PDF, EPUB u otra plataforma. No debe confundirse con el formato del archivo almacenado.

### Estado de lectura
Describe la situación actual respecto de un libro: Pendiente, Leyendo, En pausa, Abandonado o Leído.

### Evento de lectura
Representa una experiencia de lectura asociada a un libro, con fechas y progreso. Permite registrar primeras lecturas y relecturas sin crear fichas duplicadas.

### Relectura
Es una nueva lectura de un libro ya leído. Se asocia a la misma ficha y se registra de forma independiente para conservar fechas y estadísticas, sin incrementar el total de libros únicos terminados.

### Frase destacada
Fragmento guardado durante la lectura. Debe conservar su relación con el libro y, cuando sea posible, la ubicación de origen. Puede editarse desde la ficha literaria.

### Nota
Texto creado por la persona. Puede formar parte del espacio de notas o estar vinculado a un libro; la obligatoriedad y alcance de esa relación no están definidos.

### Marcador
Referencia a una posición del documento. Se contemplan el punto de reanudación y los marcadores personales para páginas especiales.

### Proyecto de escritura
Conjunto organizado de textos, capítulos y borradores que pertenecen a un trabajo de escritura.

### Publicación en preparación
Contenido creado para una pieza literaria o publicación social. Puede ser reseña, cita, reflexión o carrusel, y permanece como borrador hasta que la persona lo exporte o comparta.

## 3. Relaciones fundamentales

- Una ficha de libro puede existir sin archivo digital.
- Una ficha puede tener un archivo digital asociado o, si el diseño lo permite, más de una edición o archivo.
- La eliminación de un archivo no elimina automáticamente la ficha.
- Frases, notas, marcadores y eventos de lectura se relacionan con la ficha, no únicamente con la ruta del archivo.
- Una ficha puede tener una primera lectura y varias relecturas.
- Las relecturas no duplican el conteo de libros únicos terminados.
- Un proyecto de escritura contiene textos organizados.
- Una publicación en preparación puede reutilizar contenido propio relacionado con una lectura, respetando derechos de autor.

La posibilidad de asociar varios archivos, ediciones o notas a múltiples libros debe especificarse antes del modelo técnico definitivo.

## 4. Eliminación y papelera

La papelera debe distinguir:
1. Eliminar el archivo digital y conservar la ficha.
2. Eliminar la ficha del libro.

Si se elimina solo el archivo, deben permanecer notas, frases, marcadores, estadísticas e historial. Si se elimina la ficha, todavía debe definirse qué ocurre con todos esos datos relacionados.

Los elementos enviados a papelera permanecerán recuperables durante 30 días. La eliminación definitiva y sus efectos sobre relaciones deben quedar definidos antes de implementar esta parte.

## 5. Reglas de integridad

- No duplicar fichas solo porque una persona tenga el mismo libro en PDF y en físico.
- No contar una relectura como un nuevo libro único.
- No perder referencias de frases guardadas cuando se elimina un archivo si la ficha permanece.
- Diferenciar fechas exactas de fechas aproximadas.
- Evitar estadísticas con precisión que los datos no permiten sostener.

## 6. Pendientes

- Identidad y duplicados de obras y ediciones.
- Relación de una ficha con varios archivos.
- Reglas completas de eliminación y restauración.
- Asociaciones entre notas, frases y proyectos.
- Campos mínimos y opcionales de cada entidad.
- Estrategia de respaldo y restauración.
