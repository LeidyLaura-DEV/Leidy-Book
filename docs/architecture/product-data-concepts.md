# Conceptos y relaciones de datos del producto

## 1. Propósito

Define conceptos del dominio para evitar confusiones entre la obra, la ficha de recopilación, los archivos del dispositivo y los eventos de lectura.

No establece un esquema de base de datos, tablas, clases, lenguaje ni tecnología. Esas decisiones pertenecen a una etapa técnica posterior.

## 2. Conceptos principales

### Libro u obra
Representa la obra en la biblioteca personal y es el referente al que se asocia la información recopilada: metadatos, experiencias de lectura, frases, marcadores y otros datos. La información del libro no depende de que exista una ficha de presentación ni un archivo digital.

### Ficha de recopilación
Es una vista/plantilla que reúne y presenta la información asociada al libro. No es la propietaria exclusiva de esa información. Puede eliminarse y volver a generarse sin perder los datos que permanecen asociados al libro.

### Archivo digital
Es el documento concreto importado desde el dispositivo, inicialmente PDF o EPUB. Puede estar disponible, faltar o eliminarse sin que eso implique eliminar el libro ni la información asociada a él.

### Procedencia
Indica dónde o en qué soporte se realizó una experiencia de lectura: físico, Wattpad, PDF, EPUB u otra plataforma. No debe confundirse con el formato del archivo almacenado.

### Estado de lectura
Describe la situación actual respecto a una obra: Pendiente, Leyendo, En pausa, Abandonado o Leído.

### Evento o experiencia de lectura
Representa una experiencia de lectura asociada a una obra, con fechas, procedencia y progreso. Permite registrar primeras lecturas y relecturas sin crear libros duplicados.

### Relectura
Es una nueva experiencia de lectura de una obra ya leída. Se asocia a la misma obra y se registra de forma independiente para conservar fechas y estadísticas, sin incrementar el total de libros únicos terminados.

### Frase destacada
Fragmento guardado durante la lectura. Debe conservar su relación con la obra y, cuando sea posible, la ubicación de origen. Puede consultarse y editarse desde el espacio de información del libro. Forma parte del MVP.

### Resaltado
Marca visual asociada a un fragmento del contenido, con color configurable y nombre. Forma parte del MVP.

### Nota
Texto creado por la persona. Las notas vinculadas a fragmentos y el espacio independiente de notas se reservan para versiones posteriores; no forman parte del MVP.

### Marcador
Referencia a una posición del documento. Se contemplan el punto de reanudación y los marcadores personales para páginas especiales. Forma parte del MVP.

### Proyecto de escritura
Conjunto organizado de textos, capítulos y borradores que pertenecen a un trabajo de escritura. Fuera del MVP.

### Publicación en preparación
Contenido creado para una pieza literaria o publicación social. Puede ser reseña, cita, reflexión o carrusel, y permanece como borrador hasta que la persona lo exporte o comparta. Fuera del MVP.

## 3. Relaciones fundamentales

- Una obra puede existir sin archivo digital.
- Una obra puede tener uno o más archivos digitales asociados; la cantidad de archivos/ediciones admitidos requiere definición.
- La ficha de recopilación presenta información asociada a la obra, pero no es su propietaria exclusiva.
- Eliminar un archivo digital no elimina la obra ni la información asociada.
- Eliminar la ficha de recopilación no elimina la obra ni su información; la ficha puede regenerarse.
- Frases, resaltados, marcadores y eventos de lectura se relacionan con la obra, no únicamente con la ruta del archivo.
- Una obra puede tener una primera experiencia de lectura y varias relecturas.
- Las relecturas no duplican el conteo de obras únicas terminadas.
- Estadísticas e historial son secciones independientes que consultan los registros asociados a las obras.

## 4. Eliminación y papelera

La aplicación debe distinguir al menos estas operaciones:
1. Eliminar el archivo digital y conservar la obra y sus datos.
2. Eliminar la ficha de recopilación y conservar la obra y sus datos.

Estas operaciones son independientes. Eliminar una no debe ejecutar automáticamente la otra.

Los elementos enviados a papelera permanecerán recuperables durante 30 días. La política de papelera, restauración y eliminación definitiva debe respetar la independencia entre obra, ficha y archivo. La eliminación definitiva de la obra como dato del dominio no queda definida por la decisión de eliminar su ficha.

## 5. Reglas de integridad

- No duplicar obras solo porque una persona tenga el mismo libro en PDF y en físico.
- No contar una relectura como un nuevo libro único.
- No perder referencias de frases o resaltados cuando se elimina un archivo si la obra permanece.
- No perder información de la obra cuando se elimina la ficha de recopilación.
- Diferenciar fechas exactas de fechas aproximadas.
- Evitar estadísticas con precisión que los datos no permiten sostener.

## 6. Pendientes

- Identidad y duplicados de obras y ediciones.
- Relación de una obra con varios archivos.
- Política de papelera y restauración de archivos y fichas.
- Registro de actividad externa para rachas.
- Tratamiento de fechas aproximadas en métricas.
- Campos mínimos y opcionales de cada concepto.
- Estrategia de respaldo y restauración.
